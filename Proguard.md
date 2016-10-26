The Proguard rules to be added to the project may vary depending on which artifact (or even feature) is included.

In case reflection is used to instantiate invocation objects (typically through the use of a [InvocationFactory.factoryOf()][javadoc invocations] method), a specific rule need to be added so to keep the class and its constructor:

```
-keep class * extends com.github.dm.jrt.core.invocation.Invocation {
    <init>(...);
}
```

If [ClassToken][javadoc classtoken] objects are employed to work around type erasure, Proguard needs to be instructed so to keep the relevant generics:

```
-keepattributes Signature
```

Also, in case annotations are needed at run-time (for instance, when an object is proxied via reflection through an [ObjectRoutineBuilder][javadoc objectroutinebuilder]), be sure to add the following rules:

```
-keepattributes RuntimeVisibleAnnotations
-keepclassmembers class ** {
    @com.github.dm.jrt.object.annotation.* *;
}
```

Be aware that, if the proxied class is accessed only through reflection, specific Proguard rules will need to be added, so to ensure that the implementation is not stripped away during the shrinking phase.

All the above rules apply to the core library artifact, but similar considerations can be made also for specific platform ones.
For example, the rule to keep the Android specific annotations will just employ a different package:

```
-keepattributes RuntimeVisibleAnnotations
-keepclassmembers class ** {
    @com.github.dm.jrt.android.object.annotation.* *;
}
```

#####Code generation

When including code generating proxy artifacts, the constructor of the generated classes might need to be kept by adding the following rule:

```
-keep public class * extends my.mirror.Interface {
     public <init>(...);
}
```

That is true when the proxy classes are instantiated trough the [JRoutineProxy][javadoc jroutineproxy] builder class. Note, however, that, if the generated builders are directly imported in the calling code, no additional Proguard rule is required.

#####Warnings

It might happen to get Proguard warnings about missing classes under the _javax_ package. It is actually safe to ignore them by adding the following rules, since the specific dependencies are only part of the annotation processor classes, which are never needed at run time:

```
-dontwarn javax.**
-dontwarn com.github.dm.jrt.processor.**
```

#####Logging code

A more advanced use of Proguard allows to strip away logging code. In fact, setting an higher log level does not completely avoid the execution of pieces of code related to log messages. By a proper use of Proguard rules it is possible to generate byte code in which specific logging methods are not present at all. For example, it is possible to strip away debug level messages from the compiled output by adding the following rule:

```
-assumenosideeffects class com.github.dm.jrt.core.log.Logger {
    public void dbg(...);
}
```

Be however aware that, since the code will be not present in the output jar, dynamically setting the debug log level at run time will have no effect.

[javadoc invocations]:http://davide-maestroni.github.io/jroutine/javadoc/6/core/com/github/dm/jrt/core/invocation/InvocationFactory.html
[javadoc classtoken]:http://davide-maestroni.github.io/jroutine/javadoc/6/core/com/github/dm/jrt/core/util/ClassToken.html
[javadoc objectroutinebuilder]:http://davide-maestroni.github.io/jroutine/javadoc/6/object/com/github/dm/jrt/object/builder/ObjectRoutineBuilder.html
[javadoc jroutineproxy]:http://davide-maestroni.github.io/jroutine/javadoc/6/proxy/com/github/dm/jrt/proxy/JRoutineProxy.html