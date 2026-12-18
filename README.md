# CampusPilot

This public repository contains the CampusPilot source and database scripts. The full source archive is split into numbered parts because GitHub's browser uploader has a per-file size limit.

## Download the complete project

1. Download every `CampusPilot.tar.gz.part-*` file from this repository into the same folder.
2. In Terminal, open that folder and run:

   ```sh
   cat CampusPilot.tar.gz.part-* > CampusPilot.tar.gz
   tar -xzf CampusPilot.tar.gz
   ```

The archive contains the React/Vite frontend, Java Spring Boot backend, SQL, documentation, and setup scripts. `CampusPilot-SQL.zip` is also available as a direct download of the SQL scripts and SQL guide.

## Requirements

- Java 21
- Node.js and npm
- MySQL 8 or compatible

## Local setup

1. For a new empty database, run `Database/00_CLEAN_INSTALL.sql`. For an existing installation, follow `Database/README_SQL.txt` and back up first.
2. Copy `campuspilot-backend/.env.example` to `campuspilot-backend/.env` and fill in local database credentials, a unique admin email/password, and a random JWT secret. Optional AI and SMTP credentials can go there. Never publish `.env` or real credentials.
3. In `campuspilot-backend`, run `bash ./gradlew bootRun`.
4. In `campuspilot-frontend`, run `npm install` and then `npm run dev`.
5. Open the Vite URL shown in the terminal (normally `http://localhost:5173`).

The SQL files include a clean-install schema, versioned migrations, and optional demo seeds. Demo SQL should only be run against a demo database. See the SQL guide before applying scripts.
