# Prayer App
#### Video Demo: https://youtu.be/4fofW4KVigM
#### Description:

Prayer App is a web application built for a Brazilian church community to submit prayer requests online and for the church's prayer team to track and respond to them. Members of the congregation can submit a request anonymously or with their name through a simple form. Church staff (an admin, or a regional volunteer responsible for a specific area) can then review pending requests and mark them as prayed for. The app can also email the requester twice, once when the request is received and again when someone has prayed for it. That email feature is currently switched off by default (more on that below). Since the app is built for a Brazilian congregation, the entire user-facing interface (templates, form labels, flash messages and email texts) is in Portuguese, even though the code, comments and this documentation are in English.

The project is built with Flask, using Flask-SQLAlchemy as the ORM and Bootstrap 5 for styling on top of Jinja templates. By default it runs locally on SQLite. It was also deployed online on Railway, running on PostgreSQL behind gunicorn, with SendGrid sending the emails. Because that setup has recurring costs, the app is now configured through environment variables so it runs locally with no paid services, and it can go back online by changing configuration only (see "From Railway back to local" below).

## Why this project

Prayer requests are often deeply personal, and the traditional process (writing a name on a card, handing it to someone, waiting for the next service) can discourage people from asking at all. This project removes both barriers at once: a request can be submitted anonymously, and it can be submitted instantly, from anywhere, at any hour. When email is enabled, the requester also gets a private confirmation the moment they submit, and a second one when someone has actually prayed for them, so asking for prayer costs nothing in exposure or timing, only the choice to ask.

## Running locally

```bash
git clone https://github.com/felipecocchi/prayer-app.git
cd prayer-app
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env           # Windows: copy .env.example .env
python app.py
```

The `.env` file is not in the repository on purpose, because it holds secrets, so this step creates it from the example.
Before running, open `.env` and set a long random `SECRET_KEY`, plus an `ADMIN_USERNAME` and `ADMIN_PASSWORD` of your choice. On the first start with an empty database, the app creates the tables and that first admin account. Then open http://127.0.0.1:5000, log in at `/login`, and add regions from the "Equipe" page. Leave `SENDGRID_API_KEY` empty and the app will print each email it would have sent to the terminal instead of sending it.

## Files

- **app.py**: The core of the application. It defines the Flask app, the database configuration, the three SQLAlchemy models (`Region`, `PrayerRequest`, `Admin`), and every route: the public submission form (`/`), the unified login for admins and regions (`/login`), the admin dashboard for pending requests (`/admin`), the region management page (`/admin/team`), the completed-requests history (`/admin/history`), the region-specific dashboard (`/region/dashboard`), and the endpoint that marks a request as prayed for (`/pray`). It also defines a custom Jinja filter that converts stored UTC timestamps into Eastern Time for display, and a startup block that creates the database tables and seeds the first admin account when the database is empty and credentials are provided.
- **helpers.py**: Three decorators (`admin_required`, `region_required`, `auth_required`) that guard routes based on what is stored in the session, and a `send_notification()` function that wraps the SendGrid API. When no API key is configured, it prints the email's recipient and subject to the terminal and returns, so the rest of the app behaves normally.
- **templates/**: Jinja templates for every page: the submission form, login, the admin pending and history views, the region dashboard, and the shared `layout.html`, which holds the navbar (with session-aware links), the flash message block and the sticky footer.
- **static/styles.css**: Custom CSS on top of Bootstrap, mainly the color variables and the flexbox rules that keep the footer at the bottom of the page even on short pages.
- **requirements.txt**: The pinned dependency list.
- **Procfile**: The start command (gunicorn) used when the app is deployed online. It is ignored when running locally, and I kept it so going back online stays a configuration change.
- **.env.example**: A template listing every environment variable the app reads, with safe placeholder values.

## Design decisions

**Leader to Region.** The app originally modeled prayer requests as being assigned to an individual `Leader`, who logged in separately to see their own requests. After discussing the project with the bishop, he asked that it be organized by region instead, since regional structure is more stable than any one person's role, and regions can be reassigned to different volunteers over time without losing continuity. Implementing it meant replacing the `Leader` model entirely, renaming the foreign key, migrating the schema, and updating every route and template that referenced it, not just renaming a column.

**Storing time in UTC, converting only for display.** Timestamps are stored in UTC (the database default) and converted to Eastern Time only when rendered, through a Jinja filter. This keeps one source of truth in the data layer. The display time zone is currently hard-coded, and making it configurable would be a natural next improvement.

**Two separate pages instead of one filtered view.** Rather than a single "all requests" page with a status filter, pending and completed requests live on two pages (`/admin` and `/admin/history`), each linking to the other. This keeps each page's purpose unambiguous (working through pending requests versus reviewing and cleaning up history) and avoids showing the "mark as prayed for" action on requests that no longer need it.

**Configuration through environment variables.** Anything that differs between my machine and a deployed server (database URL, secret key, first admin credentials, email API key) is read from environment variables, with safe defaults where that makes sense: SQLite when `DATABASE_URL` is missing, no admin seeding when the credentials are missing, and no email sending when there is no API key. This came out of a real crash in production, where a missing admin password made the app fail on startup, and it is what lets the same code run locally for free or online with PostgreSQL.

## From Railway back to local

I first deployed the app to Railway with a PostgreSQL database, served by gunicorn, with SendGrid handling the emails. The whole flow worked online, including the confirmation emails. Getting there taught me a lot: gunicorn does not run the `if __name__ == "__main__"` block, so table creation had to move out of it; a freshly provisioned database starts empty, so the first admin had to be seeded automatically; and secrets had to stay out of the repository.

After that, Railway's trial ended and SendGrid retired its free plan, and paying for both did not make sense for a course project. Instead of abandoning the deployment, I made the configuration changes described above. Locally the app needs nothing paid. To put it back online, you set `DATABASE_URL` to a PostgreSQL connection string and `SENDGRID_API_KEY` to a valid key, and the existing `Procfile` and `requirements.txt` take care of the rest.

## Real-world testing

While the app was deployed, I sent the bishop the live link along with an admin login, without walking him through it beforehand. He used the site on his own machine and confirmed it was easy to navigate, which is a good sign that the interface holds up for someone using it cold, not just for someone who already knows where everything is.

## AI usage disclosure

This project was developed with assistance from Claude (Anthropic) throughout development. AI assistance was used to debug errors (for example, timezone handling, deployment configuration, and route/template mismatches), explain concepts not yet covered in CS50 (for example, ORM relationships, WSGI servers, environment variables, and Jinja custom filters), review or refine code after I wrote or attempted a first version, and help draft this README. All architectural decisions, including the Leader-to-Region model change, the authentication structure, and the database schema, were made by me; AI helped me implement and troubleshoot them. The same disclosure appears at the top of `app.py`.
