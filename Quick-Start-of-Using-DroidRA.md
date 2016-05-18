To launch DroidRA is easy, it 

# Setup

As the first step, you need to prepare the execution environment, which is simply easy, just create a directory called workspace, which will be used to store intermediate results.

```
mkdir workspace
```

# Launch DroidRA

DroidRA takes two parameters as input: 1) the path of a given Android app; and 2) an Android framework sdk.


```
java -Xmx8g -jar DroidRA.jar $APP_PATH res/framework-android-17.jar
```

# Case Study

Now we show a case study of using DroidRA to tame reflection for other static analysis approaches.
The app we present in this case study is called [Reflection3.apk](https://github.com/secure-software-engineering/DroidBench/tree/master/eclipse-project/InterComponentCommunication/ActivityCommunication3), which is an app existing in the [DroidBench](https://github.com/secure-software-engineering/DroidBench) repository.

```
mkdir workspace

//we download Reflection3.apk to the user space
java -Xmx8g -jar DroidRA.jar ~/Reflection3.apk res/framework-android-17.jar 
```

After the execution, in the execution directory, you will see the reflection result file called droidra_Reflection3.apk_de.ecspride_v1.txt, where the file name is composed as droidra_FILENAME_PACKAGENAME_VERSION.txt.
The context of this file is as follows:
```
de.ecspride.MainActivity/void onCreate(android.os.Bundle) : $r6 = virtualinvoke r0.<java.lang.Class: java.lang.reflect.Method getMethod(java.lang.String,java.lang.Class[])>("getImei", $r5)
    0 : [getImei]

de.ecspride.MainActivity/void onCreate(android.os.Bundle) : $r8 = virtualinvoke $r6.<java.lang.reflect.Method: java.lang.Object invoke(java.lang.Object,java.lang.Object[])>(r19, $r7)
    -1 : Value: 1 path values
  declaringClass_method=de.ecspride.ReflectiveClass, name_method=getImei, 


de.ecspride.MainActivity/void onCreate(android.os.Bundle) : r0 = staticinvoke <java.lang.Class: java.lang.Class forName(java.lang.String)>("de.ecspride.ReflectiveClass")
    0 : [de.ecspride.ReflectiveClass]

de.ecspride.MainActivity/void onCreate(android.os.Bundle) : r19 = virtualinvoke r0.<java.lang.Class: java.lang.Object newInstance()>()
    -1 : Value: 1 path values
  name_class=de.ecspride.ReflectiveClass, 


de.ecspride.MainActivity/void onCreate(android.os.Bundle) : r21 = virtualinvoke r0.<java.lang.Class: java.lang.reflect.Method getMethod(java.lang.String,java.lang.Class[])>("setImei", r20)
    0 : [setImei]

de.ecspride.MainActivity/void onCreate(android.os.Bundle) : virtualinvoke r21.<java.lang.reflect.Method: java.lang.Object invoke(java.lang.Object,java.lang.Object[])>(r19, r1)
    -1 : Value: 1 path values
  declaringClass_method=de.ecspride.ReflectiveClass, name_method=setImei, 
```

Except the aforementioned file, there are two more files generated, one is called "refl.json", which is simply a representation of the above file with structured presentations.