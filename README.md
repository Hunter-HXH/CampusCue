# CampusCue

All your course materials in one place.

CampusCue is a web app for a university class. A course rep creates a class, shares one link, and students join. Slides, notes and videos are labelled by week and type, so nothing gets lost in chat groups. There are also notices, private messages to the reps, and a shared calendar with reminders.

Built for CIIS 371 Internet Technologies and Web Design.

## The problem it solves
Lecture slides are posted in many chat groups, often with no course title, and dates like quizzes get buried. CampusCue gives each class one organised place.

## Features
- Accounts with hashed passwords
- Course classes with a class list; students must match it to join, guests need the rep's approval
- Main rep and assistant reps (the main rep picks assistants from people who have joined)
- Labelled uploads (title, week, type), downloads only for members
- Notice board, private messages with replies, red number alerts for waiting requests and messages
- Calendar with six entry types and reminders
- Personal classes that can be shared by link (view and download only), with a visitors list the owner can remove people from
- Leave a class, delete a class, search the class list
- Responsive layout for phone, tablet and desktop

## Built with
HTML, CSS and JavaScript on the front end. PHP and MySQL (MariaDB) on the back end. Runs locally with XAMPP.

## Run it on your own computer
1. Install XAMPP and start Apache and MySQL.
2. Open phpMyAdmin at `localhost/phpmyadmin`, open the Import tab, and import `database/campuscue_schema.sql`. This creates the `campuscue` database with 14 tables.
3. Copy the project files into `C:\xampp\htdocs\campuscue` (the `database` folder is not needed there).
4. In XAMPP's `php.ini` set `upload_max_filesize = 100M` and `post_max_size = 110M`, then restart Apache (see `php-ini-settings.txt`).
5. Open `http://localhost/campuscue/login.html`.

Database settings are in `config/db.php`. Change them if your setup is different.

## Folder layout
- `api/` PHP files the pages talk to
- `config/` database connection
- `css/`, `js/`, `img/`, `video/` front end files
- `uploads/` where uploaded files are stored (blocked from direct access by `.htaccess`)
- `database/` the database schema

## Security and privacy
- Passwords stored as hashes
- Prepared statements for every database query
- Permissions decided on the server from each person's role in the class, not by the page
- Uploads checked by real file type, size limited, saved under random names, served only to members
- Typed text is written to the page as plain text
- The class list is visible only to reps

## Testing
*[Add your test results table and a few screenshots here.]*

## Limitations and future work
- Reminders only fire while the site is open in a browser tab
- The site cannot reload with no internet, and uploads are not queued offline
- Anyone can choose to be a rep; the class list and approval protect each class
- Future: push notifications, an installable app, an offline upload queue, password reset by email

## Use of AI tools
*[Edit this section so it is true for you, in your own words.]*

I used an AI assistant (Claude) to help plan the design and to help produce code and step-by-step guides. I ran the project on my own computer, tested it, found and fixed errors, and made the design decisions about how classes, roles, joining and messages should work. *[Add specifics: what you typed yourself, what you changed, what you tested, and what you can explain.]*

## Author
*[Your name, index number, level and programme.]*
