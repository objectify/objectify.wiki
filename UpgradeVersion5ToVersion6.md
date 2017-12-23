# Upgrading Objectify v5 to v6

**This document will probably change significantly through the v6 alpha releases**. Consider it a work-in-progress.

Objectify v6 attempts to preserve as much of the public API surface of v5 as possible, but uses a whole new Google-provided SDK to access the datastore. In cases where Objectify's API exposes SDK classes, or the new SDK has differing behavior, changes in your application may be required. These are catalogued below.

 * The default `ObjectifyFactory` uses the default environment credentials (ie, `DatastoreOptions.getDefaultInstance().getService()`. If you need to construct a special `Datastore`, you can pass this in to the `ObjectifyFactory` constructor. Call `ObjectifyService.setFactory(new ObjectifyFactory(mydatastore))`.

 * There's no longer an automatically provisioned memcache service. Objectify's memcache integration relies on the Spymemcached library to talk to a plain old memcached server running on a port/IP address. The default ObjectifyFactory constructor disables memcache (for now); pass in an explicit `MemcachedClient` to enable caching.

 * Java serialization of Objectify's `Key<?>` and `Ref<?>` classes is not compatible between v5 and v6. If you `@Serialize` structures that contain fields of these types, you will have problems. Objectify's `Key<?>` is just a wrapper for the SDK's `Key`, and that is now a totally different class.

 * `ObjectifyFactory.allocateIdRange()` has been removed. There is no longer an explicit range-allocation function in the SDK. You can still allocate ids (and blocks of ids) using `allocateId()` and `allocateIds()`.

 * `ofy().consistency(Consistency.EVENTUAL).load()...` uses an SDK enum that no longer exists. The new code is `ofy().load().option(ReadOption.eventualConsistency())...`.

 * `ofy().deadline(blah)` has been removed. The new SDK does not offer this ability; if you want to change connection behavior, use the SDK `DatastoreOptions` to construct a special `Datastore` and pass it to the `ObjectifyFactory`.

 * NOT and IN filters are not supported by the new SDK. You will get a runtime error if you try to `ofy().load().type(Thing.class).filter("field !=", value)` or `filter("field IN" values)`.

 * The new SDK uses a new set of classes to manage query cursors, and Objectify has always exposed these directly. If you use cursors, you will have to change your code:
   * `com.google.appengine.api.datastore.Cursor` is now `com.google.cloud.datastore.Cursor`
   * `com.google.appengine.api.datastore.QueryResultIterator` is now `com.google.cloud.datastore.QueryResults`
   * `com.google.appengine.api.datastore.QueryResultIterable` is now `com.googlecode.objectify.cmd.QueryResultIterable` (an Objectify-provided interface since there is no analogue in the SDK)

 * If you use composite filters, the new SDK has a new set of `Filter` classes.

 * There is no more `Query.reverse()` method, as this is no longer supported by the underlying SDK.

 * The underlying SDK does not have a query `count()` operation. Objectify simulates this by issuing a keys-only query and counting the keys. This might perform differently from the old SDK; then again, the old SDK was probably just doing this behind the scenes (only Google knows for sure).

 * There may be some odd behavior of projection queries. eg, `ProjectionEntity.getTimestamp()` has a lot of special logic that we never see because Objectify always uses `getValue()`. TODO: make more tests around this and come up with a solution.

 * The old SDK did not save empty lists (it just ignored them). The new SDK does save empty lists. This doesn't matter a whole lot when working with POJOs but if you are using Objectify and the low-level APIs simultaneously you may notice the difference.

 * The datastore no longer throws `ConcurrentModificationException` on collision failure. That's good; it was a bad idea to repurpose an existing exception. Instead it now throws a generic `DatastoreException` with a message like "too much contention on these datastore entities". Objectify inspects the message text to determine retries -- Google, please make this a typed exception.

 * The new SDK has a quirk when saving list properties. If some values are indexed and others aren't, the indexed ones get reordered to the front of the list. To work around this behavior, whenever Objectify detects a heterogenously-indexed list, it forces everything in the list to be indexed.

 * Nearly every internal API in Objectify has changed in some way, including the `Translator` APIs. If it isn't obvious what you need to do, ask on the Objectify google group.