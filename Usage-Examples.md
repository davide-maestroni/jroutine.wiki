###Overview
 
The module overview pages ([jroutine-lib][overview], [jroutine-retrofit][overview retrofit], [jroutine-android][overview android] and [jroutine-android-retrofit][overview android retrofit]) already contain good examples on how to use the library classes in order to achieve asynchronous processing. 

Moreover, the project contains two additional [sample][sample] and [Android sample][android sample] modules.

####1. Invocations

The simplest way to build a routine is by implementing an invocation performing the needed processing.
Let's say, for example, that we want to compute the square root of a number. The invocation implementation will look like this:

```java
private static class Sqrt implements Invocation<Double, Double> {

    public void onAbort(@Nullable final RoutineException reason) {

    }

    public void onComplete(@NotNull final ResultChannel<Double> result) {

    }

    public void onInput(final Double aDouble, @NotNull final ResultChannel<Double> result) {
        result.pass(Math.sqrt(aDouble));
    }

    public void onRecycle(final boolean isReused) {

    }

    public void onRestart() {

    }
}
```

Note that most of the methods have an empty implementation since, in such a simple case, we don't need to retain a state during the invocation lifecycle. So, the code can be greatly simplified by extending a template class instead:

```java
private static class Sqrt extends TemplateInvocation<Double, Double> {

    public void onInput(final Double aDouble, @NotNull final ResultChannel<Double> result) {
        result.pass(Math.sqrt(aDouble));
    }
}
```

A template implementation is available in the library for most of the declared interfaces.

Now we are ready to build and call a routine:

```java
final Routine<Double, Double> routine = JRoutine.with(InvocationFactory.factoryOf(Sqrt.class)).buildRoutine();
routine.call(81d);
```

Note that the very same routine instance can be called several times with different inputs, thus avoiding the need to recreate it.

The built routine is based on a factory employing reflection to instantiate the invocation objects, though, it is possible to avoid reflection at all by explicitly implementing an invocation factory:

```java
public static class SqrtFactory extends InvocationFactory<Double, Double> {

    @NotNull
    public Invocation<Double, Double> newInvocation() {
        return new Sqrt();
    }
}
```

Then, the routine can be built like this:

```java
final Routine<Double, Double> routine = JRoutine.with(new SqrtFactory()).buildRoutine();
routine.call(81d);
```

The implemented factory will provide a new invocation instance each time it is required. Though, in our case, since the invocation does not retain any internal state and just transforms each input in an output, it would not really be necessary to employ different instances. In case your specific invocation implementation is stateless and produce 0 or more results for each input, consider extending a mapping invocation class:

```java
private static class Sqrt extends MappingInvocation<Double, Double> {

    public void onInput(final Double aDouble, @NotNull final ResultChannel<Double> result) {
        result.pass(Math.sqrt(aDouble));
    }
}
```

A mapping invocation is also a factory, so the routine can be built like this:

```java
final Routine<Double, Double> routine = JRoutine.with(new Sqrt()).buildRoutine();
routine.call(81d);
```

That is the most efficient way to build our routine, since no reflection is involved and just one instance of the square root invocation will be employed.

Have a look at the [invocation package][invocation package] for a complete list of the provided implementations.

####2. Invocation modes

There are two possible ways of invoking a routine, namely asynchronous and parallel.

The asynchronous mode is the common way to invoke a routine. The processing will happen in dedicated threads, based on the specific [Runner][runner] implementation (more on that below). All the inputs coming from the same input channel will be passed to the same invocation instance.

The parallel mode provides an easy but powerful way to leverage multi-core machines. Each input is passed, in parallel, to a different invocation instance, and the results are then collected. The processing order is not guaranteed (unless specifically supported by the routine configuration), since each operation might happen in a different thread. The number of concurrent threads employed will depend on the specific runner and routine configuration.

For example, if we want to sum the square root of a sequence of number, we first define a sum invocation:

```java
private static class Sum extends TemplateInvocation<Double, Double> {

    private double mSum;

    public void onComplete(@NotNull final ResultChannel<Double> result) {
        result.pass(mSum);
    }

    public void onInput(final Double aDouble, @NotNull final ResultChannel<Double> result) {
        mSum += aDouble;
    }

    public void onRestart() {
        mSum = 0;
    }
}
```

In such case the final result does not depend on the processing order, so we create and call the routines like this:

```java
final Routine<Double, Double> sqrt = JRoutine.with(new Sqrt()).buildRoutine();
final Routine<Double, Double> sum = JRoutine.with(InvocationFactory.factoryOf(Sum.class))
                                            .applyInvocationConfiguration()
                                            .withRunner(Runners.syncRunner())
                                            .configured()
                                            .buildRoutine();
sum.call(sqrt.callParallel(doubles));
```

Or, in an equivalent way:

```java
final Routine<Double, Double> sqrt = JRoutine.with(new Sqrt()).buildRoutine();
final Routine<Double, Double> sum = JRoutine.with(InvocationFactory.factoryOf(Sum.class))
                                            .applyInvocationConfiguration()
                                            .withRunner(Runners.syncRunner())
                                            .configured()
                                            .buildRoutine();
sqrt.callParallel(doubles).bind(sum.call());
```

Note that the sum routine is invoked employing a synchronous runner, that is, the processing happens in the calling thread which, in our case, is one of those employed by the parallel invocations. That means that, for each input, the root square is computed and then added to the total sum in the same thread.

####3. Channels

In order to leverage the flexibility of the JRoutine library, it is important to fully understand the channel class. A channel is essentially a queue of data used to communicate with the routine invocation. Invoking a routine creates a channel through which it is possible to pass input data to that specific invocation, and to read the outputs coming from the invocation processing.

It is possible to concatenate invocations by passing the channel of the first as an input to channel of the second one (like in the above example). Though, it is also possible to invoke a routine from within an invocation and pass the outputs to the result channel. Finally, it is possible to pass more channels to an input one. Nevertheless, a channel can always be bound to only one consumer, be it an another channel or a channel consumer.

For instance, we can print the result of the previous example like this:

```java
final Routine<Double, Double> sqrt = JRoutine.with(new Sqrt()).buildRoutine();
final Routine<Double, Double> sum = JRoutine.with(InvocationFactory.factoryOf(Sum.class))
                                            .applyInvocationConfiguration()
                                            .withRunner(Runners.syncRunner())
                                            .configured()
                                            .buildRoutine();
final double result = sqrt.callParallel(doubles).bind(sum.call()).close().after(seconds(1)).next();
System.out.println("SUM = " + result);
```

Where the _after()_ method tells the channel to block for at maximum the specified time while waiting for results, and _next()_ reads the first available result. Or, more efficiently, we can bind a channel consumer:

```java
final Routine<Double, Double> sqrt = JRoutine.with(new Sqrt()).buildRoutine();
final Routine<Double, Double> sum = JRoutine.with(InvocationFactory.factoryOf(Sum.class))
                                            .applyInvocationConfiguration()
                                            .withRunner(Runners.syncRunner())
                                            .configured()
                                            .buildRoutine();
sqrt.callParallel(doubles)
    .bind(sum.call())
    .close()
    .bind(new TemplateChannelConsumer<Double>() {

        @Override
        public void onOutput(final Double output) {
            System.out.println("SUM = " + output);
        }
    });
```

Note that, by employing a custom implementation of a channel consumer, we don't need to explicitly wait on the calling thread, but it will be the channel itself to notify the consumer of outcoming data.

A special channel, not linked to any invocation, can be created to handle the cases in which inputs and outputs need to be decoupled.

For instance, if the inputs come from a different thread, the previous example will become:

```java
final Routine<Double, Double> sqrt = JRoutine.with(new Sqrt()).buildRoutine();
final Routine<Double, Double> sum = JRoutine.with(InvocationFactory.factoryOf(Sum.class))
                                            .applyInvocationConfiguration()
                                            .withRunner(Runners.syncRunner())
                                            .configured()
                                            .buildRoutine();
final Channel<Double, Double> channel = JRoutine.io().buildChannel();
sqrt.callParallel(channel)
    .bind(sum.call())
    .close()
    .bind(new TemplateChannelConsumer<Double>() {

        @Override
        public void onOutput(final Double output) {
            System.out.println("SUM = " + output);
        }
    });

new Thread() {

    public void run() {

        //...
        channel.pass(aDouble);
        //...
        channel.pass(aDouble).close();
    }

}.start();
```

The [Channels][channels] and [ByteChannel][byte channel] utility classes provide several methods to enable more advanced uses of the basic channel implementations.

####4. Configuration

Every implementation of a routine builder supports one or more configurations. The base builder can be configured by calling the _apply(InvocationConfiguration)_ or _applyInvocationConfiguration()_ methods. One of the most important option is the runner instance to be used by the routine. 

The runner is the object responsible for the execution of the routine invocations in one or more background threads. By default, every routine shares the same runner.

It is possible to modify the example above so to make the processing happen in a dedicated thread pool:

```java
final Routine<Double, Double> sqrt = JRoutine.with(new Sqrt())
                                             .applyInvocationConfiguration()
                                             .withRunner(Runners.poolRunner(4))
                                             .configured()
                                             .buildRoutine();
final Routine<Double, Double> sum = JRoutine.with(InvocationFactory.factoryOf(Sum.class))
                                            .applyInvocationConfiguration()
                                            .withRunner(Runners.syncRunner())
                                            .configured()
                                            .buildRoutine();
sqrt.callParallel(doubles)
    .bind(sum.call())
    .close()
    .bind(new TemplateChannelConsumer<Double>() {

        @Override
        public void onOutput(final Double output) {
            System.out.println("SUM = " + output);
        }
    });
```

Have a look at the [builder package][builder package] for a list of configuration classes, and at the [runner package][runner package] for utility classes and runner implementations.

####5. Proxy routines

Implementing an invocation class is not the only way to achieve background processing. The library provides a few ways to invoke methods of existing objects asynchronously, by wrapping them into dedicated routines.

The simplest way is to employ reflection through the dedicated builder classes:

```java
final Object o = new Object();
final Routine<Void, String> toString = JRoutine.with(instance(o)).method("toString");
toString.close()
        .bind(new TemplateChannelConsumer<String>() {

            @Override
            public void onOutput(final String output) {
                System.out.println(output);
            }
        });
```

While, a more advanced use involves the creation of a proxy object whose methods will mirror the target object ones. In order to employ such feature, first of all the proxy interface needs to be defined:

```java
public interface ToString {

    @AsyncOutput
    @Alias("toString")
    Channel<?, String> asyncToString();
}
```

As you may notice, the interface makes use of annotations to identify the target method and to modify its original signature, so that the output will be delivered inside an output channel. The above example becomes:

```java
final Object o = new Object();
final ToString toString = JRoutine.with(instance(o)).buildProxy(ToString.class);
toString.asyncToString()
        .bind(new TemplateChannelConsumer<String>() {

            @Override
            public void onOutput(final String output) {
                System.out.println(output);
            }
        });
```

In a dual way, it is possible to asynchronously pass parameters to the proxied method, like, for instance:

```java
public interface Add<E> {

    @AsyncOutput
    Channel<?, Boolean> add(@AsyncInput(Object.class) Channel<?, E> e);
}
```

```java
final String s = "hello";
final ToString toString = JRoutine.with(instance(s)).buildProxy(ToString.class);
final ArrayList<String> l = new ArrayList<>();
final Add<String> addString = JRoutine.with(instance(l)).buildProxy(new ClassToken<Add<String>>() {});
addString.add(toString.asyncToString())
         .bind(new TemplateChannelConsumer<Boolean>() {

             @Override
             public void onOutput(final Boolean output) {
                 System.out.println(output ? "ADDED!" : "LIST FULL!");
             }
         });
```

Note the use of a [ClassToken][javadoc classtoken] to work around type erasure.

Please refer to the [annotation package][annotation package] for a list of available annotations and their specific use.

####6. Code generation

The last way to create routine objects involves code generation through annotation pre-processing.

It is sufficient to include the [jroutine-proxy][javadoc proxy] artifact as a dependency to activate automatic code generation at compile time. The generated classes will allow the proxying of an existing object, as in the previous examples, but without the need to rely on reflection.

The above example can be rewritten as:

```java
@Proxy(Object.class)
public interface ToString {

    @AsyncOutput
    @Alias("toString")
    Channel<?, String> asyncToString();
}

@Proxy(List.class)
public interface Add<E> {

    @AsyncOutput
    Channel<?, Boolean> add(@AsyncInput(Object.class) Channel<?, E> e);
}
```

```java
final String s = "hello";
final ToString toString = JRoutine.with(instance(s)).buildProxy(ToString.class);
final ArrayList<String> l = new ArrayList<>();
final Add<String> addString = JRoutine.with(instance(l)).buildProxy(new ClassToken<Add<String>>() {});
addString.add(toString.asyncToString())
         .bind(new TemplateChannelConsumer<Boolean>() {

             @Override
             public void onOutput(final Boolean output) {
                 System.out.println(output ? "ADDED!" : "LIST FULL!");
             }
         });
```

Note the use of the [Proxy][javadoc proxy annotation] annotation to indicate the target class. Note also how it is possible to generate code wrapping both classes and interfaces.

Still, in the example, the JRoutine builder employs reflection to instantiate the generated class. It is actually possible to completely avoid reflection by directly referring to the generated class objects:

```java
final String s = "hello";
final ToString toString = Proxy_ToString.with(instance(s)).buildProxy();
final ArrayList<String> l = new ArrayList<>();
final Add<String> addString = Proxy_Add.with(instance(l)).buildProxy();
addString.add(toString.asyncToString())
         .bind(new TemplateChannelConsumer<Boolean>() {

             @Override
             public void onOutput(final Boolean output) {
                 System.out.println(output ? "ADDED!" : "LIST FULL!");
             }
         });
```

Note how the builder already knows the proxy interface to generate. Note also that the generated builder class name and package may vary depending on the proxy interface declaration.

###JRoutine and Retrofit

A good example on how the JRoutine library can be easily integrated with other libraries is the use of [Retrofit][retrofit] made asynchronous via routines. The specialized [jroutine-retrofit][javadoc retrofit] module provides dedicated classes to achieve that.

[sample]:https://github.com/davide-maestroni/jroutine/tree/master/sample
[android sample]:https://github.com/davide-maestroni/jroutine/tree/master/android-sample
[overview]:http://davide-maestroni.github.io/jroutine/javadoc/6/lib/overview-summary.html#overview_description
[overview retrofit]:http://davide-maestroni.github.io/jroutine/javadoc/6/retrofit/overview-summary.html#overview_description
[overview android]:http://davide-maestroni.github.io/jroutine/javadoc/6/android/overview-summary.html#overview_description
[overview android retrofit]:http://davide-maestroni.github.io/jroutine/javadoc/6/android-retrofit/overview-summary.html#overview_description
[invocation package]:http://davide-maestroni.github.io/jroutine/javadoc/6/core/com/github/dm/jrt/core/invocation/package-summary.html
[builder package]:http://davide-maestroni.github.io/jroutine/javadoc/6/core/com/github/dm/jrt/core/builder/package-summary.html
[runner package]:http://davide-maestroni.github.io/jroutine/javadoc/6/core/com/github/dm/jrt/core/runner/package-summary.html
[runner]:http://davide-maestroni.github.io/jroutine/javadoc/6/core/com/github/dm/jrt/core/runner/Runner.html
[channels]:http://davide-maestroni.github.io/jroutine/javadoc/6/channel/com/github/dm/jrt/channel/Channels.html
[byte channel]:http://davide-maestroni.github.io/jroutine/javadoc/6/channel/com/github/dm/jrt/channel/ByteChannel.html
[annotation package]:http://davide-maestroni.github.io/jroutine/javadoc/6/object/com/github/dm/jrt/object/annotation/package-summary.html
[javadoc classtoken]:http://davide-maestroni.github.io/jroutine/javadoc/6/core/com/github/dm/jrt/core/util/ClassToken.html
[javadoc proxy annotation]:http://davide-maestroni.github.io/jroutine/javadoc/6/proxy/com/github/dm/jrt/proxy/annotation/Proxy.html
[retrofit]:https://github.com/square/retrofit
[javadoc proxy]:http://davide-maestroni.github.io/jroutine/javadoc/6/proxy
[javadoc retrofit]:http://davide-maestroni.github.io/jroutine/javadoc/6/retrofit