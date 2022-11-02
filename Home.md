Welcome to the `django-wm` wiki!

- [What is `django-wm`?](#what-is-django-wm)
- [Getting started](_Guides/Getting-Started/Getting-started.md)
- [[Upgrading]]

## What is `django-wm`?

`django-wm` is a library that lets you add [Webmention](Glossary#webmention) functionality to your [Django](https://www.djangoproject.com/) project. It provides a Django app called `mentions` which contains all the tools you need in order to send and receive webmentions:

- [[Endpoints]]: receive and retrieve webmentions for your content.
- [[Middleware]] and [template tags](Template-Tags): make your endpoint discoverable.
- [Models and mixins](Models-and-Mixins): integrate webmentions with your own models.

