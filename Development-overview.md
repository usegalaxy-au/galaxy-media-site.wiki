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
learn and is used for several satellite projects in the Galaxy Project.

---

### Contributing

- All code should be formatted to PEP8
- Fork, branch and make a pull request
- Currently there are no tests, but we should aspire to getting some coverage in each app's `test.py`


### Application overview

Like most modern Django projects, the backend has been split into apps to separate
the logic and make it easier to navigate. There is a folder for each:

- `home`
- `events`
- `news`
- `people`

There is also a `utils` folder for general utilities that don't belong to any
particular app and are reused throughout the project.


### Dev setup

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
`.env.sample` to `.env` and modify to set credentials for the database you just
created:

```
DB_NAME=webapp
DB_USER=webapp
DB_PASSWORD="secret"
```

- Delete the fields for `RECAPTCHA`
- Delete the fields for `SLACK` (unless you want to play with Slack notifications)
- Set the `MAIL` field to something useful - I suggest setting up a
  [Mailtrap.io](https://mailtrap.io)
  account and using that.
