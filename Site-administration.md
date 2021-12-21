Administering content on the site is supposed to be intuitive, and most people will just need a brief overview to get started.
However, there are a few topics that are worth describing in some detail:

- Login and user management
- News and Event entries
- Markdown editing
- Uploading images

---

## Login

1. You must be logged in with a staff account in order to view the admin panel and update site content
1. While logged in, you may also notice some changes on the "public" site:
    - An 'Admin' link appears in the navbar (access the admin panel)
    - Links to edit content appear
    - Unpublished material is visible
1. Log in and out with the link in the top-right corner of the site. The login link is barely visible until mouseover to reduce the likelihood of public users trying to log in:

<!-- show login link -->

---

## User management

1. A superuser login should be created when the site is deployed for the first time. If there are no known admin logins to the site, you'll need to SSH into the server and create one on the command line. This will prompt you to enter a username and password for the new account:

    ```sh
    cd <site-root>/webapp
    python manage.py createsuperuser
    ```
1. Once a superuser has logged into the site, creating a new user is easy in the admin panel:

    ![add user form](https://github.com/neoformit/galaxy-content-site/blob/225ffcdc35a30ee6d74277672bbe2f040b9b5ace/.img/admin-add-user.png)

1. Users can be easily created, updated and deleted from within this page (including password reset).
1. Ensure that you select the "Staff" option, and select either specific permissions or "Superuser" status.
1. Superusers can update anyone's password from within here, so trust is essential!

---

## Landing page notices

Galaxy admins often wish to post notices on the landing page to inform users of new features, site maintenance etc.

Notices can be managed through the Notice model in the admin panel.

- Create new Notices
- Modify existing Notices

<!-- Notice list view -->

Set a Notice as "Enabled" to display it on the landing page:

<!-- Notice enabled on landing page -->

#### Fields

**Class**
Notices have three "classes" that will affect the colour of the displayed notice:
- Info
- Warning
- Danger

**Title**: a title to be displayed on the notice

**Body**: a message for the body, written as valid markdown

---

## People

This is where Galaxy team members can be added, to be displayed on a "people" page of the media site:

<!-- people page -->

#### Fields

The usual "profile" fields: name, position, email, phone, location. First and last name are the only required fields.

**GitHub**: Personal GitHub username  (e.g. janesmith70)
**Gitter**: Gitter identity (e.g. janesmith70)
**Twitter**: Twitter handle (e.g. janesmith70)
**Image**: upload a profile image
**Bio**: not currently displayed, but could be implemented in future

<!-- people admin form -->

---

## Event posts

This is the most elaborate entry - there are lots of attributes to capture. There is also a mechanism to upload images to be rendered into the body markdown in the Event form.

#### Fields

**Title**: title for the event
**Body**: the main content for the post, written as valid markdown
****:
****:
****:
****:
****:
---

## News posts

---

## API tokens

