<p align="center">
  <img src="docs/media/banner.webp" width="100%" alt="PHP Login Page banner: the front end of a login system">
</p>

# PHP Login Page

<p>
  <img src="https://img.shields.io/badge/PHP-pages-777bb4?style=flat-square&logo=php&logoColor=white" alt="PHP pages">
  <img src="https://img.shields.io/badge/Bootstrap-5.3.3-7952b3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap 5.3.3">
  <img src="https://img.shields.io/badge/Status-UI_only-b45309?style=flat-square" alt="Status UI only">
</p>

The front-end pages of a PHP login system: a login page, a sign-up form, a welcome page and a shared navigation bar (brand name "iSecure"), styled with Bootstrap 5.

**Status: work in progress.** The server side is not written yet. No page connects to a database, stores a user, checks a password or starts a session, and `Signout.php` is empty. Treat this repo as UI scaffolding, not as a working or secure authentication system.

## See it

<img src="docs/media/signup.webp" width="100%" alt="The sign-up page in the browser, mirrored right to left">

The sign-up page. It is mirrored because the pages load the right-to-left build of Bootstrap.

## Request flow

Solid arrows are what the code does today. Dashed arrows and the grey boxes are the parts a login system needs that do not exist yet.

```mermaid
flowchart LR
    subgraph sgBrowser["Browser"]
        U["Visitor"]
        CDN["Bootstrap 5.3.3 RTL<br/>CSS and JS from jsDelivr"]
    end
    subgraph sgPages["PHP pages in this repo"]
        NAV["partials/_nav.php<br/>iSecure navbar"]
        SIGNUP["SignUp.php<br/>email, password, confirm"]
        LOGIN["Login.php<br/>navbar only so far"]
        WELCOME["Welcome.php<br/>navbar only so far"]
        SIGNOUT["Signout.php<br/>empty file"]
    end
    subgraph sgTodo["Not built yet"]
        HANDLER["Sign-up handler<br/>save the new user"]
        CHECK["Login check<br/>session and logout"]
        DB[("MySQL users table")]
    end

    U -->|loads styles| CDN
    U -->|HTTP GET| SIGNUP
    U -->|HTTP GET| LOGIN
    U -->|HTTP GET| WELCOME
    NAV -->|require| SIGNUP
    NAV -->|require| LOGIN
    NAV -->|require| WELCOME
    SIGNUP -.->|POST, no handler yet| HANDLER
    LOGIN -.-> CHECK
    SIGNOUT -.-> CHECK
    HANDLER -.-> DB
    CHECK -.-> DB

    classDef cBrowser fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D2A4A
    classDef cDone fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B3D1E
    classDef cStub fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#4A3800
    classDef cTodo fill:#F5F5F5,stroke:#9E9E9E,stroke-width:2px,stroke-dasharray: 5 5,color:#424242
    class U,CDN cBrowser
    class NAV,SIGNUP cDone
    class LOGIN,WELCOME,SIGNOUT cStub
    class HANDLER,CHECK,DB cTodo
```

## What is in the repo

| File | What it contains today |
|---|---|
| `_nav.php` | Bootstrap navbar: brand "iSecure", links to Home, Login, Signup and Logout under `/loginsystem/`, and a search box that is not wired to anything |
| `SignUp.php` | Sign-up form with Username (an email field), Password and Confirm Password. It posts to `/loginsystem/signup.php`, but no PHP code reads the submitted data yet |
| `Login.php` | Includes the navbar; the login form is not written yet |
| `Welcome.php` | Includes the navbar; meant to be the page after login |
| `Signout.php` | Empty file |

Every page includes the navbar with `require 'partials/_nav.php'` and loads the right-to-left (RTL) build of Bootstrap 5.3.3 from the jsDelivr CDN, with `lang="ar" dir="rtl"`, so the layout is mirrored.

## Tech stack

- **PHP** for the pages and the shared navbar include
- **Bootstrap 5.3.3** (RTL build) from the jsDelivr CDN, for layout and styling
- **MySQL** is the planned database, but it is not used yet
- **XAMPP** (Apache + PHP) or PHP's built-in server to run it locally

## Run it locally

Two things to know first:

- The links point to `/loginsystem/...`, so put the project in a folder called `loginsystem` under your web root.
- The pages `require 'partials/_nav.php'`, but `_nav.php` sits in the repo root. Copy it into a `partials/` folder, or PHP stops with a fatal error.

No database setup is needed yet, because no page talks to one.

### Option 1: PHP's built-in server

```bash
mkdir php-sites && cd php-sites
git clone https://github.com/KaranDevda/PHP-Login-Page.git loginsystem
mkdir loginsystem/partials && cp loginsystem/_nav.php loginsystem/partials/
php -S localhost:8000
```

Then open http://localhost:8000/loginsystem/SignUp.php

### Option 2: XAMPP

1. Install XAMPP and start Apache.
2. Clone the repo into the `htdocs` folder as `loginsystem` (Windows: `C:\xampp\htdocs`, macOS: `/Applications/XAMPP/xamppfiles/htdocs`).
3. Inside it, create a `partials` folder and copy `_nav.php` into it.
4. Open http://localhost/loginsystem/SignUp.php

## Known issues

- `_nav.php` is required from `partials/`, but it is committed in the repo root.
- The Username field in `SignUp.php` has no `name` attribute, so its value would not be sent with the form.
- The form posts to `signup.php` and the navbar links to `welcome.php` and `Signup.php`, while the files are named `SignUp.php` and `Welcome.php`. This works on case-insensitive file systems (default on Windows and macOS) but gives 404 errors on Linux.
- The navbar's Logout link points to `Logout.php`, which does not exist; the repo has an empty `Signout.php` instead.
- `Login.php` contains a second full HTML document nested inside its `<body>`.

## Still to build

- A MySQL `users` table and a database connection file
- A sign-up handler that validates the form, checks that the passwords match and stores the password with `password_hash()`
- A login form and handler that checks the password with `password_verify()` and starts a session
- A welcome page that is only shown to logged-in users, and a logout page that ends the session
- Prepared statements for every SQL query, so user input never goes into SQL by string concatenation
