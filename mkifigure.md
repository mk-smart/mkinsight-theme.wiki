# mkifigure

Shortcode to provide single figures. mkifigure features are:

- support to list of URL (comma separated) in the ``link`` field
- parsing of URLs to highlight external links, internal links and links to file
- highlight of numbers, percentage and ranks within the ``text`` field
- svg ``icon``s to be selected from the [list of icons](https://github.com/mk-smart/mkinsight-theme/wiki/List-of-Icons)

Example of usage:

```
[mkifigure 
     link="/internal-page, http://kmi.open.ac.uk, http://mkinsight/new-file.csv"
     icon="map"
     text="Increase of awsomness of 90.5%, this new feature is at the 1st position of usefulness"
 /]
```
Example of the final result
![mkiinfo example](https://github.com/mk-smart/mkinsight-theme/blob/master/mkifigure.png?raw=true)