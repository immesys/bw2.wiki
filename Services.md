A _service_ is a collection of _interfaces_. In the object oriented programming analogy, a service is a class. In buildings, a service may represent a device, a utility process or any grouping of a set of functionality.

An interface offers a set of _signals_ and _slots_. Slots are written to by other agents interacting with the service and signals are read by other agents interacting with the service.

The URI structure within services is as follows:

For signals (resources provided by a service/interface for consumption by other agents):
```
namespace/prefix/.../prefix/s.service_type/interface_name/i.interface_type/signal/endpoint
```

For slots (the control/actuation interface for a service):
```
namespace/prefix/.../prefix/s.service_type/interface_name/i.interface_type/slot/endpoint
```

The namespace is either an alias to a public key, or a fully qualified public key. For example these URIs are equivalent:

```
scratch.ns/gamma/s.spawnpoint/demosvc/i.spawnable/signal/log
Y3-WHr5VQJRxN8r6cCYej3bo4q-rxF_NnfF_74V-4L0=/gamma/s.spawnpoint/demosvc/i.spawnable/signal/log
```

The prefix is zero or more path elements used to differentiate the instance of the service, and possibly provide a hierarchy that makes permission allocation easier.

The service_type is a single path element that uniquely identifies the type of the service. Although not enforced by the software, the "s." prefix helps with the readability of the URI. In addition, to guarantee that the human readable name of the service is unique, it must be a registered alias. The content of the alias should be a link to developer-readable documentation. For example:

```
$ bw2 i s.spawnpoint
...
Alias 's.spawnpoint' resolves to:
hex: 68747470733a2f2f6769742e696f2f7672515547000000000000000000000000
str: https://git.io/vrQUG
...
```

Following the git.io link leads to the documentation and source code implementing the service.

After the service type, there is an interface name. This is to differentiate between multiple instances of the same interface type. In the spawnpoint example above, "demosvc" is the name of one of the spawnables currently running on the spawnpoint, but there are multiple.

The interface type, like the service type, is globally unique, guaranteed by requiring an alias to be made pointing towards documentation.

Following the interface type, there is the aforementioned signal/slot structure.

This separation of the direction of information flow is essential for having a generic permission structure: users of a service need to granted *C* on 'signal/+' and granted "P" on 'slot/+' irrespective of what the interface actually is.

## Expected behavior

In addition to the having the correct structure. A service MUST provide a "lastalive" metadata key on the service and each implemented interface, in the "hb" schema. For example, the service "s.foo" implementing "i.bar" and "i.baz" should have a lastalive message persisted to the following URIs:

namespace/prefix/s.foo/!hb/lastalive
namespace/prefix/s.foo/_/i.bar/!hb/lastalive
namespace/prefix/s.foo/_/i.baz/!hb/lastalive

There reason for this choice of URI is that it does not overlap with standard signal/slot structure so granting DOTs on signal/slot endpoints will not accidentally let a consumer overwrite the hb tags. At present the bindings have persisted these messages in the "meta" schema (!meta/) but this will be changed shortly as a heartbeat is semantically different from a metadata tag, and updating a heartbeat should not be considered as changing metadata. The reason these exist at all is because BOSSWAVE URIs are lightweight (unlike, e.g. Kafka), and so there is no way to know that a URI exists unless there is a persisted message there. By persisting these tags, it becomes possible to answer questions such as "what services exist?" "which interfaces does this service provide?" and "is this service still alive?".

At present the guideline for updating the heartbeat is once a minute, but this is up to the service's discretion. Clients MUST treat a heartbeat older than 24 hours as "dead" and MAY treat a heartbeat older than 30 seconds as "potentially faulted".

