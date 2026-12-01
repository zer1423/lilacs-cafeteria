# Local setup on a new machine

Everyone runs the database locally. `.env` and the database data are never shared through Git.

**Arch Linux (Drei, MariaDB)**
1. `sudo pacman -S mariadb nodejs npm`
2. First time only: `sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql`. If it says the `mysql.user` table already exists, skip it. If the package was upgraded, run `sudo mariadb-upgrade` once the server is running.
3. `sudo systemctl enable --now mariadb`
4. From the project root: `sudo mariadb < database/schema.sql`, then `sudo mariadb < database/seed.sql`.
5. Create the app user (root uses socket login on Arch, so Node cannot use it): `CREATE USER 'lilac'@'localhost' IDENTIFIED BY '...';` then `GRANT ALL PRIVILEGES ON lilacs_cafeteria.* TO 'lilac'@'localhost';` then `FLUSH PRIVILEGES;`
6. To inspect the DB in CLI on newer MariaDB clients that enforce local TLS by default: `mariadb --skip-ssl -u lilac -p lilacs_cafeteria` (or `sudo mariadb lilacs_cafeteria`).
7. Create first admin: `node scripts/create-admin.js admin_user <password>`.
8. `npm install`, create `.env` (`DB_USER`, `DB_PASS`, `SESSION_SECRET`), run `npm start`, open `http://localhost:3000` and `http://localhost:3000/admin/login.html`.

**Windows (groupmates, Command Prompt)**
1. Install Git for Windows, Node.js LTS, MySQL 8.0.16+ or MariaDB 10.2.1+ (older versions ignore CHECK constraints), and a code editor such as VS Code. Reopen Command Prompt and check `git --version`, `node -v`, `npm -v`.
2. Accept the GitHub invitation, then `git config --global user.name "Name"` and `git config --global user.email "email"`.
3. `git clone https://github.com/zer1423/lilacs-cafeteria.git`, then `cd lilacs-cafeteria`.
4. `npm install`, `copy .env.example .env`, then edit `.env` (`DB_USER=root` with their own MySQL root password is fine).
5. `mysql -u root -p`, then at the prompt `source database/schema.sql`, `source database/seed.sql` and `exit`. PowerShell does not support the `<` redirect, so use this `source` method.
6. `npm start`, then open `http://localhost:3000/api/menu`.
7. The `cat > file << 'EOF'` commands used on Linux do not work in Command Prompt or PowerShell, so create files in the editor. GitHub Desktop is an alternative to the git commands.

**Routine for every piece of work (any OS)**
`git checkout main`, `git pull`, `git checkout -b feature/<task>`, edit files, `git status`, `git add .`, `git commit -m "..."`, `git push -u origin feature/<task>`, open the PR from the link the push prints, a groupmate merges it, then `git checkout main`, `git pull`, `git branch -d feature/<task>`. Always read `git status` before `git add .`: `.env` and `node_modules/` must not appear.
