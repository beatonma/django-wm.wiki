### [h-card](http://microformats.org/wiki/h-card)

A container for information about a person or organisation. In `django-wm` this is represented by the [`HCard`](Models-and-Mixins#hcard) model and stores basic information about the author of a webmention.

### [Microformats](https://developer.mozilla.org/en-US/docs/Web/HTML/microformats)

Standardised annotations that can be added to components of a web page to provide additional information.

### [Webmention](https://indieweb.org/Webmention)

An open standard that enables decentralised interaction across the web.

In `django-wm` this is represented by two models:  

- [`OutgoingWebmentionStatus`](Models-and-Mixins#outgoingwebmentionstatus) for mentions that you send.  
- [`Webmention`](Models-and-Mixins#webmention) for mentions that you receive.  
