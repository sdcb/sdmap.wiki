* #include
* #val
* #prop
* #iif
* #hasProp
* #isEmpty
* #isNotEmpty
* #isNull
* #isNotNull
* #isEqual
* #isNotEqual
* #isLike
* #isNotLike
* #iterate

iterate for the query object itself, example:

`sql v1{#iterate<',', sql{#prop<Id> #prop<Name>}}`
* #each

iterate for a property for query object, example:

`sql v1{#each<A, ',', sql{#prop<Id> #prop<Name>}}`