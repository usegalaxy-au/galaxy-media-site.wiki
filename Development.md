Galaxy Media Site (GMS) is built with the
[Django](https://www.djangoproject.com/)
framework and uses a lot of conventional Django logic to get things done.
Aside from that, there are a lot of HTML templates and CSS for building the
frontend - and a sprinkling of Javascript just to make things work.

If you're looking to do some work on the
[frontend](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Development-frontend),
you can probably dive
straight in if you are familiar with HTML and CSS. A lot of the styling is
[Bootstrap 5](https://getbootstrap.com/docs/5.0/getting-started/introduction/)
so check that out if you aren't familiar.

For any serious work on the
[backend](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Development-backend),
an understanding of the Django framework
is essential. If you are literate in Python, you can pick up the basics in a
week with this
[highly-recommended course](https://www.youtube.com/watch?v=FNQxxpM1yOs&list=PLQVvvaa0QuDeA05ZouE4OzDYLHY-XH-Nd&ab_channel=sentdex)
on YouTube.
If you are not familiar with Python, give yourself an additional week and
[start here](https://www.youtube.com/watch?v=eXBD2bB9-RA&list=PLQVvvaa0QuDeAams7fkdcwOGBpGdHpXln&ab_channel=sentdex).

By design, the codebase leans heavily on conventional Django mechanisms. This
means that as long as you understand how Django works, you should understand how
this application works. If you are not familiar with Django and want to
know how a robust web application can be built, it is a great framework to
learn and is used for several satellite projects in the Galaxy Community.

---

### Contributing

- Please format all Python code to PEP8
- Fork, branch and make a pull request
- Currently there are no tests, but we should aspire to getting some coverage in the `tests.py` for each app

---

### Developer setup

**Clone and install**

You should first create and activate a virtual environment using Conda or
virtualenv (instructions are OS-specific).

```sh
git clone https://github.com/usegalaxy-au/galaxy-media-site.git

cd galaxy-media-site
# This is the project root, place your venv here if using virtualenv:

pip install -r requirements.txt
```

**Database**

We need to create a PostgreSQL user and database for the application to use.
This is somewhat platform-specific but I'll assume that you're on Linux and
have PostrgreSQL installed. We are going to name the user and database `webapp`
but you can call them whatever you like.

```
sudo -u postgres createdb webapp
sudo -u postgres createuser webapp
sudo -u postgres psql

postgres=# ALTER ROLE webapp WITH PASSWORD 'secret';
postgres=# GRANT ALL PRIVILEGES ON DATABASE webapp TO webapp;
```

**Environment**

Finally, the application needs a `.env` file for some credentials. Copy
`.env.sample` to `.env` and modify to set credentials for your environment:

```
# For local dev you can just leave this as it is
DJANGO_SECRET_KEY="secret"

# Match the Django dev server:
HOSTNAME=127.0.0.1:8000

# Match the DB you just created:
DB_NAME=webapp
DB_USER=webapp
DB_PASSWORD="secret"

# Delete these unless you have a need to set them:
RECAPTCHA_SITE_KEY=
RECAPTCHA_SECRET_KEY=
SLACK_API_URL=https://hooks.slack.com/services/<XXXXX>/<XXXXX>/<XXXXX>
SLACK_API_KEY=xoxb-XXXXX
SLACK_CHANNEL_ID=XXXXXXXXX
SLACK_MENTION_USER_ID=UXXXXXXXXX

# I suggest setting these to point to a Mailtrap.io instance:
MAIL_SMTP_PORT=25
MAIL_HOSTNAME=mail.mysite.com
MAIL_SMTP_USERNAME=admin
MAIL_SMTP_PASSWORD=secret

# Can just leave these
MAIL_FROM_ADDRESS=noreply@mysite.com
MAIL_TO_ADDRESS=helpdesk@mysite.com
MAIL_USE_TLS=true
```

For testing mail in dev, a
[Mailtrap.io](https://mailtrap.io)
account is very useful and takes 5 minutes to set up.

**Migrate and run**

```
# Migrate the blank database with the GMS schema
python manage.py migrate

# Run a development server and check it out in a browser
python manage.py runserver

# For static file serving, you may need to run with insecure:
python manage.py runserver --insecure
```

At this point the application should run, but the database will be empty.
We would like to create a seeder to populate the DB at some point but the site
should be functional without any data. You can create content using the
[admin panel](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Administration#admin-panel-overview)
once you have created and logged in with a
[superuser account](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Administration#user-management).

---

### Application overview

Django project root: `galaxy-media-site/webapp`

Like most modern Django projects, the backend has been split into apps to separate
the logic and make it easier to navigate. App folders can be found in the
project root:

- `home` - landing pages, notices, about, request forms, arbitrary pages (`/page.html`)
- `events` - list and display events
- `news` - list and display news items, news feed web scrapers (e.g. BioCommons)
- `people` - the Galaxy team

There is also a `utils` folder for general utilities that don't belong to any
particular app and are reused throughout the project.
