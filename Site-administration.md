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
1. Log in and out with the link in the top-right corner of the site. The login link is barely visible until mouseover to reduce the likelihood of public users trying to log into the admin panel.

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

Notices can be managed through the Notice model in the admin panel - `/admin/home/notice/`

- Create new Notices
- Modify existing Notices

![notice list view](https://github.com/neoformit/galaxy-content-site/blob/2ca64145a399a907a14bf35eb1f3cfd41d7e1da9/.img/admin-view-notices.png)

Set a Notice as "Enabled" to display it on the landing page:

![notice enabled on landing page](https://github.com/neoformit/galaxy-content-site/blob/2ca64145a399a907a14bf35eb1f3cfd41d7e1da9/.img/admin-notice-page.png)

#### Fields

- **Class**
Notices have three "classes" that will affect the colour of the displayed notice:
    - Info
    - Warning
    - Danger

- **Title**: a title to be displayed on the notice
- **Body**: a message for the body, written as valid markdown
- **Material icon**: a valid identifier for a Google Material Icons icon - this allows you to choose between thousands of icons to display beside the notice title. It takes a few seconds to [search and pick one](https://fonts.google.com/icons) - identifiers are shown below the icons.

---

## People

This is where Galaxy team members can be added, to be displayed on a "people" page of the media site:

![People page](https://github.com/neoformit/galaxy-content-site/blob/2ca64145a399a907a14bf35eb1f3cfd41d7e1da9/.img/admin-people-page.png)

Manage people entries - `/admin/people/person`

#### Fields

The usual "profile" fields: name, position, email, phone, location. First and last name are the only required fields.

- **GitHub**: Personal GitHub username  (e.g. janesmith70)
- **Gitter**: Gitter identity (e.g. janesmith70)
- **Twitter**: Twitter handle (e.g. janesmith70)
- **Image**: upload a profile image
- **Bio**: not currently displayed, but could be implemented in future

---

## Event posts

This is the most elaborate entry - there are lots of attributes to capture. There is also a mechanism to upload images to be rendered into the body markdown in the Event form. When you logged in as an admin you will notice that the Event and News forms are accessible as buttons on public pages (public users do not see these links):

![Events public list view](https://github.com/neoformit/galaxy-content-site/blob/2ca64145a399a907a14bf35eb1f3cfd41d7e1da9/.img/admin-events-page.png)


Manage Event entries - `/admin/event/events/`

![Events administration](https://github.com/neoformit/galaxy-content-site/blob/3f4c2295b54b5aac8666aa0cf8e4b44ea1f30f95/.img/admin-view-events.png)

#### Fields

- **Title**: title for the event (the only required field)
- **Body**: the main content for the post, written as valid markdown
- **Organiser name**: who is organising the event
- **Organiser email**: a valid email address for users to make contact
- **Location**: Relational field. Pick an existing address or create a new one with the "+" button
- **Timezone**: a valid Olson timezone (see [pytz package](https://pypi.org/project/pytz/) for reference)
- **Date/time start/end**: Start and end of the event
- **External**: A valid URL for external content, if hosted by someone else. Users will be directed here when they click on the event, so this replaces the body.
- **Tags**: choose existing or create new. Tags will be rendered as icons in list view and coloured text in page view.
- **Supporters**: choose existing or create new. Will display linked logos at the bottom of the page view.
- **Published**: Post will be visible to admins only until this is checked. This allows you to safely view and revise before publishing.
- **Event images**: Upload images to be linked in the body markdown

#### Images in markdown
The way this is implemented is a bit hacky to be honest - it could be improved. But it's not hard to do. Just upload an image or two to the "Event images" field and enter image tags in the markdown like so:

```md
![my image](img1)  <!-- The first image in the "Event images" field-->

Some content, blah blah blah

![my image](img2)  <!-- The second image in the "Event images" field -->
```

Take note of the image order in the "Event images" upload field. The URI of the first image will be inserted into `[img1]`, and so on. They can be reference in any order in the body. By default, they are displayed with `width: 100%; height: auto;`. If you want something smaller just tag them with html instead and specify `width`:

```html
<img src="img1" width="200">
```

After saving, you will notice that the `img1` tag has been replaced with a real URI.

**Watch out**: When modifying an Event and replacing/updating an existing image in "Event images", the old URI will not be replaced. You'll have to tag it in the body again (`img1`) for it to re-render.

---

## News posts

---

## API tokens

