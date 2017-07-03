# Design Of Objectify 6

Objectify is coming up on eight years old, with v5 released over four years ago. In all this time, the underlying Google-provided API to the datastore hasn't changed much. This stability has been great for App Engine users, but the API is based on a proprietary binary protocol that reflects an era when App Engine was Google's _entire_ cloud offering. GAE may be the gem at the center, but Google's Cloud Platform is now something much, MUCH bigger than just the handful of services historically provided within App Engine.

As part of creating a broader ecosystem, Google has been breaking out pieces of App Engine into standalone services with standards-based APIs that can be accessed from anywhere on the internet. It's pretty clear that these new APIs are the future, even for App Engine users. Objectify needs to be rebuilt on top of the new Cloud Datastore SDK.

## Goals
 * Objectify 6 will be usable from everywhere the new Cloud Datastore SDK is supported. It will not reference the old GAE SDK.
 * Objectify 6 should preserve the public API as much as possible. Upgrading v5 -> v6 should not require changes to the load/save client code (although it may produce deprecation warnings).
 * Objectify 6 should offer an improved API, incorporating lessons learned from the last several years.
 * Objectify 6 should radically simplify the codebase. Objectify has gotten too complex for a single engineer to casually maintain part-time, largely due to features that are not even supported by the new SDK.
 * Objectify 6 will allow for easy memcache integration in the future when an API becomes available.

## Nongoals
 * Objectify 6 will not be an exact drop-in replacement. Different client code will be needed to configure the datastore connection; you may have to change one or two parts of your code, but not "all of your code".
 * Objectify 6 can not coexist in the same codebase with any previous version of Objectify. To preserve API compatibility, the java package names must remain the same. Maven artifact group/name will not change.
 * Objectify 6 will not perform _exactly_ the same as prior versions. There are some features (async, memcache) that simply do not exist in the new SDK. Hyper-optimized Objectify clients will not necessarily perform as they have in the past.

## Changes
A not-necessarily-exhaustive list of the specific changes that need to be implemented, and the challenges they present:

### New Test Harness
The old GAE SDK provides a "local unit test framework" that simulates the datastore in-memory and can be reset with a function call. Objectify's test harness relies on this framework. The new Cloud Datastore SDK provides a separate process that can be run locally to simulate the datastore. Objectify's test harness will need to be adapted to start/stop this process and reset the content between tests.

A number of Objectify's tests directly interact with Low-Level API objects; these tests will need to be updated.

Tests for behavior that are not supported by the new SDK (eg memcache, async) will need to be removed/archived.

While doing this work, might as well convert to Junit5/AssertJ.

### Bye Bye Async
Objectify's codebase is heavily based on asynchronous Futures. The performance optimizations afforded by this come at a cost - enormous complexity. This complexity discourages outside contributions and slows the pace of development, especially with a part-time maintainer who has to swap all that context back in every few months.

The new SDK doesn't support asynchrony anyways.

Instead of trying to maintain a complex architecture that produces hideous stack traces to support something that only hypothetically might get added to the underlying SDK in the far future, rip it all out. Objectify's code will shrink by a third and users won't dread stepping in with a debugger.

Instead, Objectify can support "optimal batching". By deferring all operations to the end of a unit-of-work, Objectify can batch them into a minimal number of remote calls.

### Always Deferred
After many years using Objectify, I've come to the conclusion that saves and deletes should always be `defer()`ed. That is, these two calls should be equivalent:

```java
ofy().save(thing);
ofy().defer().save(thing);
```

In the unusual case that someone needs a write to occur immediately, they can call `ofy().save(thing).now()` or subsequently call `ofy().flush()`. But in almost all business processing it's best to group writes into a single batch call at the end of a transaction/unit-of-work. 

### Minor API Simplification
Existing:
```java
ofy().save().entity(thing);
ofy().delete().entity(thing);
```
Better:
```java
ofy().save(thing);
ofy().delete(thing);
```
Of course, preserve and deprecate the old versions. 

### Memcache
This is just a placeholder - there's not really anything to do here yet. Objectify's memcache integration is already a separate layer; this will be removed/disabled. It can be restored when Google publishes a memcache service.

### Documentation
The docs are gonna have to change. Yup.