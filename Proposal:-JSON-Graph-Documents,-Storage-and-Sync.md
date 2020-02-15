Feedback is appreciated.

Given some blob of JSON defined by a client, we want to synchronize with a corresponding record in remote (server) database. In the client, we declare a "store", having an initial shape, to represent a JSON blob. Example store:
```javascript
const store = new Store({
  name: "John Doe",
  email: "johndoe@example.com",
  roles: ["admin", "moderator"],
});
```
This is enough info for the client to do useful work, but for the server, a global ID is still needed. Once associated, we effectively have a JSON document like in MongoDB.

We could imagine that our store can be synchronized with our server by the following proposed library, `someLibrary`:
```javascript
const syncStore = someLibrary.sync("EXAMPLE_GLOBAL_ID", store);
```
Now `someLibrary` applies and relays changes with our store according to the rules of our CRDT. Any changes that get applied to our store because of external updates (the server-side database received a write from some 3rd party and pushed the changes to us) will automatically get pushed out to listeners of the store. And, any changes made by the user will get pushed to the server because `someLibrary` will listen for all changes to our store.

## Data Organization Within RDF
Within our database, I propose that we obviate tombstones by storing the shape of our document as a metadata entry for our global ID. Any property added or deleted in our document, will force an update of this shape descriptor, and allow us to track history without keeping tombstones.

## Remaining Work
We need to determine an acceptable format for SPO objects which reference other global ID's. On the frontend, we need to detect when the value (the object in our triple) is a global ID, and handle it in a way that gives the developer sufficient control over when the reference should be followed and when it should be left ignored.

This also relates to how we structure nested data. I see 2 approaches:
* Flatten all nested properties to fit SPO format
* Force all objects and arrays to be refs to standalone documents

### Approach 1: Flatten Strategy

Given any nested object structure...
```javascript
{
  a: {
    b: 1
  }
}
```
...we convert to SPO triple by flattening every property...
```
<EXAMPLE_GLOBAL_ID> <a:b> 1
```
...meaning that `a` and `b` have been concatenated with a `:` separator, to give us the predicate `a:b`.

This has the shortcoming that there's possible ambiguity between plain nested objects, and refs to linked documents.

### Approach 2: All Nested Data Are Documents

In this approach, any nested object such as...
```javascript
{
  a: {
    b: { some: "data" }
  }
}
```
...automatically generates and links a child document, like this:
```javascript
"<EXAMPLE_GLOBAL_ID>": {
  a: {
    b: "<EXAMPLE_EXTERNAL_ID>"
  }
}
"<EXAMPLE_EXTERNAL_ID>": {
  some: "data"
}
```
This approach has the benefit that we know all nested data involves a graph link that needs to be followed, so we have fewer surprises for our developer to manage.

#### Challenges
Given the document...
```javascript
{
  a: {
    b: "<EXAMPLE_EXTERNAL_ID>"
  }
}
```
...assume we then write...
```javascript
{
  a: {
    b: 1
  }
}
```
What then happens to the document at `EXAMPLE_EXTERNAL_ID`? One approach would be to wait for normal garbage collection handle it.