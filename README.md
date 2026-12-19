# PostgreSQL in Docker with a Named Volume

A DevOps exercise: run PostgreSQL inside a container, store data in a **named volume**, then delete the container and prove that the data survives.

Containers are temporary by design: anything written inside a container is lost when the container is removed. That is fine for a stateless app, but a disaster for a database. A **volume** is storage managed by Docker that lives outside the container, so it outlives it.

---

## Quick Start

```bash
sudo docker run -d \
  --name mydb \
  -e POSTGRES_PASSWORD=mysecret \
  -e POSTGRES_DB=labdb \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16
```

| Part | Meaning |
|---|---|
| `-d` | Run in the background |
| `--name mydb` | Readable container name |
| `-e POSTGRES_PASSWORD=mysecret` | **Required.** Without it the container exits with an error |
| `-e POSTGRES_DB=labdb` | Database created automatically on first start |
| `-v pgdata:/var/lib/postgresql/data` | Named volume `pgdata`, mounted where Postgres stores its data |
| `-p 5432:5432` | Publish the default Postgres port |
| `postgres:16` | Pinned major version (see Problem 3) |

---

## Step by Step

### 1. Check that the database is ready
```bash
sudo docker logs mydb
sudo docker ps
```
Look for `database system is ready to accept connections` in the logs.

### 2. Create a table and insert data
```bash
sudo docker exec -it mydb psql -U postgres -d labdb
```
Inside `psql`:
```sql
CREATE TABLE students (id SERIAL PRIMARY KEY, name TEXT, course TEXT);
INSERT INTO students (name, course) VALUES ('Ahmed', 'Docker'), ('Sara', 'Linux');
SELECT * FROM students;
\q
```

### 3. The main test: delete the container, keep the data
```bash
sudo docker rm -f mydb
```
Start a new container with the **exact same** `docker run` command (same `-v pgdata:...`), wait a few seconds, then:
```bash
sudo docker exec -it mydb psql -U postgres -d labdb -c "SELECT * FROM students;"
```
Both rows are still there. The container was deleted, the volume was not.

### 4. Counter-test: run without a named volume
```bash
sudo docker run -d --name mydb-novol \
  -e POSTGRES_PASSWORD=mysecret -e POSTGRES_DB=labdb \
  -p 5433:5432 postgres:16
```
Create a table, delete the container, start a new one the same way, and the table is gone.

Note: the official Postgres image declares a volume internally, so Docker silently creates an **anonymous volume** with a long random name. A new container gets a new anonymous volume, so the old data is orphaned. You can see the leftovers with `sudo docker volume ls`.

### 5. Look at the volume itself
```bash
sudo docker volume ls
sudo docker volume inspect pgdata
```
`Mountpoint` shows where Docker keeps the data on the host (under `/var/lib/docker/volumes/`).

### 6. Backup and restore
```bash
sudo docker exec mydb pg_dump -U postgres labdb > backup.sql
```
Restore into a fresh database:
```bash
sudo docker exec -i mydb psql -U postgres -d labdb < backup.sql
```

### 7. Clean up
```bash
sudo docker rm -f mydb mydb-novol
sudo docker volume rm pgdata
sudo docker volume prune        # removes leftover anonymous volumes
```

---

## Volume vs. Bind Mount

| | Bind mount | Named volume |
|---|---|---|
| Who chooses the location | You (any host folder) | Docker |
| Syntax | `-v /home/me/site:/usr/share/nginx/html` | `-v pgdata:/var/lib/postgresql/data` |
| Editing files from the host | Easy, it is a normal folder | Awkward, needs `sudo` and the Mountpoint path |
| Affected by host permissions and SELinux | Yes (needed `:z` on RHEL in the Nginx project) | No, Docker sets it up |
| Depends on a host folder existing | Yes | No |
| Best for | Code and files you edit by hand | Data the application writes (databases) |

How to tell them apart in a command: if the left side of `-v` is a **path** (`/`, `./`, `$(pwd)`), it is a bind mount. If it is a plain **name**, it is a volume.

**Rule of thumb:** files you write and edit use a bind mount; data the application writes uses a volume.

---

## Problems to Watch For and Their Solutions

> These are the issues this exercise is likely to hit (some already appeared in the previous projects on the same VM). Edit this section to match what actually happened to you.

### 1. Container exits immediately: password not set
**Symptom:** `docker ps` shows nothing, `docker ps -a` shows `Exited`. `docker logs mydb` says the superuser password is not specified.

**Cause:** `POSTGRES_PASSWORD` is mandatory.

**Solution:** add `-e POSTGRES_PASSWORD=...`, remove the failed container first (`sudo docker rm -f mydb`), and run again.

### 2. `address already in use` on port 5432
**Cause:** another container or a locally installed PostgreSQL already uses 5432.

**Solution:** find it and remove it, or change the host port (the left number only):
```bash
sudo ss -tlnp | grep 5432
sudo docker run ... -p 5433:5432 ...
```

### 3. Using `postgres:latest` with an old volume
**Cause:** newer major versions changed the data directory layout, so a volume mounted at `/var/lib/postgresql/data` can break or behave unexpectedly when the image moves to a newer version.

**Solution:** pin the version (`postgres:16`) and upgrade deliberately, not by accident.

### 4. `no space left on device` while pulling the image
**Cause:** on the RHEL VM `/var` is a small partition (about 1 GB), and Docker stores images under `/var/lib`. The Postgres image is around 400 MB.

**Solution:** Docker storage was moved to the root partition with a bind mount (see the Flask project README, Problem 6). Check with `df -h /var/lib/docker`.

### 5. Data "disappears" even though a volume was used
**Cause:** the volume name differs between runs (for example `pgdata` vs `pg_data`), or `-v` was left out, so Docker created a new empty volume.

**Solution:** use the same volume name every time and confirm with `sudo docker volume ls`.

### 6. Permission errors when using a bind mount for the database
**Symptom:** with `-v ~/pgdata:/var/lib/postgresql/data:z` the container fails to start with permission or ownership errors in `docker logs`.

**Cause:** Postgres runs as a non-root user inside the container and the host folder is owned by a different user. SELinux can also block access.

**Solution:** use a named volume for database data, which avoids host ownership problems entirely.

### 7. Password written directly in the command
**Problem:** `-e POSTGRES_PASSWORD=mysecret` ends up in shell history and in `docker inspect`.

**Better:** use an env file (a good preparation for Docker Compose):
```bash
echo "POSTGRES_PASSWORD=mysecret" > .env
sudo docker run ... --env-file .env ...
```
Add `.env` to `.gitignore` so it is never pushed to GitHub. The password used here is for local practice only.

---

## What I Learned

- Container storage is temporary; databases need storage that outlives the container
- A named volume is managed by Docker and survives `docker rm`
- Without a named volume, the Postgres image still creates anonymous volumes that are useless after the container is gone
- Volumes are for application data, bind mounts are for files I edit myself

## Next Steps

- [ ] Try the bind-mount version of the database and record the exact error
- [ ] Connect from the host with `psql` (`sudo dnf install postgresql`)
- [ ] Move the password to an `.env` file with `--env-file`
- [ ] Rewrite everything as a `docker-compose.yml` with a `volumes:` section
