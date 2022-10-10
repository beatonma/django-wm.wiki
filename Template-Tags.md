## `WebmentionHeadMiddleware`

To use these template tags, first add `{% load webmentions %}` to the top of your template file.


### {% webmentions_endpoint %}

Include this in your HTML `head` to help other websites find your webmention endpoint.

<details><summary>Example</summary>

```html
{% load webmentions %}
<html>
<head>
    ...
    <!-- Renders as <link rel="webmention" href="/your-endpoint/" /> -->
    {% webmentions_endpoint %}
</head>
...
```
</details>
