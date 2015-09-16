####5.4.0

* Added generics to invocation target classes

####5.3.0

* Added isEmpty() method to Channel interface
* Some classes and methods have been renamed

####5.2.0

* Added hasPendingInputs() method to InputChannel interface

####5.1.0

* Renamed base package to _com.github.dm_
* Removed synchronous runner configuration
* Fixed equals and hashCode implementations

####5.0.0

* Introduced routine builder targets
* Added ByteChannel implementation
* Added ConfigurableChannelBuilder interface
* Added support for proxy method returning the wrapping routine
* Invocation factories are now abstract classes
* Now channels returned by the Channels utility classes honored the input/output channel configuration
* Improved deadlock detection
* Fixed recycling of invocation instances

####4.2.2

* Code clean-up

####4.2.1

* Fixed documentation

####4.2.0

* Fixed deadlock detection when waiting for available invocation instances
* Added throttling runner implementation

####4.1.0

* TransportChannel directly implements both input and output channels
* OutputChannel now implements an iterator
* Only routine exceptions are passed through channels and invocations
* Separated deadlock and timeout exception

####4.0.2

* Fixed Java generic issues

####4.0.1

* Fixed Java 5 compatibility

####4.0.0

* Improved channels handling like chaining, merging, joining, etc.
* Added specific configuration for transport channel builders
* Automatic deadlock detection
* Added support for @Inputs and @Priority annotations
* Made easier to implement custom routine builders
* Better invocation lifecycle
* Dynamic sorting of channel inputs
* Bug fixing

####3.1.0

* Class renaming

####3.0.0

* Routine builder configuration re-factory
* Added support for priority based runner
* Class renaming

####2.2.0

* Package structure re-factory
* Class renaming

####2.1.0

* Sync runner instance is now set as parameter

####2.0.0

* Moved wrapper classes to Processor module
* Fixed handling of proxied methods

####1.3.1

* Fixed possible race condition while calling output consumers
* PassingInvocation is now a singleton

####1.3.0

* Full compliance to Java 5 compiler
* Added support for lambda-like invocations
* Added the possibility to start an invocation directly from a routine builder
* Implemented Channels utility class to provide a way to selectively merge outputs from different channels

####1.2.2

* Better handling of output consumer synchronization

####1.2.1

* Fixed dependencies

####1.2.0

* All the builders are now exposed as interfaces

####1.1.0

* Introduced *ConfigurableBuilder* interface

####1.0.0

* Initial release