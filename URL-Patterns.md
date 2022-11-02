## Project `urlpatterns`

For `django-wm` to work, you will need to include its URLs to your project's `urlpatterns`. See [endpoints](Endpoints) for details.

```python
# your_project/urls.py

urlpatterns = [
    ...
    path("webmention/", include("mentions.urls")),
]
```


## App `urlpatterns`

In order to associate incoming webmentions with your [MentionableMixin](Models-and-Mixins.md#mentionablemixin) models, your `urlpatterns` will need to include some extra data. The following examples are equivalent to each other:


### <a id="path-helpers"></a>The succinct way

```python
# your_app/urls.py

urlpatterns = [
    mentions_path(
        "article/<int:article_id>/",
        ArticleView.as_view(),
        model_class=Article,
        model_field_mapping={
            "article_id": "id",
        },
        name="article",
    ),
]
```

Here, `model_field_mapping` is used to translate the captured kwarg `article_id` to the model field lookup `id`. This will generate a query of the form `Article.objects.get(id=kwargs.get("article_id"))`.

This may be omitted if your view and model both use the same names: if your mapping would be `{"id": "id"}` you don't have to include it.


### The verbose way

```python
# your_app/urls.py

urlpatterns = [
    path(
        "article/<int:article_id>/",
        ArticleView.as_view(),
        name="article",
        kwargs={
            "model_name": "sample_app.Article",
        },
        name="article",
    ),
]
```

```python
# you_app/models.py

class Article(MentionableMixin, models.Model):
    @classmethod
    def resolve_from_url_kwargs(cls, article_id: int, **url_kwargs):
        return Article.objects.get(id=article_id)
```