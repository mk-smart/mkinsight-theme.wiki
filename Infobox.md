MKIInfobox shortcode generates a list of collapsed text sections.

![mkiinfo example](https://github.com/mk-smart/mkinsight-theme/blob/master/mkiinfo.png?raw=true)

``mkiinfobox`` shortcode delimitates a list of ``mkiinfo`` shortcodes. A ``mkiinfo`` block has a ``title`` and a default position ``open``: ``1 = open`` ``0 = close``, it wraps an HTML.

Code example:
```
[mkiinfobox]
...
[mkiinfo title="Facts" open="1"]
...
[/mkiinfo]
...
[/mkiinfobox]
```

