##Version 6 and up

Since version 6 the project structure has undergone a major re-factory so to have a finer granularity in the module subdivision.

###JRoutine

####6.0.0

* Increased module granularity
* Channel is now a unified interface used for both inputs and outputs
* Routines only support asynchronous and parallel invocation modes
* Implementation of stream-like routine builders
* Added operator module providing numbers and collections processing
* Added support for simple routines implementation as object methods
* Retrofit integration
* Improved overall perfomances
* Bug fixes

##Previous versions

###JRoutine

####5.9.0

* Fixed DelegatingInvocation implementation
* Added eventuallyAbort(Throwable) method to OutputChannel interface
* Functions utility class re-factory and clean-up
* Channels utility class re-factory and clean-up
* Fixed cyclic dependencies

####5.8.0

* Added dynamic selection of output channel in Channels utility class
* Documentation review

####5.7.0

* Added ByteChannel streams readAll() and writeAll() functionalities
* Re-factory of Channels utility class
* Documentation review
* Fixed ByteChannel issue

####5.6.0

* Added LogLevel annotation
* Fixed ClassToken implementation

####5.5.1

* Fixed documentation

####5.5.0

* Replaced nullity annotations with IntelliJ IDEA ones, which are not retained at runtime
* Implemented support for functional builder of routines
* Now a parallel invocation with no inputs is called at least once on result
* Added next(int) and skip(int) methods to OutputChannel interface
* TransportChannel interface is now an IOChannel with inputs and outputs of the same type
* Moved support for streaming channel to Channels utility class
* Re-factory of share annotation: now it supports a list of strings identifying the shared fields
* Moved invocation mode selection to a dedicate annotation (Invoke)
* Added annotations enabling the specialized configuration of a routine wrapping a method
* Added addition, subtraction, since and until methods to time utility classes
* Fixed documentation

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

### JRoutine Proxy

####5.9.0

* Updated dependency

####5.8.0

* Updated dependency

####5.7.0

* Documentation review

####5.6.0

* Added LogLevel annotation

####5.5.0

* Fixed discovery of target method
* Fixed Alias annotation validatio
* Re-factory of share annotation: now it supports a list of strings identifying the shared fields
* Moved invocation mode selection to a dedicate annotation (Invoke)
* Added annotations enabling the specialized configuration of a routine wrapping a method

####5.4.0

* Added generics to invocation target classes

####5.3.0

* Added isEmpty() method to Channel interface
* Some classes and methods have been renamed

####5.2.0

* Updated dependency version

####5.1.0

* Renamed base package to _com.github.dm_
* Introduced routine builder targets
* Added support for proxy method returning the wrapping routine
* Fixed recycling of invocation instances

####4.2.0

* Updated dependency version

####4.1.0

* TransportChannel directly implements both input and output channels
* OutputChannel now implements an iterator
* Only routine exceptions are passed through channels and invocations
* Separated deadlock and timeout exception

####4.0.1

* Fixed documentation

####4.0.0

* Added support for @Inputs and @Priority annotations
* Dynamic sorting of channel inputs
* Bug fixing

####3.1.0

* Moved annotations to Proxy module
* Added support for generated class name and package customization

####3.0.0

* Initial release

### JRoutine Processor

####5.9.0

* Updated dependency

####5.8.0

* Updated dependency

####5.7.0

* Documentation review

####5.6.0

* Added LogLevel annotation

####5.5.0

* Fixed discovery of target method
* Fixed Alias annotation validation
* Re-factory of share annotation: now it supports a list of strings identifying the shared fields
* Moved invocation mode selection to a dedicate annotation (Invoke)
* Added annotations enabling the specialized configuration of a routine wrapping a method

####5.4.0

* Added generics to invocation target classes

####5.3.1

* Fixed file templates

####5.3.0

* Added isEmpty() method to Channel interface
* Some classes and methods have been renamed

####5.2.0

* Updated dependency version

####5.1.0

* Renamed base package to _com.github.dm_
* Introduced routine builder targets
* Added support for proxy method returning the wrapping routine
* Fixed recycling of invocation instances

####4.2.0

* Updated dependency version

####4.1.0

* TransportChannel directly implements both input and output channels
* OutputChannel now implements an iterator
* Only routine exceptions are passed through channels and invocations
* Separated deadlock and timeout exception

####4.0.0

* Added support for @Inputs and @Priority annotations
* Dynamic sorting of channel inputs
* Bug fixing

####3.1.0

* Moved annotations to Proxy module
* Added support for generated class name and package customization

####3.0.0

* Moved builder classes to Proxy module

####2.2.0

* Package structure re-factory

####2.1.0

* Sync runner instance is now set as parameter

####2.0.0

* Moved wrapper classes to Processor module
* Fixed generation of wrapping methods

####1.3.1

* Updated dependency version

####1.3.0

* Updated dependency version

####1.2.2

* Updated dependency version

####1.2.1

* Updated dependency version

####1.2.0

* Updated dependency version

####1.1.0

* Updated dependency version

####1.0.0

* Initial release

### JRoutine Android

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

### JRoutine AndroidProxy

####5.9.0

* Updated dependency

####5.8.0

* Updated dependency

####5.7.0

* Renamed compatibility Android classes to avoid clashing
* Documentation review

####5.6.0

* Added LogLevel annotation
* Removed dependencies on ClassToken from service routine builder classes

####5.5.0

* Fixed discovery of target method
* Fixed Alias annotation validation
* Re-factory of share annotation: now it supports a list of strings identifying the shared fields
* Moved invocation mode selection to a dedicate annotation (Invoke)
* Added annotations enabling the specialized configuration of a routine wrapping a method

####5.4.0

* Added generics to invocation target classes

####5.3.0

* Added isEmpty() method to Channel interface
* Re-factory of generated proxy classes
* Some classes and methods have been renamed

####5.2.0

* Routine builder creation is now fluent
* Fixed documentation

####5.1.0

* Renamed base package to _com.github.dm_
* Introduced routine builder targets
* Added support for proxy method returning the wrapping routine
* Fixed recycling of invocation instances
* Fixed caching of Android proxy class instances
* Fixed streaming of inputs in service routines

####4.4.0

* Added support for result stale time in loader routines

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

* Added support for @Inputs and @Priority annotations
* Dynamic sorting of channel inputs
* Bug fixing

####3.1.0

* Implemented service routine annotation pre-processing
* Moved annotations to Proxy module
* Added support for generated class name and package customization

####3.0.0

* Initial release

### JRoutine AndroidProcessor

####5.9.0

* Updated dependency

####5.8.0

* Updated dependency

####5.7.0

* Renamed compatibility Android classes to avoid clashing
* Documentation review

####5.6.0

* Added LogLevel annotation
* Removed dependencies on ClassToken from service routine builder classes

####5.5.0

* Fixed discovery of target method
* Fixed Alias annotation validation
* Re-factory of share annotation: now it supports a list of strings identifying the shared fields
* Moved invocation mode selection to a dedicate annotation (Invoke)
* Added annotations enabling the specialized configuration of a routine wrapping a method

####5.4.0

* Added generics to invocation target classes

####5.3.1

* Fixed file templates

####5.3.0

* Added isEmpty() method to Channel interface
* Some classes and methods have been renamed

####5.2.0

* Routine builder creation is now fluent
* Fixed documentation

####5.1.0

* Renamed base package to _com.github.dm_
* Introduced routine builder targets
* Added support for proxy method returning the wrapping routine
* Fixed recycling of invocation instances
* Fixed caching of Android proxy class instances
* Fixed streaming of inputs in service routines

####4.4.0

* Added support for result stale time in loader routines

####4.3.0

* Updated dependency version

####4.2.0

* TransportChannel directly implements both input and output channels
* OutputChannel now implements an iterator
* Only routine exceptions are passed through channels and invocations
* Separated deadlock and timeout exception

####4.1.0

* Introduced ServiceContext for routine builders

####4.0.0

* Added support for @Inputs and @Priority annotations
* Dynamic sorting of channel inputs
* Bug fixing

####3.1.0

* Implemented service routine annotation pre-processing
* Moved annotations to Proxy module
* Added support for generated class name and package customization

####3.0.0

* Initial release