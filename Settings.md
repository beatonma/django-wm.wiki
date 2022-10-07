`django-wm` can be customised via your project's `settings` module.

1. [Required settings](#required-settings)
2. [Optional settings](#optional-settings)
3. [Sample `settings.py`](#sample)


## Required settings

You must include:
- `DOMAIN_NAME: str`: The name of your server. This is used to build absolute URLs to your content.


## Optional settings

The rest of the settings are optional and have the types and default values shown below.


### <a id="WEBMENTIONS_ALLOW_SELF_MENTIONS"></a>Allow self-mentions
`WEBMENTIONS_ALLOW_SELF_MENTIONS: bool = True`

Whether to send webmentions to content on your own server.


### <a id="WEBMENTIONS_AUTO_APPROVE"></a>Auto-approve
`WEBMENTIONS_AUTO_APPROVE: bool = False`

Whether received webmentions are automatically approved for public display. If `False`, received webmentions will be hidden from view until manually approved.


### <a id="WEBMENTIONS_DASHBOARD_PUBLIC"></a>Public Dashboard View
`WEBMENTIONS_DASHBOARD_PUBLIC: bool = False`

Whether the [Dashboard View](./Views.md#dasboard) can be accessed by anonymous users. If `False`, only users with [permission](Permissions.md#view_webmention_dashboard) can access it.


### <a id="WEBMENTIONS_INCOMING_TARGET_MODEL_REQUIRED"></a>Model required
`WEBMENTIONS_INCOMING_TARGET_MODEL_REQUIRED: bool = False`

Whether an incoming webmention needs to resolve to a [model](./Models#mentionablemixin) to be accepted. If `False`, received webmentions may target any accessible page on your server.


### <a id="WEBMENTIONS_MAX_RETRIES"></a>Retry attempts
`WEBMENTIONS_MAX_RETRIES: int = 5`

Maximmum number of times to retry processing of a webmention.


### <a id="WEBMENTIONS_RETRY_INTERVAL"></a>Retry interval
`WEBMENTIONS_RETRY_INTERVAL: int = 600`

Minimum time in seconds to wait before trying to reprocess a webmention after a failed attempt.


### <a id="WEBMENTIONS_TIMEOUT"></a>Network timeout
`WEBMENTIONS_TIMEOUT: float = 10`

Maximum time in seconds to wait for network calls to complete.


### <a id="WEBMENTIONS_URL_SCHEME"></a>URL scheme
`WEBMENTIONS_URL_SCHEME: str = "https"`

May be either `https` or `http`. It should be `https`. This is used along with `DOMAIN_NAME` to build absolute URLs to your content.


### <a id="WEBMENTIONS_USE_CELERY"></a>Use Celery
`WEBMENTIONS_USE_CELERY: bool = True`

Whether to use [Celery](https://docs.celeryq.dev/en/stable/) for processing webmentions. If `False`, you will need to run `python manage.py pending_mentions` to process webmentions.



# Sample
