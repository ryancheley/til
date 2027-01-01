Sorting NULLs in a Django Model

TLDR: there is a way to sort null values in Django so that they go where you want them to

## Discovery

I came across it reading [Jeff's blog post](https://jefftriplett.com/2026/building-a-todo-list-mcp-server-with-django-and-django-mcpz/)

## Explanation

Per Jeff Triplett:

> The `nulls_first` and `nulls_last` ordering keeps open todos ahead of finished ones, and dated todos ahead of undated ones, on every database. Postgres and SQLite sort NULLs differently, so it is worth being explicit.

## Example

```python
class Meta:
    ordering = [
        models.F("completed_at").asc(nulls_first=True),
        models.F("due_date").asc(nulls_last=True),
        "created_at",
    ]
```

## Why It Matters

Being able to determine how NULL values get sorted helps for things like TODO items where the finished date is NULL and you may want those at the top of a list

## Source

[Jeff's blog post](https://jefftriplett.com/2026/building-a-todo-list-mcp-server-with-django-and-django-mcpz/)
