- Wiki pages are now [live](https://github.com/beatonma/django-wm/wiki/)!

- `MentionableMixin`:
  - Removed `slug` field. If you use this field you can restore the previous behaviour by adding the following to your model.

    ```python
  
    class MyModel(MentionableMixin, models.Model):
        slug = models.SlugField(unique=True)
  
        @classmethod
        def resolve_from_url_kwargs(cls, slug, **url_kwargs):
            return cls.objects.get(slug=slug)
    ```
  - Deprecated method`all_text`, replaced by `get_content_html`. Overriding `all_text` still works for now but will log a warning asking you to rename the method.
  - `allow_outgoing_webmentions` default now configurable via settings.WEBMENTIONS_ALLOW_OUTGOING_DEFAULT. This change requires you to run `makemigrations` to update your existing models.

- Moved template files to `mentions` sub-directory. If you have custom overrides of these templates in your root `templates/` directory please move them to `templates/mentions/`.

- Added `urlpatterns` helper functions `mentions_path`, `mentions_re_path` for simpler setup.
  - More straightforward view-to-model mapping.
  - Removes the need to implement `resolve_from_url_kwargs` on your MentionableMixin implementation.

- Added user agent header to all network requests.
  - Customisable via `settings.WEBMENTIONS_USER_AGENT: str`.

- Support for [Wagtail](https://wagtail.org/).
  - `Page` models should implement `MentionableMixin` as usual.
  - `RoutablePageMixin` should use the new `@mentions_wagtail_path`, `@mentions_wagtail_re_path` decorators in place of the Wagtail equivalents `@path`, `@re_path`.
    - These work essentially the same `mentions_path` and `mentions_re_path`.
  - If using RichTextField call `richtext` on any RichTextField values in `get_content_html`:
  ```python
  from wagtail.templatetags.wagtailcore_tags import richtext
  
  def get_content_html(self) -> str:
      return f"{richtext(self.overview)} {richtext(self.body)}"
  ```