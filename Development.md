Galaxy Media Site (GMS) is built with the
[Django](https://www.djangoproject.com/)
framework and uses a lot of conventional Django logic to get things done.
Aside from that, there are a lot of HTML templates and CSS for building the
frontend - and a sprinkling of Javascript just to make things work.

If you're looking to do some work on the frontend, you can probably dive
straight in if you are familiar with HTML and CSS. A lot of the styling is
[Bootstrap 5](https://getbootstrap.com/docs/5.0/getting-started/introduction/)
so check that out if you aren't familiar.

For any serious work on the backend, an understanding of the Django framework
is essential. If you are literate in Python, you can pick up the basics in a
week with this
[highly-recommended course](https://www.youtube.com/watch?v=FNQxxpM1yOs&list=PLQVvvaa0QuDeA05ZouE4OzDYLHY-XH-Nd&ab_channel=sentdex).
If you are not familiar with Python, give yourself an additional week and
[start here](https://www.youtube.com/watch?v=eXBD2bB9-RA&list=PLQVvvaa0QuDeAams7fkdcwOGBpGdHpXln&ab_channel=sentdex).

By design, the codebase leans heavily on conventional Django mechanisms. This
means that as long as you understand how Django works, you should understand how
this application works. If you are not familiar with Django and want to
know how a robust web application can be built, it is a great framework to
learn and is used for several satellite projects in the Galaxy Project.

---

### [Frontend development](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Development-frontend)
### [Backend development](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Development-backend)

---

### Contributing

- All code should be formatted to PEP8
- Fork, branch and make a pull request
- Currently there are no tests, but we should aspire to getting some coverage in each app's `test.py`

---

### Application overview

Like most modern Django projects, the backend has been split into apps to separate
the logic and make it easier to navigate. There is a folder for each:

- `home`
- `events`
- `news`
- `people`

There is also a `utils` folder for general utilities that don't belong to any
particular app and are reused throughout the project.
