Here is a collection of information for BW developers

## Bindings

At present, the most supported bw2 bindings are the golang bindings. This is partly because the developers prefer using Go for designing services. You can find these [here](https://github.com/immesys/bw2bind).

- jack add your bindings here

## Services

A "service" in this context, is a process running somewhere that is providing some functionality over the BW overlay network. Things like databases, schedulers, drivers etc, are services.

Some examples can be found here: [here](https://github.com/immesys/bw2-examples)

For more details about what a service is expected to provide, and the URI schema, read the [[Services Page|Services]]

## Drivers

"Drivers" are specialized services typically for exposing web services or physical devices to the BW overlay network.

Drivers can be found at [bw2-contrib](https://github.com/immesys/bw2-contrib), and additional drivers should be added via Pull Request.

An overview of drivers, including *metadata*, *URI structure*, and *permissions* can be found [here](https://github.com/immesys/bw2-contrib/blob/master/DRIVERS.md)

## Views

A "View" is a bit like a view in the SQL context, in that it materializes a query into a set of resources that can be interacted with (both publish and subscribe). It is particularly engineered to work with services, not arbitrary URIs. For more information, read the [[Views overview|Views]].
