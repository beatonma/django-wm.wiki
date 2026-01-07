> [!WARNING]
> `python manage.py migrate` required to apply URLField changes.

- Increased `max_length` on all `URLField`s from 200 (Django default) to 500 to fix [#57](https://github.com/beatonma/django-wm/issues/57).