1. Inherit `MentionableMixin` in the model(s) you want to support webmention functionality. These models must implement the methods `get_content_html` and `get_absolute_url`.


    ```python
    # models.py
    from mentions.models.mixins.mentionable import MentionableMixin

    class Article(MentionableMixin, models.Model):
        author = models.CharField(max_length=64)
        title = models.CharField(max_length=64)
        content = models.TextField()

        def get_content_html(self) -> str:
            """HTML-formatted text"""
            return self.content

        def get_absolute_url(self) -> str:
            return reverse("article", args=[self.pk])

        def __str__(self):
            return f"{self.author}: {self.title}"
    ```


1. Set up your `urlpatterns` entry to allow us to find your model instance.

    ```python
    # urls.py
    from mentions.helpers.urls import mentions_path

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
