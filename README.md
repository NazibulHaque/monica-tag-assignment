# Monica Tag System Assignment

## Overview
This project extends Monica CRM with a full tag management system including:

- Tag CRUD API
- Contact tagging (attach/detach)
- AND-based contact filtering
- Redis caching for tag list
- Feature tests for all core flows

---

## Approach

- Built a service-layer architecture (CreateTagService, UpdateTagService, etc.)
- Used Laravel Sanctum for authentication
- Implemented vault-scoped authorization using Gate
- Ensured all tag operations are scoped per vault
- Implemented AND-based filtering using `whereHas` + `having`

---

## API Endpoints

### Tags
- GET /api/tags
- POST /api/tags
- PUT /api/tags/{id}
- DELETE /api/tags/{id}

### Contacts
- GET /api/contacts?tags[]=1&tags[]=2
- POST /api/contacts/{id}/tags
- DELETE /api/contacts/{id}/tags/{tagId}

---

## Caching

- Redis cache used for tag list
- Key: tags:vault:{id}:list
- TTL: 10 minutes
- Invalidated on create/update/delete/attach/detach

---

## Assumptions

- Each user belongs to a single active vault context
- Tags are vault-scoped (not global)
- Contacts must belong to same vault as tags

---

## Trade-offs

- No API Resources used (raw JSON returned)
- No pagination added for contacts endpoint
- Vault resolved via helper instead of global middleware context

---

## Tests

- 11 feature tests covering:
  - Tag CRUD
  - Contact tagging
  - Filtering logic
  - Cache invalidation
