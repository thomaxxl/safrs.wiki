# Sort, page and select fields

## Sort records

Use a comma-separated list. Prefix descending fields with `-`. Include a unique tie breaker such as `id` for stable pages.

```http
GET /api/Users/?sort=name,-id
```

Use readable, filterable columns. A custom per-row field permission check can prevent sorting on fields other than `id`. Validate sort choices in the client. An unknown sort can fail on Flask and be ignored on FastAPI.

## Page a collection

These requests both ask for the second page of five rows.

```http
GET /api/Users/?sort=id&page[offset]=5&page[limit]=5
GET /api/Users/?sort=id&page[number]=2&page[size]=5
```

Offsets start at zero and page numbers start at one. Use one style at a time and send positive sizes. Invalid numbered pages fall back to the first page. A valid limit survives an invalid size. The default page size is 250 and the default maximum is 1,000. See [configuration](Configuration-Reference).

**Follow `links.next` until it is absent.** Resolve relative links against the API origin. Generated links use offset and limit even when you started with number and size. They retain the other query options and the parent path on relationship routes.

## Interpret counts

Count the entries in `data` for the number of records on this page. The meaning of `meta.count` and `meta.total` depends on the route.

| Route | Both metadata values describe |
| --- | --- |
| Main collection on either adapter, such as `/api/Books/` | All visible matches before paging |
| FastAPI to-many relationship | All visible matching members before paging |
| Flask to-many relationship with an ordinary list, including the quickstart | Members returned on the current page |
| Flask dynamic relationship or registry-protected target queried through SQL | All visible matching members before paging |

For example, with three matching books and `page[limit]=1`, the Flask quickstart can return `meta.total=1` alongside a valid `links.next`. Use the link to fetch the second book.

## Page an included collection

```http
GET /api/Users/?include=books&page[limit]=10&page[books][number]=2&page[books][size]=3
```

This returns up to ten users with books four through six for each user. The included page starts at offset zero unless the relationship has its own paging parameters. Its default limit comes from the main page. The parent offset does not move the child's page.

Use `page[books][offset]` and `page[books][limit]` to override the corresponding numbered values independently. An explicit offset of zero selects the start. Use the relationship name at each level, as in [nested includes](Relationships-and-Includes#limit-included-collections).

## Select attributes

```http
GET /api/Users/?fields[User]=name&include=books&fields[Book]=title
```

Use the resource type for each fieldset. An empty fieldset can return all readable attributes. Relationship entries can remain present when omitted from the list. Use `exclude=books` to omit a named relationship from serialization where needed. For access restrictions use [field permissions](Access-Control).
