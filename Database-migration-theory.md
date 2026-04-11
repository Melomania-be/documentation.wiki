# PostgreSQL Database Migration Guide

This documentation outlines the process for migrating a PostgreSQL database between two environments. Ensure you have reviewed all prerequisites before beginning the migration.

---

## Prerequisites

Before starting the migration, verify that the following conditions are met:

* **Application Parity:** Both the source and destination environments must be running the exact same version of the application code to avoid schema mismatches.
* **Technical Knowledge:** You must have a working knowledge of SQL and command-line interfaces.
* **Access Requirements:**
    * Full access to **cPanel** for both environments.
    * **SSH Access:** Ensure you can connect via terminal. If you are unsure how to establish a connection, refer to the [[SSH Connection Guide](https://github.com/Melomania-be/documentation/wiki/SSH-connection)](https://github.com/Melomania-be/documentation/wiki/SSH-connection).
* **Media Assets:** You must manually download the files folder from the source environment. These are located at: `~/prod/back/build/uploads`. You can use the cPanel File Manager or `rsync` via terminal.

---

## Warning: Data Loss
The migration process involves dropping all existing data in the destination database. **This action is irreversible.** Ensure you have backups of any data you wish to keep before proceeding.

---

## Migration Steps

### 1. Export the Source Database
Log in to your source environment via SSH and generate a database dump. We will use `pg_dump` to create a `.sql` file.

```bash
pg_dump -U source_user source_db_name > migration_dump.sql
```

### 2. Sanitize the Export File
To prevent permission conflicts or attempts to recreate existing roles in the new environment, you must edit the `.sql` file to remove user-specific ownership and role assignments.

Use `sed` to remove lines related to owners and privileges, or open the file in a text editor (like `nano` or `vim`) to manually omit user references:

```bash
# Example command to strip ownership and privileges
sed -e 's/^OWNER TO /-- OWNER TO /g' -e 's/^GRANT /-- GRANT /g' -e 's/^REVOKE /-- REVOKE /g' migration_dump.sql > sanitized_dump.sql
```

Also You must delete the user folder as the posswords and others won't work anymore as you are in a different environement.

### 3. Prepare the Destination Database
Log in to the destination environment via SSH. You must clear the existing database to ensure a clean state. 

**Warning:** The following SQL commands will delete all tables and data.

The easiest method i found is delete the database and recreate it from cpanel.

### 4. Import the Data
Once the destination database is empty, import the sanitized SQL file.

```bash
psql -U dest_user -d dest_db_name < sanitized_dump.sql
```

### 5. Transfer File Assets
After the database is migrated, you must place the uploads folder in the corresponding directory of the destination environment.

If using `rsync` from your local machine:
```bash
rsync -avz user@source_server:~/prod/back/build/uploads/ ~/destination/path/back/build/uploads/
```

Otherwise you can use cpanel interface to uploads the files via the files manager

---

## Troubleshooting

* **Connection Refused:** Verify your SSH keys are correctly added in cPanel.
* **Permission Denied:** Ensure the destination user has `CREATE` and `CONNECT` privileges on the destination database.
* **Version Mismatch:** If errors occur regarding missing columns, double-check that both application environments are on the same version branch.