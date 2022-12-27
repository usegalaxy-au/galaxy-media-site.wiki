# HTML templates

The GMS frontend is mostly nothing fancy, just templated HTML. If you know HTML
and CSS, you should be able to figure this out no problem. There are a
[few areas using JavaScript](#javascript)
that are explained later, in particular the [About page](#the-about-page) and
[webforms](#webforms) which have more "moving parts".

### What is a template?

A template is an HTML page containing markers telling Django where to inject data.
In contrast to a regular HTML file which is static and displays only hard-coded
values, Django templates are dynamically rendered for each request, typically
with information from the database. The syntax is simple and takes just a few
minutes to understand.

In brief, a Django "view" will pass some data to a template for rendering.
Variables from that data can then be accessed in the template using
double-braces, like `{{ variable_name }}`.

<br>

Let's pretend that a user has requested the "My car" page. A variable named `car`
has been passed to the template for rendering. We can write the template like so:

```
<div class="car">
  <p> Car brand: {{ car.brand }} </p>
  <p> Car model: {{ car.model }} </p>
</div>
```

<br>

After rendering, the response to a user might look like this:

```
<div class="car">
  <p> Car brand: Honda </p>
  <p> Car model: Civic </p>
</div>
```

<br>

Check the full
[Django template language reference](https://docs.djangoproject.com/en/4.0/ref/templates/language/)
for everything you need to know. It's similar to Jinja2, which is also used in
other places in the Galaxy Project (e.g Ansible templates).

More on [template variables](#template-variables) later.

---

### Template file structure

Each app has its own templates folder, containing subfolders of templates.
When referencing a template path, Django treats all app template folders as a
single root. This allows templates to be referenced between apps, thus reusing
the code. All the HTML used in the project can be found under `<app>/templates/`
folders.

**Examples**

Take a look at the "About" page template:
[webapp/home/templates/home/about.html](https://github.com/usegalaxy-au/galaxy-media-site/blob/main/webapp/home/templates/home/about.html)

- It's in the `home` app
- In the `home` template subfolder

We can reference this template globally like so:
`home/about.html`

When we look at the "About" page structure, you'll see that it has been broken
into a number of "snippets", each containing a different tab in the UI.
The snippets can be found under
[webapp/home/templates/home/snippets/about](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/snippets/about)
and we can see them being "included" in
[about.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/about.html).
Snippets are a great way to break up large, awkward HTML pages into small, manageable
files that can be "included" anywhere across the site:

```html
<!-- about.html:49 -->
    <section id="terms-of-service">
      {% include 'home/snippets/about/terms-of-service.html' %}
    </section>
```

<br>

Throughout the codebase, you will see that nearly all templates start by
"extending" the
[header.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html)
file:

```html
{% extends 'home/header.html' %}
```

<br>

[header.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html)
contains components that are consistent across the site, like
the navigation bar and footer. Give it a look, and you'll see a lot of
boilerplate HTML. You'll also see some `block` tags where child content will
be injected:

```html
{% block head %}
  <!-- This is where the child template's "head" block will be injected -->
{% endblock %}
```

<br>

Take a look back at
[about.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/about.html).
You can see the `head` block that will be injected into the header HTML:

```html
{% block head %}
<link rel="stylesheet" href="{% static 'home/css/about.css' %}">
{% endblock %}
```

<br>

[header.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html)
contains four blocks that can be extended in child templates:

- `head` - `<head>` content such as `<meta>` tags and embedded `<link>` tags
- `body` - content for the `<body>` (all visible UI components)
- `script` - arbitrary javascript blocks
- `onload` - javascript to be included on completed document load

Note that all this template rendering takes place in the *backend*, on the
server. If you inspect the HTML of the landing page in your browser
(`mysite.com`) and compare it to its source,
[index.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/index.html),
you won't see any template tags, only the header and index HTML blocks
joined into one great HTML page. How ugly it would be to write all this for
every page! Django does it all for us.

---

### Static files

Static files include images, JavaScript and css files. The file structure is
very similar to that of templates.

Each app has a `static` folder which usually contains three subfolders:

- `css` - Style sheets to be sourced from HTML
- `img` - images to be sourced from HTML
- `js` - JavaScript files to be sourced from HTML

<br>

Like templates, these are nested in an `<app-name>` folder since they are
globally accessible across the project. in some apps there are other folders
in addition to the <app-name> folder. The `home` app is the busiest of them all -
take a look at [webapp/home/static/](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/static):

```
home/static/
├── favicon/
├── home
│   ├── css
|   |   ├── ...
|   |   └── about.css
│   ├── img
|   |   ├── ...
|   |   └── ga-logo.png
│   └── js/
├── logos
│   └── footer/
└── vendor
    ├── fontawesome-5.15.4
    └── material-icons.css
```

The CSS, images and javascript files relating to `home` templates can be found
under `home`. But there are also some globally accessible favicons, logos
(for the footer) and vender files (third party css/js libraries).

<br>

We just saw how these can be referenced in the `about.html` template. As with
templates, all subfolders of `static/` are globally accessible and can be
referenced from any app in the project. To reference static files,  we must load
and use the `static` template tag:

```html
{% load static %}

{% block head %}
<link rel="stylesheet" href="{% static 'home/css/about.css' %}">
{% endblock %}
```

> In production settings (./webapp/settings/prod.py) you'll notices that we are
> using `django.contrib.staticfiles.storage.ManifestStaticFilesStorage` for
> static file storage. This enables a mechanism known as "cache busting", which
> forces browsers to reload static files that have been updated. This is done
> by appending a checksum to static file names served in production. Django
> handles all of this - the above `href` is rendered with the correct filename
> and the `manage.py collectstatic` command creates the filenames as the static
> assets are collected. If you visit GMS prod and look at devtools>*sources*
> you'll see the checksums in static file names. You'll see that Galaxy does
> this too. This feature is useful when we are updating existing HTML/CSS/Js
> because the page will often break if the browser loads cached (old)
> assets against updated HTML.

<br>

We can reference images in a similar manner. Check out the Galaxy Australia
logo in the landing page template
[webapp/home/templates/home/index.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/index.html):

```html
<!-- index.html:21 -->
      <img id="header-logo" src="{% static 'home/img/ga-logo.png' %}" alt="Galaxy Australia Logo">
```

---

### Template variables

At the start, we talked about template variables - data that can be rendered
into the HTML. But what variables are available? Where is that defined?

You are relying on the backend developer (which may also be you) to pass these
variables to the template. This happens in the `appname/view.py` file.

<br>

For the "car" example shown previously, the `views.py` function might pass the
`car` data to a template like this:

```py
return render(request, 'home/cars.html', {
    'car': {
      'model': 'Civic',
      'brand': 'Honda',
    },
})
```

<br>

So if you're ever wondering which variables are available for a given template,
you should find the render line in the app's `views.py` file. If you open that
file and search for the template name (e.g. `index.hml`) you should find it
easily.

This is good for a reference, but we are now dipping into
[backend development](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Development-backend),
so we won't go any further on this here.

<br>

**Global template variables**

All templates have access to a few global variables which includes information
like the service name e.g. `GALAXY_SITE_NAME`. Please see
[context_processors.py](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/context_processors.py)
for a full, up-to-date reference of globally-available template variables. You
can see these being used in
[header.html:8](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html).

---

### Adding arbitrary HTML pages

If you would like to add a page with some static HTML content, there is an
simple mechanism to do that already. Just add your HTML file into
[webapp/home/templates/home/pages](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/pages)
and it can be accessed at `mysite.com/newpage.html`. See
[list-of-institutions.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/pages/list-of-institutions.html)
as an example for writing one of these pages. We link to this page elsewhere like
`href="/institutions"`

<br>

**Note:** these templates are served by a single view function and therefore
data cannot be passed as template variables. Global template variables are still
accessible.

---

### JavaScript

Js source can be found under `<appname>/static/<appname>/js/` for each app.
There are a few areas of the frontend using Js that are a little complicated,
and are explained here:

- [admin-mde.js](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/static/home/js/admin-mde.js) - create markdown input widgets in admin forms for events, news and notices
- [admin-required-fields.js](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/static/home/js/admin-required-fields.js) - add a "required" label next to required fields in admin forms

You can see these files being injected into the
[EventAdmin interface](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/events/admin.py),
but this is all handled in the backend.

<br>

**Inline JavaScript**

You will see a bit of this in the HTML templates under `{% block script %}`
and/or `{% block onload %}`. With the exception of
[webforms](#webforms) and the [about section](#the-about-page), this is mostly confined to two files:

<br>

[header.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html)

- Fade in material icons when they have loaded (otherwise we see ugly text for a moment after page load)
- Define the `inIframe()` function so we can ask at any time whether the site is currently inside an iframe (for conditional rendering)
- Enable bootstrap tooltips
- Render "unpublished" icons next to any unpublished content for logged-in admin users
- Disable all links to `usegalaxy.org.au` if in an iframe (prevent galaxy-in-galaxy)

<br>

[index.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/index.html).

- Wait until `<iframes>` have all loaded before remove loading animation
  and revealing the Grafana widgets. This stops them looking ugly while they
  load.
- Animate notice rotation (the banner-style notices shown beneath the navbar) - coming soon.

---

# Webforms

The site exposes three webforms which are found under the "Support" link in the
navbar. This brings you to a support menu
([menu.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/menu.html))
with three webforms to choose from:

- [support.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/support.html)
- [tool.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/tool.html)
- [quota.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/quota.html)

*N.B. the tool form is an interface for the `ResourceRequestForm` which actually takes
requests for both tools and datasets. This will become apparent if you step through
the "Request tool/dataset" UI at `mysite.com/request/tool`.*

<br>

These are basic bootstrap froms, with a sprinking of JavaScript to make them
clean and intuitive. At the bottom of each of the three HTML templates you will
see some inline JavaScript which defines the behaviour of the forms fields with
JQuery. For example, they all have this submit behaviour, which disables the
submit button and replaces the button text with a loading animation:

```js
// support.html:78

$('form').submit( (e) => {
  $('button[type="submit"]').prop('disabled', true);
  $('button[type="submit"]').html('<i class="fas fa-sync-alt fa-spin"></i>');
});
```

<br>

If an `.errorlist` element exists, it means there was a problem with a
submitted form. We help the user by scrolling to the first one, if one exists:

```js
// tool.html:270

$('.errorlist') && setTimeout(function() {
  window.scrollTo({
    top: $('.errorlist').offset().top - 100,
    left: 0,
  })
}, 500);
```

<br>

And there are lots of JQuery blocks to control the display of elements as the
user interacts with the form. This block controls the display of "Toolshed
help" elements, depending on whether the user has selected the "Toolshed
available" checkbox. If they check this box, elements with the `toolshed-yes`
class will be displayed, and those with `toolshed-no` will be hidden, and
vice-versa:

```js
$('#toolshedAvailableInput').click(function() {
  this.checked ?
    $('.toolshed-yes').fadeIn(500) && $('.toolshed-no').hide()
    : $('.toolshed-yes').hide() && $('.toolshed-no').show();
});
```

<br>

[quota.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/quota.html)
has a slightly weird bit of JavaScript. There is one field which has an
optional 'other' text input:

![Quota request form](.img/quota-space-more.png)

There is a field named `disk_tb` to capture the radio button choice, plus an
optional `disk_tb_other` field to capture the "More" text, if this is selected.
The backend will examine the submitted form, and ensure that the `disk_tb` field is
populated with either the selected or typed value before dispatching the email.

---

# The About page

This is another place with a bit of JavaScript sprinkled in to make it work
nicely. On this page we have a lot of content/text, so we have split it into
tabs to make navigation easier. It's all on
[one HTMl page](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/about.html),
but the tab contents have been split into
[snippets](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/snippets/about)
to make it easier to work on.

Let's have a look at
[about.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/about.html).

We have an addition navbar, for navigating the About page:

```html
<div class="about-nav">
  <button class="active" type="button" name="about" onclick="selectPage('about')">
    About
  </button>

  <button type="button" name="feature-catalogue" onclick="selectPage('feature-catalogue')">
    Feature catalogue
  </button>

  ...

</div>
```

<br>

Each navbar button calls the `selectPage()` function to change the page. You
can see that this function has to do quite a bit of work to make a clean
transition:

```js
function selectPage(id) {
  // Select a <section> to display
  $('section').removeClass('show');
  $(`#${id}`).addClass('show');
  // Update the navbar
  $('.about-nav button').removeClass('active');
  $(`.about-nav button[name="${id}"]`).addClass('active');
  // Update the URL bar location, so users can link to this page
  history.pushState({}, '', `#${id}`);
}
```

<br>

We also have the `scrollToId()` function which allows us to change the tab and
scroll to the element of the given ID. There is quite a bit of logic around this
to make sure that we switch to the correct tab and scroll smoothly to the
element. You'll see all this carried out in the `{% block onload %}` block
where we check the URL after page load, and if it contains a hash e.g.
`mysite.com/about#operational-partners`, we switch and scroll the user to the
specified element.

---

# The web admin

If you log into GMS, you will see an "Admin" link appear in the website navbar,
which takes you to the admin panel. This is where content management occurs.
We haven't written much of this frontend - there are no HTML pages for it in
the codebase. Instead we are just tweaking Django's built-in admin feature.
For each app, these tweaks can be found in `<appname>/admin.py`.

The only exception to this is
[apitoken-form.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/news/templates/news/admin/apitoken-form.html),
where we have injected a `help_text` variable into the "creation form" template.
This text is then displayed at the top of the form. We are wandering into backend
development again, but you can see how this has been handled in
[webapp/news/admin.py](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/news/admin.py).

Generally, modifications to the admin are taken care of in the backend. If
something in the admin UI needs to be tweaked, we generally try to find a
backend "Django admin" way to do it in `admin.py`. Otherwise, we can make a
patch with JQuery as seen in
[admin-required-fields.js](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/static/home/js/admin-required-fields.js).
