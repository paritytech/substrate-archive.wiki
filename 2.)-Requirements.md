# Required Dependencies:
**Ubuntu**: `postgresql`, `postgresql-contrib`, `libpq-dev`

**Fedora**: `postgresql`, `postgresql-contrib`, `postgresql-devel`



- a Postgres Database with the URL exposed as an environment variable under the name `DATABASE_URL`
- Create the tables by running `./schema/archive.sql` inside Postgres

**For Example:**
```
sudo -u postgres createdb -O $(whoami) archive
psql -d postgres://$(whoami):password@localhost/archive -f ./schema/archive.sql
```