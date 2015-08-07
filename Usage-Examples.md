The module overview pages ([JRoutine][overview], [JRoutine-Proxy][overview proxy] and [JRoutine-Android][overview android]) already contain good examples on how to use the library classes in order to achieve asynchronous processing. 

Moreover, the project contains an additional [sample][sample] module showing how it is possible to implement a file downloader by just implementing 4 classes.

#####1. Invocations

The simplest way to build a routine is by implementing an invocation performing the needed processing.
Let's say, for example, that we want to compute the square root of a number. The invocation implementation will look like this:

```java
private static class Sqrt implements Invocation<Double, Double> {

    public void onAbort(@Nullable final RoutineException reason) {

    }

    public void onDestroy() {

    }

    public void onInitialize() {

    }

    public void onInput(final Double aDouble, @Nonnull final ResultChannel<Double> result) {

        result.pass(Math.sqrt(aDouble));
    }

    public void onResult(@Nonnull final ResultChannel<Double> result) {

    }

    public void onTerminate() {

    }
}
```

Note that most of the methods have an empty implementation since, in such a simple case, we don't need to retain a state during the invocation lifecycle. So, the code can be greatly simplified by extending a template instance instead of explicitly implementing the interface:

```java
private static class Sqrt extends TemplateInvocation<Double, Double> {

    public void onInput(final Double aDouble, @Nonnull final ResultChannel<Double> result) {

        result.pass(Math.sqrt(aDouble));
    }
}
```

A template implementation is available in the library for most of the declared interfaces.

Now we are ready to build an call a routine:

```java
final Routine<Double, Double> routine = JRoutine.on(Invocations.factoryOf(Sqrt.class)).buildRoutine();
routine.asyncCall(81d);
```

Note that the very same routine instance can be called several times with different inputs, thus avoiding the need to recreate it.

The built routine is based on a factory employing reflection to instantiate the invocation objects, though, it is possible to avoid reflection by explicitly implementing an invocation factory:

```java
public static class SqrtFactory implements InvocationFactory<Double, Double> {

    @Nonnull
    public Invocation<Double, Double> newInvocation() {

        return new Sqrt();
    }
}
```

Then the routine can be built like this:

```java
final Routine<Double, Double> routine = JRoutine.on(new SqrtFactory()).buildRoutine();
routine.asyncCall(81d);
```

The implemented factory will provide a new invocation instance each time it is required. Though, in our case, since the invocation does not retain any internal state and just transform each input in an output, it would not really be necessary to have different instances. In case your specific invocation implementation is stateless and produce 0 or more results for each output, consider extending a filter invocation class:

```java
private static class Sqrt extends FilterInvocation<Double, Double> {

    public void onInput(final Double aDouble, @Nonnull final ResultChannel<Double> result) {

        result.pass(Math.sqrt(aDouble));
    }
}
```

A filter invocation is also a factory, so the routine can be built like this:

```java
final Routine<Double, Double> routine = JRoutine.on(new Sqrt()).buildRoutine();
routine.asyncCall(81d);
```

That is the most efficient way to build our routine, since no reflection is involved and just one instance of the square root invocation will be employed.

Have a look at the [invocation package][invocation package] for a complete list of the provided implementations.

#####2. Invocation modes

There are three possible ways of invoking a routine, namely: asynchronous, synchronous and parallel.

[sample]:https://github.com/davide-maestroni/jroutine/tree/master/sample
[overview]:http://davide-maestroni.github.io/jroutine/javadoc/library/overview-summary.html#overview_description
[overview proxy]:http://davide-maestroni.github.io/jroutine/javadoc/proxy/overview-summary.html#overview_description
[overview android]:http://davide-maestroni.github.io/jroutine/javadoc/android/overview-summary.html#overview_description
[invocation package]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/gh/bmd/jrt/invocation/package-summary.html