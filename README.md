Project Overview

This is a Django polls coursework application that I started from the official Django polls tutorial and expanded with user accounts, voting, results, comments, validation, admin controls, debugging tools, and automated tests.
The application allows users to browse polls, vote on questions, view results and post comments. It also includes user authentication and an admin area for managing the application.

Technologies Used:
Python
Django 6.1.3
SQLite
HTML and CSS
Django Debug Toolbar
Git and GitHub
Quick Start

Clone the repository
git clone https://github.com/SAngy2110/django-polls-app.git
cd django-polls-app

Create a virtual environment
py -m venv .venv

Install dependencies
.\.venv\Scripts\python.exe -m pip install -r requirements.txt

 Set up the database
.\.venv\Scripts\python.exe manage.py makemigrations
.\.venv\Scripts\python.exe manage.py migrate

Create an admin account
.\.venv\Scripts\python.exe manage.py createsuperuser

Run the development server
.\.venv\Scripts\python.exe manage.py runserver

Open the application in your browser:

Polls: http://127.0.0.1:8000/polls/
Admin: http://127.0.0.1:8000/admin/

Application Features:
User Authentication
Users can register, log in and log out.
Login status is displayed in the navigation bar.
Authentication is handled using Django's built-in User system.

Polls and Voting
Users can browse recent polls and open individual questions.
Signed-in users can select an answer and submit their vote.
Results display the number of votes for each choice.
Comments
Signed-in users can post comments on polls.
Comments display the author's name and the date they were created.

Validation and Permissions
Forms check for missing vote selections.
Blank comments are prevented.
Guests cannot vote or comment.
Admin and staff users can manage polls, choices and users through Django Admin.

Django Admin
Application models are registered in polls/admin.py.
Custom admin templates are located in templates/admin/.

Django Debug Toolbar
I added Django Debug Toolbar to help inspect SQL queries and requests during development. It is configured in mysite/settings.py and mysite/urls.py.

Database Setup
The original tutorial included Question and Choice models. I extended these with Comment and Vote models to support additional application features.
I used Django migrations to apply database changes:
.\.venv\Scripts\python.exe manage.py makemigrations
.\.venv\Scripts\python.exe manage.py migrate

Testing

I created 10 automated tests in polls/tests.py to check the main application features, including views, voting, authentication, permissions and comments.
To run the tests:

.\.venv\Scripts\python.exe manage.py test
Test results:
Found 10 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
..........
----------------------------------------------------------------------
Ran 10 tests

OK



What Does the Application Do?
Authentication: Users can register, log in, and log out via Django's built-in User system, with their current login status visible in the navigation bar.
Polls & Voting: Visitors/users can view recent polls, open a poll to cast a vote, and check vote counts on the results page.
Comments: Logged-in users can post comments on polls, showing who wrote each comment and when.
Validation & Permissions: Forms check for missing vote selections and empty comments; guests cannot vote or comment, and only admin/staff users can manage polls, choices, and users in /admin/.

Project Structure:


mysite— 
  - __init__.py — Marks mysite as a Python package.
  - asgi.py — Entry point for ASGI-compatible web servers.
  - settings.py — Core Django settings, installed apps, middleware, database configuration, and django-debug-toolbar setup.
  - urls.py — Root URL routing connecting the polls app Django Admin, and the debug toolbar.
  - wsgi.py — Entry point for WSGI-compatible web servers.
- polls/ —
  - migrations/ — Database migration files tracking schema changes.
  - static/ — Static files such as CSS stylesheets (style.css) and images.
  - templates/ — App-specific HTML templates for the polls views.
  - __init__.py — Marks polls as a Python package.
  - admin.py — Model registrations and admin interface configuration for managing polls and choices.
  - apps.py — Application configuration for the polls app.
  - forms.py — Form definitions and input validation rules (such as requiring a choice when voting and preventing empty comments).
  - models.py — Database models for Question, Choice, Comment, and Vote.
  - tests.py — Automated unit test suite containing 10 tests covering views, voting, authentication, permissions, and comments.
  - urls.py — URL routes mapped specifically to the `polls` application.
  - views.py — View logic handling poll listings, detail and voting pages, live results, comments, and user authentication.
- templates/ — 
  - admin/base_site.html — Customised branding template for the Django Admin site.
- .gitignore — Specifies local files and folders (such as .venv/ and db.sqlite3) excluded from Git version control.
- db.sqlite3 — Local SQLite database file used during development (ignored by Git).
- manage.py — Django's command-line utility for running administrative commands (runserver, makemigrations, migrate, createsuperuser, test).
- README.md — Project overview, setup guide, step-by-step build documentation, and testing instructions.
- requirements.txt — Lists the Python dependencies required to run the project (Django and django-debug-toolbar).

Dependencies
The project dependencies are listed in requirements.txt.
To install them on another computer, I create a new virtual environment and run:
python -m pip install -r requirements.txt
