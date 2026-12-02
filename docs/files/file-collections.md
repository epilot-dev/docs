---
sidebar_position: 3
description: "File Collections group and organize files within entities. They come in two types: shared (global) collections and personal (user) collections."
---

# File Collections

[[API Docs](/api/file)]
[[SDK](https://www.npmjs.com/package/@epilot/file-client)]

File Collections let you group and organize files within entities. They support drag-and-drop and come in two types: shared (global) and personal (user).

## Global Collections

Global collections are shared across the entire organization. Each global collection is associated with a specific schema (e.g., opportunity, order). Files added to a global collection are scoped to the individual entity, providing a common organizational structure across entities of the same type.

Create and manage them from the Label Builder under the **File Collections** tab, or programmatically via the [File API](#managing-global-collections-via-the-file-api).

![Global File Collections](../../static/img/file/global-file-collections.png)

### Managing global collections via the File API

The File API exposes global collections as a dedicated resource per schema, so integrations and provisioning scripts do not need to know how collections are stored.

| Operation | Endpoint | Required grant |
|-----------|----------|----------------|
| [`getGlobalFileCollections`](/api/file#tag/File-Collections/operation/getGlobalFileCollections) | `GET /v1/collections/{schemaSlug}` | Organization access |
| [`createGlobalFileCollection`](/api/file#tag/File-Collections/operation/createGlobalFileCollection) | `POST /v1/collections/{schemaSlug}` | `label_builder:create` |
| [`getGlobalFileCollection`](/api/file#tag/File-Collections/operation/getGlobalFileCollection) | `GET /v1/collections/{schemaSlug}/{collectionId}` | Organization access |
| [`updateGlobalFileCollection`](/api/file#tag/File-Collections/operation/updateGlobalFileCollection) | `PUT /v1/collections/{schemaSlug}/{collectionId}` | `label_builder:edit` |
| [`deleteGlobalFileCollection`](/api/file#tag/File-Collections/operation/deleteGlobalFileCollection) | `DELETE /v1/collections/{schemaSlug}/{collectionId}` | `label_builder:delete` |

#### Create a collection

```
POST /v1/collections/opportunity
```

```json title="Request body"
{
  "name": "Customer Documents",
  "collection_slug": "customer_documents",
  "enabled_purposes": ["9eefcb98-93cf-4c5b-a040-f1d26d57c177"]
}
```

```json title="Response (201)"
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "slug": "_system_files_collection_schema_opportunity:customer_documents",
  "name": "Customer Documents",
  "enabled_purposes": ["9eefcb98-93cf-4c5b-a040-f1d26d57c177"],
  "created_at": "2026-12-01T10:00:00.000Z",
  "updated_at": "2026-12-01T10:00:00.000Z"
}
```

- `name` is required (max. 64 characters).
- `collection_slug` is an optional stable identifier (lowercase letters, digits, `_` and `-`). When omitted, it is derived from the name (lowercased, with other characters replaced by `_`). It cannot be changed later and must not be a UUID.
- `enabled_purposes` optionally restricts the collection to entities with the given [purposes](/docs/entities/taxonomies). Unknown purpose IDs are rejected with `400`. An empty array, or omitting the field, enables the collection for all purposes.

Creation is idempotent: repeating an identical request returns the existing collection with `200`, so the call is safe to retry. Reusing a `collection_slug` with a different name or different purposes returns `409`.

#### Update a collection

`PUT` uses merge semantics: fields you omit keep their current value. Pass `enabled_purposes: []` to clear purpose restrictions. The slug and schema of a collection cannot be changed.

```
PUT /v1/collections/opportunity/3fa85f64-5717-4562-b3fc-2c963f66afa6
```

```json title="Request body"
{
  "name": "Customer Files"
}
```

#### Delete a collection

Deleting a collection never deletes files. It removes the collection and untags every file that was in it. Because this can touch many files, deletion runs asynchronously:

```
DELETE /v1/collections/opportunity/3fa85f64-5717-4562-b3fc-2c963f66afa6
```

```json title="Response (202)"
{
  "job_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7"
}
```

Track progress with the Entity API: `GET /v1/entity/taxonomies/bulk-jobs/{job_id}` reports `job_status` (`COMPLETED` when done). If the collection is already gone, or never existed, the endpoint returns `204`.

:::note
Global collections are stored as [taxonomy classifications](/docs/entities/taxonomies#file-collections), and collections created directly through the [Taxonomy API](/api/entity#tag/Taxonomy/operation/createTaxonomyClassification) keep working. Prefer the File API endpoints for new integrations: they validate purposes, guarantee the slug you asked for, and clean up file tags on delete.
:::

## User Collections

User collections are personal to the user who creates them and are not visible to other users. Create them from the Files area of any entity with the files capability, or via the [File API](#managing-user-collections-via-the-file-api).

Each user collection is associated with a specific schema, letting you build custom file views per entity type.

![User File Collections](../../static/img/file/user-file-collections.png)

### Managing user collections via the File API

These endpoints always act on the collections of the calling user and need no additional grants.

| Operation | Endpoint |
|-----------|----------|
| [`getUserSchemaFileCollections`](/api/file#tag/File-Collections/operation/getUserSchemaFileCollections) | `GET /v1/{slug}/collections` |
| [`createUserSchemaFileCollection`](/api/file#tag/File-Collections/operation/createUserSchemaFileCollection) | `POST /v1/{slug}/collections` |
| [`updateUserSchemaFileCollection`](/api/file#tag/File-Collections/operation/updateUserSchemaFileCollection) | `PUT /v1/{slug}/collections/{collectionSlug}` |
| [`deleteUserSchemaFileCollection`](/api/file#tag/File-Collections/operation/deleteUserSchemaFileCollection) | `DELETE /v1/{slug}/collections/{collectionSlug}` |
| [`getFilesInCollection`](/api/file#tag/File-Collections/operation/getFilesInCollection) | `GET /v1/entity/{id}/collections/{collectionSlug}/files` |

`{slug}` is the schema slug (e.g. `opportunity`). `{collectionSlug}` is the short collection slug: the part after the `:` in the `slug` returned on creation, for example `contracts`. It is derived from the name (lowercased, with spaces replaced by `_`), and gets a random suffix when the user already has a collection with that slug, so always read it from the response.

```
POST /v1/opportunity/collections
```

```json title="Request body"
{
  "name": "Contracts",
  "starred": false
}
```

```json title="Response (200)"
{
  "id": "ef7d985c-2385-44f4-9c71-ae06a52264f8",
  "slug": "_system_files_collection_opportunity_10234:contracts",
  "name": "Contracts",
  "starred": false,
  "created_at": "2026-12-01T10:00:00.000Z",
  "updated_at": "2026-12-01T10:00:00.000Z"
}
```

Deleting a user collection does not delete the files in it.

`getFilesInCollection` returns the files of one entity that are in one of the calling user's collections. It requires view permission on the entity and does not cover global collections.
