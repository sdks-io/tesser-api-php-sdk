
# Pagination

Pagination details

## Structure

`Pagination`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `page` | `float` | Required | Current page number | getPage(): float | setPage(float page): void |
| `limit` | `float` | Required | Items per page | getLimit(): float | setLimit(float limit): void |
| `total` | `float` | Required | Total number of items | getTotal(): float | setTotal(float total): void |
| `totalPages` | `float` | Required | Total number of pages | getTotalPages(): float | setTotalPages(float totalPages): void |
| `hasNext` | `bool` | Required | Has next page | getHasNext(): bool | setHasNext(bool hasNext): void |
| `hasPrev` | `bool` | Required | Has previous page | getHasPrev(): bool | setHasPrev(bool hasPrev): void |

## Example (as JSON)

```json
{
  "page": 1.8,
  "limit": 128.66,
  "total": 19.52,
  "total_pages": 188.86,
  "has_next": false,
  "has_prev": false
}
```

