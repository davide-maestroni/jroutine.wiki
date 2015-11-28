####5.9.0

* Fixed DelegatingInvocation implementation
* Added eventuallyAbort(Throwable) method to OutputChannel interface
* Channels utility class re-factory and clean-up
* Fixed cyclic dependencies

####5.8.0

* Added dynamic selection of output channel in Channels utility class
* Documentation review

####5.7.0

* Renamed compatibility Android classes to avoid clashing
* Added ByteChannel streams readAll() and writeAll() functionalities
* Re-factory of Channels utility class
* Documentation review

####5.6.0

* Added LogLevel annotation
* Removed dependencies on ClassToken from service routine builder classes

####5.5.0

* Replaced nullity annotations with IntelliJ IDEA ones, which are not retained at runtime
* Loader routine builders now accept only function context invocation factories
* Re-factory of share annotation: now it supports a list of strings identifying the shared fields
* Moved invocation mode selection to a dedicate annotation (Invoke)
* Added annotations enabling the specialized configuration of a routine wrapping a method

####5.4.0

* Added generics to invocation target classes

####5.3.0

* Added isEmpty() method to Channel interface
* Some classes and methods have been renamed

####5.2.0

* Implemented deadlock detection when streaming inputs to loader routines
* Routine builder creation is now fluent
* Fixed documentation

####5.1.0

* Renamed base package to _com.github.dm_
* Introduced routine builder targets
* Removed synchronous runner configuration
* Added ParcelableByteChannel implementation
* Added ConfigurableChannelBuilder interface
* Added support for proxy method returning the wrapping routine
* Invocation factories are now abstract classes
* Now channels returned by the Channels utility classes honored the input/output channel configuration
* Fixed equals and hashCode implementations
* Fixed recycling of invocation instances
* Fixed caching of Android proxy class instances
* Fixed streaming of inputs in service routines

####4.4.0

* Added support for result stale time in loader routines
* Classes and packages re-factory

####4.3.0

* Updated dependency version

####4.2.0

* Fixed manifest to avoid clashing of attributes
* TransportChannel directly implements both input and output channels
* OutputChannel now implements an iterator
* Only routine exceptions are passed through channels and invocations
* Separated deadlock and timeout exception

####4.1.0

* Introduced ServiceContext for routine builders

####4.0.0

* Improved channels handling like chaining, merging, joining, etc.
* Automatic deadlock detection
* Added support for @Inputs and @Priority annotations
* Better invocation lifecycle
* Increased flexibility of context-based routine creation
* Fixed LooperRunner implementation
* Bug fixing

####3.1.0

* Added support for loader result looper configuration
* Class renaming

####3.0.0

* Routine builder configuration re-factory
* Class renaming

####2.2.0

* Added support for asynchronous calling of object methods
* Added Android specific annotations
* Package structure re-factory
* Class renaming

####2.1.0

* Sync runner instance is now set as parameter

####2.0.0

* Updated dependency version

####1.3.3

* Implemented AndroidInvocation decorator in order to provide the support for base invocations in Android specific builders
* Updated dependency version

####1.3.2

* Full compliance to Java 5 compiler
* Updated dependency version

####1.3.1

* Updated dependency version

####1.3.0

* All the builders are now exposed as interfaces
* Added specialized flavors of *purge* method so to support clean up of single invocations

####1.2.1

* Updated dependency version

####1.2.0

* Updated dependency version

####1.1.0

* Initial release