`django-wm` uses a number of models to keep track of webmention-related data. This page lists the main ones that you are likely to interact with along with some of their more useful attributes.


1. [Models](#models)
2. [Mixins](#mixins)

## Models

### HCard

A simple representation of an [h-card](http://microformats.org/wiki/h-card). Used to store basic information about the author of a [Webmention](#webmention) if available.


### OutgoingWebmentionStatus

Represents a [webmention](https://indieweb.org/Webmention) that you sent elsewhere.


### SimpleMention

A 'fake' [webmention](https://indieweb.org/Webmention) which you can create manually. You might want to do this if you see a link to your content on a site that does not support webmentions. May be associated with an [HCard](#hcard).


### Webmention

Represents a [webmention](https://indieweb.org/Webmention) that you received from elsewhere. May be associated with an [HCard](#hcard).


## Mixins

### MentionableMixin

This should be inherited by any model that you want to be capable of sending [webmentions](https://indieweb.org/Webmention). Your model must override the `all_text()` and `get_absolute_url()` methods. If your model does not have a `slug` field you must also override the `resolve_from_url_kwargs` `@classmethod`.

<details><summary>Example implementation</summary>

```python
    # Example implementation
    class Article(MentionableMixin, models.Model):
        author = models.CharField(max_length=64)
        title = models.CharField(max_length=64)
        content = models.TextField()

        slug = None  # Optionally remove `slug` field inherited from `MentionableMixin`

        def all_text(self) -> str:
            """Return the HTML-formatted content of your model.

            Any links found in this content will be treated as potential
            targets for submitting webmentions."""
            return self.content

        def get_absolute_url(self) -> str:
            """Return the URL path which represents"""
            return reverse("article", args=[self.pk])

        @classmethod
        def resolve_from_url_kwargs(cls, article_id: int, **url_kwargs) -> "Article":
            """Use URL path parameters to resolve the correct model instance.

            This method will receive the arguments defined in `urlpatterns`.
            """
            return Article.objects.get(pk=article_id)
```
</details>