#Facts shortcode

``mkidactslist`` shortcode generates a list of facts. The list structure is defined bu sublists ``mkifacts``.
A ``mkifacts`` list is defined by a ``title`` and ``color``, it includes a list of ``mkifact`` statements, each statement wraps an html within a box. A ``mkfact`` has a property ``icon``.

![MKIFacts example](https://github.com/mk-smart/mkinsight-theme/blob/master/mkifacts.png?raw=true)


Example
```
[mkifactlist]
[mkifacts title="Outcomes" color="blue"]
...
[mkifact icon="o"] ... [/mkifact]
[mkifact icon="o"] ... [/mkifact]
...
[/mkifacts]

[/mkifactlist]
```

