## Tips and tricks for writing Ibis expressions

- After .join()s, refer to columns (for filters, aggregates, etc) from the join expression instead of from the base tables.  (This will require a .materialize() so the join expression knows what columns it has available.)
- lambda expressions are more general and robust than pandas expressions; they will always work, and never operate on a huge table accidentally.
- group_by() returns a GroupedTableExpr which is *not* a TableExpr, so the usual Table operations aren't accessible on it.  Needs to have an aggregate().  [Maybe GroupedTableExpr should inherit from TableExpr with a default behavior like .distinct() if no other aggregations are specified.]
- `.mutate()` is just sugar for `.projection()`.

## Possible pitfalls

```python
t[t.a] == t['a']
t[['a']] != t['a']
t[['a']] == t.projection(['a']) == t.select(['a'])
t['a', 'b'] == t.projection(['a', 'b'])
```

- Python `&` operator binds tighter than `==`
   - different from `and` which binds looser
- Ibis uses `&` to mean "and"
   - Python `and` binds more tightly than `==`, but `&` binds more loosely
   - therefore `&`ed expressions must always be wrapped in parentheses