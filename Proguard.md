The Proguard rules to be added to the dependant project, may vary depending on which module (or even feature) is employed.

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

No rule is required by the proxy module, since the generated classes do not make use of reflection.

All the above rules apply to the core library module, but similar consideration can be made also for the other platforms.
For example, the rule to keep the Android specific annotation will just employ a different package:

```
-keepattributes RuntimeVisibleAnnotations
-keepclassmembers class ** {
    @com.github.dm.jrt.android.annotation.* *;
}
```

The only exception regards the Android Service related [builders][javadoc androidbuilders] and [invocations][javadoc androidinvocations]. In fact, the internal implementation makes use of class tokens.
So, be sure to add the needed rule, also when employing Service routines through [code generation][javadoc androidproxycore].

[javadoc invocations]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/github/dm/jrt/invocation/Invocations.html
[javadoc classtoken]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/github/dm/jrt/util/ClassToken.html
[javadoc objectroutinebuilder]:http://davide-maestroni.github.io/jroutine/javadoc/library/com/github/dm/jrt/builder/ObjectRoutineBuilder.html
[javadoc androidbuilders]:http://davide-maestroni.github.io/jroutine/javadoc/android/com/github/dm/jrt/android/builder/package-summary.html
[javadoc androidinvocations]:http://davide-maestroni.github.io/jroutine/javadoc/android/com/github/dm/jrt/android/invocation/package-summary.html
[javadoc androidproxycore]:http://davide-maestroni.github.io/jroutine/javadoc/androidproxy/com/github/dm/jrt/android/proxy/core/package-summary.html