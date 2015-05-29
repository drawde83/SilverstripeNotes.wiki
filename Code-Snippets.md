# using strings for templates
    $templ = SSViewer::fromString("\$Content");
    return $this->renderWith($templ);

## Notes
 * \$ so string doesn't interpret it as a variable.
 * array of data can be included using customise method.
 * [php nowdoc](https://php.net/manual/en/language.types.string.php#language.types.string.syntax.nowdoc) non interpreted multiline strings

## See Also
 * [http://api.silverstripe.org/3.1/class-ViewableData.html](http://api.silverstripe.org/3.1/class-ViewableData.html)
 * [http://api.silverstripe.org/3.0/class-SSViewer.html](http://api.silverstripe.org/3.0/class-SSViewer.html)