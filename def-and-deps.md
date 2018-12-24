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

Otherwise, the final result is(nothing):
```
```

## Remark
Only top-level #def can be processed.