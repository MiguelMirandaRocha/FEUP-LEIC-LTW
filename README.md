# The Forge

<p align="center">
  <img src="design/ui/main-page-menu.png" width="600"/>
</p>

![Project Grade](https://img.shields.io/badge/Project_Grade-18.8%2F20-1E90FF?style=for-the-badge&labelColor=21262d)
![Course](https://img.shields.io/badge/Course-LTW-1E90FF?style=for-the-badge&labelColor=21262d)
![Course Grade](https://img.shields.io/badge/Course_Grade-15%2F20-1E90FF?style=for-the-badge&labelColor=21262d)
![Year](https://img.shields.io/badge/Year-2025%2F26-1E90FF?style=for-the-badge&labelColor=21262d)

## Project Description

The Forge is a gym management website built with PHP, SQLite, and JS/CSS. It supports three roles — members, trainers and administrators; class scheduling and enrollment; equipment reservations; membership plans; trainer profiles; an admin analytics dashboard and finally a REST API. Security practices include prepared statements, session-based auth, password hashing, output escaping and CSRF protection on all state-changing forms.

This was a 3-person team project (myself (up202405484@edu.fe.up.pt), Pedro Teixeira (up202404987@edu.fe.up.pt) and Rafael Silva (up202406334@edu.fe.up.pt)) for the Laboratório de Tecnologias Web (LTW) course unit, FEUP, 2025/26.

The full delivered README — features checklist, credentials, project structure, and security notes as submitted to the teacher was kept in [`Delivered_Readme.md`](./Delivered_Readme.md).

> This repository is a personal mirror (with full commit history preserved) of the original group submission on the FEUP org repo.

## My Contribution

I designed the database schema early in the project, and built out authentication and member account areas, meaning the registration, login, logout, session handling, and also the "my-account" page - profile editing, photo upload, phone validation, streak traking...
My contribution was smaller in scope than Pedro's or Rafael's, as most of my work landed in the project's foundational phase. 

## Running

Make sure you are in the root directory of the project.

```bash
sqlite3 database/sql/database.db ".read database/sql/schema.sql"
sqlite3 database/sql/database.db ".read database/sql/populate.sql"
php -S localhost:9000
```

Then open [The Forge](http://localhost:9000/src/pages/index.php).
