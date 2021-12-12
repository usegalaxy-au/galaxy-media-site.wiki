# Site administration
---

Administering content on the site is supposed to be intuitive, and most people will just need a brief overview to get started.
However, there are a few topics that are worth describing in some detail:

- Login and user management
- News and Event entries
- Markdown editing
- Uploading images

---

### Login

1. You must be logged in with a staff account in order to view the admin panel and update site content
1. While logged in, you may also notice some changes on the "public" site:
    - An 'Admin' link appears in the navbar (access the admin panel)
    - Links to edit content appear
    - Unpublished material is visible
1. Log in and out with the link in the top-right corner of the site. The login link is barely visible until mouseover to reduce the likelihood of public users trying to log in:

<!-- show login link -->

---

### User management

1. A superuser login should be created when the site is deployed for the first time. If there are no known admin logins to the site, you'll need to SSH into the server and create one on the command line. This will prompt you to enter a username and password for the new account:

    ```sh
    cd <site-root>/webapp
    python manage.py createsuperuser
    ```
1. Once a superuser has logged into the site, creating a new user is easy in the admin panel:

    <!-- Add user admin panel -->

1. Users can be easily created, updated and deleted from within this page.
1. Ensure that you select the "Staff" option, and select either specific permissions or "Superuser" status.
1. Superusers can update anyone's password from within here, so mutual trust is a must!
