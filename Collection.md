# Collection

Collections in Jason provide a simple CRUD API with built-in caching and optional schema validation.

## Create


To start storing documents inside the collection you'll ne to follow the steps at Wiki Home.
After that you can store data, it'll ensure the collection file exists, if not, it then tries to create a collection file.

```typescript
await userCollection.create({
  name: "John Smith", 
  email: "john@example.com"
})
```

It creates an UUID by default as `id` key or else it user what value is on `id` key. The above example will be created automatically for example. If a schema is passed to `db.collection` options the schema is used here to validate data input. If data fails validation it throws an Error.
The document is also returned from the created method if needed. If metadata is chosen to be saved it will also ensure a `_metadata.json` document is created for the collection with basic metadata.

## Read

To read a document simply pass his id, when a document is created it also caches the document inside a internal cache, so it returns cache if document data is in cache, if not it search for the document inside the the collection, then returns it.

```typescript
const urser = await userCollection.read('id1');
```

If 'id1' it's not in the cache then it returns `null`.