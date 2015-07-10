
## Custom Search Filter

when subclassing searchfilter the following methods are abstract so need to be overridden.
* public function applyOne(DataQuery $query)
* public function excludeOne(DataQuery $query)

since I don't need them the functions are empty.

## See Also

* DataQuery
* SS_Database