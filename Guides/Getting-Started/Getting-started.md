## Overview

1. [Install `django-wm`](#installation)
2. [Add required settings](#add-required-settings)
3. [Update project urlpatterns](#project-urls-py)
4. [Add the mixin to your model(s)](#models)
5. [Update app urlpatterns](#app-urls-py)
6. [Update migrations](#update-migrations)
7. [Test it!](#test-it)



## Installation

PyPI: [django-wm](https://pypi.org/project/django-wm/)

### With `celery`

```bash
pip install django-wm[celery]
```

Please follow [these instructions](./Getting-started-with-celery.md) to set up Celery, then come back here for the rest.


### Without `celery`:

```bash
pip install django-wm
```

Please follow [these instructions](./Getting-started-without-celery.md), then come back here for the rest.


## Project code

> For reference, source code for an example project is available [here](https://github.com/beatonma/django-wm/tree/main/sample-project).

### Add required [settings](Settings):

In `settings.py`:

- Set `DOMAIN_NAME`:
    ```python
DOMAIN_NAME = "your.url.here"  # e.g. "beatonma.org"
    ```

- Add `mentions` to `INSTALLED_APPS`:
    ```python
INSTALLED_APPS = [
        ...
        "mentions",
]
    ```

- Add [`mentions.middleware.WebmentionHeadMiddleware`](../../Middleware#webmentionheadmiddleware) to `MIDDLEWARE`:
    ```python
MIDDLEWARE = [
        ...
        "mentions.middleware.WebmentionHeadMiddleware",
]
    ```

### Project `urls.py`:

```python
# yourproject/urls.py

urlpatterns = [
        ...
        path("webmentions/", include("mentions.urls")),
]
```


### Models

Include [`MentionableMixin`](../../Models-and-Mixins.md#mentionablemixin) in the model(s) you want to support webmention functionality.

Any models that include the mixin must implement the `get_content_html` and `get_absolute_url` methods:

   ```python
# models.py

from mentions.models.mixins import MentionableMixin

class Article(MentionableMixin, models.Model):
   content = models.TextField()

   def get_content_html(self) -> str:
       return self.content

   def get_absolute_url(self) -> str:
       return reverse("article", args=[self.id])
   ```


### App `urls.py`

Add `urlpatterns` metadata for any views that represent a `MentionableMixin` model instance. The `mentions_path` helper is the easiest way to do this - see [here](URL-Patterns) for details and further configuration options.

```python
# your_app/urls.py

from mentions.helpers import mentions_path

​￼urlpatterns = [
    ​￼mentions_path(
        "article/<int:article_id>/",
        ArticleView.as_view(),
        model_class=Article,
        ​￼model_field_mapping={
            "article_id": "id",
        },
        name="article",
    ),
]
```


### Update migrations:
   
   ```shell
python manage.py makemigrations
python manage.py migrate
   ```
   
### Test it!

[This page](https://beatonma.org/webmentions_tester/) accepts Webmentions and lets you send one to yourself, so you can check that both incoming and outgoing Webmentions work on your server.
