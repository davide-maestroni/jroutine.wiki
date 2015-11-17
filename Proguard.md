The Proguard rules to be added to the dependant project may vary depending on which module (or even feature) is employed.

In case reflection is used to instantiate invocation objects (typically through the use of a [Invocations.factoryOf()][javadoc invocations] method), a specific rule need to be added so to keep the class and its constructor:

```
-keep class * extends com.github.dm.jrt.invocation.Invocation {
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
    @com.github.dm.jrt.annotation.* *;
}
```

Besides, be aware that, if the proxied class is accessed only through reflection, specific Proguard rules will need to be added to ensure the implementation is not stripped during the shrinking phase.

All the above rules apply to the core library module, but similar considerations can be made also for the other platforms.
For example, the rule to keep the Android specific annotation will just employ a different package:

```
-keepattributes RuntimeVisibleAnnotations
-keepclassmembers class ** {
    @com.github.dm.jrt.android.annotation.* *;
}
```

#####Code generation

When employing the code generating proxy modules, the constructor of generated classes might need to be kept by adding the following rule:

```
-keep public class * extends my.mirror.Interface {
     public <init>(...);
}
```

That is true when the proxy classes are instantiated trough the [JRoutineProxy][javadoc jroutineproxy] utility class. Note, however, that, if the generated builders are directly imported in the calling code, no specific rule is required.

#####Warnings

It might happen that Proguard starts warning about missing classes under the _javax_ package. It is actually safe to ignore such warnings with the following rules, since such dependencies are only part of the annotation processor classes which are never needed at run time:

```
-dontwarn javax.**
-dontwarn com.github.dm.jrt.processor.**
```

#####Logging code

A more advanced use of Proguard allows to strip away logging code. In fact, setting an higher log level does not completely avoid the execution of pieces of code related to log messages. By a proper use of Proguard rules it is possible to generate byte code in which specific logging methods are not present at all. For example, it is possible to strip away debug level messages from the compiled artifact by adding the following rule:

```
-assumenosideeffects class com.github.dm.jrt.log.Logger {
    public void dbg(...);
}
```

Be however aware that, since the code will be not present in the released version, dynamically setting the debug log level at run time will have no effect.

[javadoc invocations]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/github/dm/jrt/invocation/Invocations.html
[javadoc classtoken]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/github/dm/jrt/util/ClassToken.html
[javadoc objectroutinebuilder]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/github/dm/jrt/builder/ObjectRoutineBuilder.html
[javadoc jroutineproxy]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/github/dm/jrt/proxy/core/JRoutineProxy.html