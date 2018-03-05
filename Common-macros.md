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

`sql v1{#isEqual<YourPropertyHere, "TheValueYouWantToCompare", sql {
SQL Statement here
 }> }`

* #isNotEqual
* #isLike
* #isNotLike
* #iterate

iterate for the query object itself, example:

`sql v1{#iterate<',', sql{#prop<Id> #prop<Name>}}`
* #each

iterate for a property for query object, example:

`sql v1{#each<A, ',', sql{#prop<Id> #prop<Name>}}`

* #def/#deps

`#def` and `#deps` are used to define dependencies for complex query like A will automatically enables B, when meets certain conditions. 

For example:
```
#def<A, "A text here">
#if(Condition)
{
    #deps<A>
    Condition text here
}
```

If `Condition` satisfied, `deps<A>` will auto enable `#def<A>`, and the final result is:
```
A text here
Condition text here
```