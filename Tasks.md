Sending or receiving a webmention can take some time to complete so these processes are handled in tasks which run separately from your main server process.


## Running tasks

These tasks may be handled by [Celery](_Guides/Getting-Started/Getting-started-with-celery.md), or [batch processed](_Guides/Getting-Started/Getting-started-without-celery.md) by running the [`pending_mentions`](Management-Commands.md#pending_mentions) management command.


## Sending a webmention

When you save your [`MentionableMixin`](Models-and-Mixins.md#mentionablemixin) model instance, `django-wm` will scan its HTML content (via its `get_content_html` method) for `<a>` links.

For each link found, `django-wm` will:
1. Fetch the target of the link.
1. Check the response to find a [webmention endpoint](Endpoints#webmention).
1. If found, submit a webmention to that endpoint. This will look something like:  
```json
{
    "target": "https://their-domain.org/their-blog/",
    "source": "https://your-domain.org/your-article/"
}
```  
 1. The target server will/should then do some checks to verify your webmention.


## Receiving a webmention

Your [webmention endpoint](Endpoints#webmention) will receive a webmention which will look something like:  
```json
{
    "target": "https://your-domain.org/your-article/",
    "source": "https://their-domain.org/their-blog/"
}
```

`django-wm` will then:
1. Check that the `target` URL points to something on our server.
1. Fetch the source content.
1. Check that the source content actually contains a link to the `target`.
1. Parse the context of the `target` link in the `source` content to try and find an author's [`h-card`](Glossary#hcard) and any [microformat](Microformats) tags that add context to the webmention.
