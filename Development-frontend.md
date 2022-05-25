# HTML templates

The GMS frontend is nothing fancy, just templated HTML. If you know HTML and
CSS, you should be able to figure this out no worries.

### What is a template?

A template is an HTML page containing markers telling Django where to inject data.
In contrast to a regular HTML file which is static and displays only hard-coded
values, Django templates are dynamically rendered for each request, typically
with information from the database. The syntax is simple and takes just a few
minutes to understand.

In brief, a Django "view" will pass some data to a template for rendering.
Variables from that data can then be accessed in the template using
double-braces, like `{{ variable_name }}`.

Let's pretend that a user has requested the "My car" page. A variable named `car`
has been passed to the template for rendering. We can write the template like so:

```
<div class="car">
  <p> Car brand: {{ car.brand }} </p>
  <p> Car model: {{ car.model }} </p>
</div>
```

After rendering, the response to a user might look like this:

```
<div class="car">
  <p> Car brand: Honda </p>
  <p> Car model: Civic </p>
</div>
```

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
[about.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/about.html):

```html
<!-- about.html:41 -->
    <section id="about" class="show">
      {% include 'home/snippets/about/about.html' %}
    </section>
```

Throughout the codebase, you will see that nearly all templates start by
"extending" the
[header.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html)
file:

```html
{% extends 'home/header.html' %}
```

The header file contains components that are consistent across the site, like
the navigation bar and footer. Give it a look, and you'll see a lot of
boilerplate HTML. You'll also see some `block` tags where child content will
be injected:

```html
{% block head %}
  <!-- This is where the child template's "head" block will be injected -->
{% endblock %}
```

Take a look back at
[about.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/about.html).
You can see the `head` block that will be injected into the header:

```html
{% block head %}
<link rel="stylesheet" href="{% static 'home/css/about.css' %}">
{% endblock %}
```

[header.html](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html)
contains four blocks that can be extended in child templates:

- `head` - `<head>` content such as `<meta>` tags and embedded `<link>` tags
- `body` - content for the `<body>` (all visible UI components)
- `script` - arbitrary javascript blocks
- `onload` - javascript to be included on completed document load

---

### Static files

Static files include images, JavaScript and css files. The file structure is
very similar to that of templates.

Each app has a `static` folder which usually contains three subfolders:

- `css` - Style sheets to be sourced from HTML
- `img` - images to be sourced from HTML
- `js` - JavaScript files to be sourced from HTML

Like templates, these are nested in an `<app-name>` folder since they are
globally accessible across the project. in some apps there are other folders
in addition to the <app-name> folder. The `home` app is the busiest of them all
- take a look at [webapp/home/static/](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/static):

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

So if you're ever wondering which variables are available for a given template,
you should find the render line in the app's `views.py` file. If you open that
file and search for the template name (e.g. `index.hml`) you should find it
easily.

This is good for a reference, but we are now dipping into
[backend development](https://github.com/usegalaxy-au/galaxy-media-site/wiki/Development-backend),
so we won't go any further on this here.

**Global template variables**

All templates have access to a few global variables which includes information
like the server hostname and name e.g. `GALAXY_SITE_NAME`. Please see
[context_processors.py](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/context_processors.py)
for a full, up-to-date reference of globally-available template variables. You
can see these being used in
[header.html:8](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/header.html).

---

### Adding arbitrary HTML pages

If you would like to add a page with some static HTML content, there is an
simple mechanism to do that already. Just add your HTML file into
[webapp/home/templates/home/pages](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/pages)
and it can be accessed at `mysite.com/newpage.html`. See the
[webapp/home/templates/home/pages](https://github.com/usegalaxy-au/galaxy-media-site/tree/main/webapp/home/templates/home/pages/list-of-institutions.html)
as an example.

**Note:** these templates are served by a single view function and therefore
data cannot be passed as template variables. Global template variables are still
accessible.
