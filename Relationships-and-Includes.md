# Relationships and includes

Use a SQLAlchemy relationship when one resource refers to another. Use `include` for a combined response and the relationship URL to browse or change the related records.

## Add books to the quickstart

In [Flask](API-Creation), set `Base = db.Model` after creating `db`. In [FastAPI](Quickstart-FastAPI), keep the existing `Base`. In either app, add this code after the `User` class and before `create_all()`.

```python
from sqlalchemy import Column, ForeignKey, Integer, String
from sqlalchemy.orm import relationship


class Book(SAFRSBase, Base):
    __tablename__ = "Books"
    id = Column(Integer, primary_key=True)
    title = Column(String, nullable=False)
    owner_id = Column(Integer, ForeignKey("Users.id"), nullable=True)
    owner = relationship("User", back_populates="books")


User.books = relationship("Book", back_populates="owner", order_by=Book.id)
```

Add `api.expose_object(Book)` alongside `api.expose_object(User)`. In Flask, keep both calls in the application context. Restart the app, then create a book.

```bash
curl -i "$API/Books/" -H 'Content-Type: application/vnd.api+json' \
  -d '{"data":{"type":"Book","attributes":{"title":"Dune"}}}'
```

## Change a relationship

Use the new book's ID in place of `1` if it differs. This PATCH assigns the book to user 1.

```bash
curl -i -X PATCH "$API/Books/1/owner" \
  -H 'Content-Type: application/vnd.api+json' \
  -d '{"data":{"type":"User","id":"1"}}'
```

Send identifiers in the top-level `data` member. Mutations can return a representation or `204` with an empty body. Fetch the relationship to see the new membership.

| Method | To-one, e.g. `/Books/1/owner` | To-many, e.g. `/Users/1/books` |
| --- | --- | --- |
| GET | Fetch the related record | Fetch a page of related records |
| POST | Unsupported. Flask returns `405`. Use PATCH | Add the identifiers in an array |
| PATCH | Assign one identifier or clear with `null` | Replace the entire collection with an array. Use `[]` to clear it |
| DELETE | Unlink the current identifier where supported. Prefer PATCH with `null` | Remove the identifiers in a nonempty array |

For example, `{"data":[{"type":"Book","id":"1"}]}` adds one book with POST. Sending the same body with PATCH removes every other book from that relationship. **Never send a single page as a replacement unless it is the entire desired collection.** Removing a link can fail with `409` when a foreign key cannot be cleared. Check ORM cascade settings before unlinking.

### Resource PATCH and relationship PATCH

For attribute-only edits, use `PATCH /Books/1/` and omit `relationships`. For an owner-only change, use `PATCH /Books/1/owner` as shown above. Both work in either [JSON:API mode](Compatibility). Two separate requests commit independently.

**Legacy mode (default).** Resource PATCH accepts unchanged, authorized linkage. Changed membership returns `403`. Missing targets return `404`. Either failure also rejects the attribute change. If a legacy client needs one transaction spanning several edits, consider an authorized [action](RPC).

**Strict mode.** To set both the title and the owner in one [transaction](Transactions-and-Sessions), send identifiers for the relationship on the resource itself. Run this after creating the book, with user 1 present.

```bash
curl -i -X PATCH "$API/Books/1/" \
  -H 'Content-Type: application/vnd.api+json' \
  -d '{"data":{"type":"Book","id":"1","attributes":{"title":"Dune (revised)"},"relationships":{"owner":{"data":{"type":"User","id":"1"}}}}}'
```

Each supplied relationship replaces its previous membership. Use `{"data":null}` to clear a to-one and `{"data":[]}` to clear a to-many. Omit a relationship to leave it untouched. SAFRS checks access to the supplied rows and permission to link and unlink. A missing owner returns `404` and leaves the title unchanged. Replacement that would delete an orphan through a cascade is rejected.

On strict resource POST, use identifiers for existing targets. Keep nested resource creation separate. Mixing identifiers with nested resource writes in the same array is rejected.

## Read related records

```http
GET /api/Users/1/books?sort=title&page[limit]=10
GET /api/Users/1/?include=books
GET /api/Users/1/?include=books.owner
```

Use the exact ORM property names. Join multiple include paths with commas. Match `relationships.books.data` identifiers to top-level `included` resources by the pair `(type, id)`. Shared resources can appear once, and a resource already in primary `data` may be omitted from `included`.

In legacy mode, empty inline linkage without an explicit include can mean the relationship was never loaded. In strict mode, an unrequested relationship may omit `data`. Follow the links in the resource's `relationships.books` object.

| Strict link | Example GET | Result |
| --- | --- | --- |
| `links.related` | `/api/Users/1/books` | Full book resources |
| `links.self` | `/api/Users/1/relationships/books` | Book identifiers such as `{"type":"Book","id":"1"}` |

For an unassigned owner, strict `GET /api/Books/1/relationships/owner` returns `200` with `data: null`. Use the original related URL for records in either mode.

## Limit included collections

```http
GET /api/Users/?page[limit]=25&include=books&page[books][offset]=5&page[books][limit]=5
```

Each user gets up to five books starting at the sixth. For a nested collection such as `books.reviews`, add `page[reviews][limit]=2` to limit reviews per book. Use `GET /api/Users/1/books?page[offset]=5&page[limit]=5` for independent navigation. Follow `links.next` even if `meta.total` equals the page length. See [relationship counts](Sorting-Pagination-and-Sparse-Fieldsets#interpret-counts) and [loading strategies](Performance).

## Which methods are available

- Flask checks the verb against the parent, relationship and target `http_methods`. For scalar writes use the many-to-one side, such as `Book.owner`.
- FastAPI requires GET on both models for reads. Writes require PATCH on the parent, the requested verb on the target and a writable mapping. The optional `relationship_item_mode` controls GET at `/{relationship}/{target_id}`. The default `"hidden"` registers the route without listing it in OpenAPI. `"enabled"` lists it and `"disabled"` removes it.
- Both adapters apply [permissions](Access-Control) in addition to method checks. The [authorization registry](Authorization-Registry) restricts relationship writes involving registered models.

To hide a relationship, set `exclude_rels = ["books"]` on the model or `User.books.property.expose = False` before registration. Review foreign key visibility independently.
