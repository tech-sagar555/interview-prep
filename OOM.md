# Java Memory Leaks

## Introduction
Memory leaks in Java generally fall into four major categories, with varying severity.
Memory leaks, if left unchecked, can cause unintended behaviors in your application;
from slow performance to out-of-memory kills (OOMKill) in Kubernetes. Avoiding the creation
of memory leaks in your every day coding is much easier than finding and refactoring your code
after the fact. Tools like [VisualVM](#tools) and [Eclipse Memory Analyzer](#tools) can help you visualize
your applications running memory and help identify leaks.

## Categories
### Improper or Missing hashCode() and equals() methods
If you utilize your own internal, homegrown, DTO classes and these classes do not override
the `hashCode()` and `equals()` methods OR the methods are incorrectly implemented, you run
the risk of creating memory leaks. When these classes are inserted into Collection classes
(Set, Map, etc.) that utilize the hashCode or equals methods to determine if a entry already
exists, a memory leak can occur if the methods are improperly implemented and duplicates are
not detected.

In the contrived example below the MyStuff class is used at the key in a Map.  When put() is
called the default hashCode or equals methods are used from the MyStuff (inherited Object)
class. This will not properly detect key collisions, as a result when put() is called memory
leaks will be created if duplicate items are inserted. If executed within a loop these can
grow very quickly.

```java
public class MyData {
  private String stuff;
  private String things;

  public MyData(String stuff, String things) {
    this.stuff = stuff;
    this.things = things;
  }

  public String getStuff() { return stuff; }
  public String getThings() { return things; }

  // no hashCode() or equals()
}

public class DoWork {

  public void doSomeWork(int numberOfWorkItems) {
    Map<MyData, String> work = new HashMap<>();

    for(i = 0; i < numberOfWorkItems; i++) {
      work.put(new MyData("My stuff", "My things"), "First work item");   // <<< Using MyData as the key will cause a leak!
    }

    executeWork(work);
  }
}
```

#### How do I fix this?:

Fear not!

- If you are using generated DTO classes from OpenAPI the hashCode() and equals() methods
are created for you!

- If you utilize the Lombok @Data annotation on your custom DTO class both the hashCode() and
equals() methods will be generated for you (you can further override them if you want).

- When in doubt provide the method overrides. Newer versions of IntelliJ can generate decent
boiler plate overrides for you.

### Static Memory Leaks
While these typically look and feel like a memory leak they are really a matter of intention and
implementation. These types of “perceived leaks” can be characterized by heavy use or misuse of
static variables. The example below illustrates a perceived leak in the field “rebelNames”. This
variables memory will live for the lifecycle of the application but was only used once. While the
example below is contrived, there is nothing wrong with using a static field here. However, the
memory that this field uses will not be reclaimed until the application terminates or the class
goes out of scope. This is wasteful in general and can be avoided in many cases.

```java
public class Allianace {
  private static List<String> rebelNames = new ArrayList<>();  // <<< This field will live for the life
                                                               // of the class (or even the application)

  private void populateTheRebellion(int numberOfSoldiers) {
    ... add Rebellion soldiers
  }
  public void launchTheRebellion()
    populateTheRebellion(100);
    attackTheEmpire();
}
```

### Non-Static Inner Classes
Non-static inner classes that are reference outside the enclosing class will cause an instance
of the enclosing class to be created.  This will cause a leak of memory even when the enclosing
class goes out of scope.

```java
public class Outer {
    public Map<String, String> largeMapOfStuff;

    public class Inner {  // non-static inner class
        public String tiny;

        public Inner(String tiny) {
            this.tiny = tiny;
        }
  }
}

public void doWork() {
  var smallAmount = new Inner("small amount");  // This implicitly initializes the Outer class
                                                // and when this Inner class object goes out
                                                // of scope it will cause a memory leak
}
```

#### How do I fix this?:

- **Always** declare your inner classes as “static”.

- New versions of IntelliJ should give you a `warning` if you don’t declare them static.

### Unclosed Resources
The creation of resources that require `closing` (explicitly or implicitly), which are not closed
when you are through with them, will cause a memory leak.  This typically occurs( but is not limited
to) when you create a new instance of a class that indicates it needs to be closed (it typically
implements AutoCloseable). A good example is the “InputStream” class, which implements the AutoCloseable
interface. However, the implementation of the AutoCloseable interface within support classes is not a
given. You should also be warry of database connections, etc. that might also require closing based on
the libraries documentation.

```java
// This WILL create a memory leak
//
private String readData_withMemoryLeak() throws IOException {
    // This InputStream is not closed and creates a memory leak!
    InputStream fileStream = new ClassPathResource("someFile.json").getInputStream();
    return IOUtils.toString(inputStream, StandardCharsets.UTF_8);
}


// This will NOT create a memory leak
// Try-With-Resources handles all AutoCloseable extending classes
//
private String readData_noMemoryLeak_tryWithResources() throws IOException {

    // << try with resources will autoclose the InputStream
    try (var closeable = new ClassPathResource("someFile.json").getInputStream()) {
        return IOUtils.toString(closeableFileStream, StandardCharsets.UTF_8);
    }
}


// This will not create a memory leak BUT ignores the convenient
// AutoCloseable interface. This pattern can also be used with
// various database connections that might require closing
//
private String readData_noMemoryLeak_manualClose() throws IOException {

    InputStream fileStream = new ClassPathResource("someFile.json").getInputStream();
    try {
        return IOUtils.toString(inputStream, StandardCharsets.UTF_8);
    } catch (Exception e) {
        // handle some exception
    } finally {
        if (null != fileStream) {
          fileStream.close();
        }
    }
}
```
## Tools
### Realtime Analysis
[VisualVM](https://visualvm.github.io/) is a decent tool that can allow you to visualize your applications running memory requirements along with garbage collection analysis.

![VisualVM](../assets/java-memory-leaks-visual-vm.png)

[Eclipse Memory Analyzer](https://eclipse.dev/mat/) is another graphical tool, similar to VisualVM, that allows you to investigate
the memory of your application. Memory Analyzer has a nice feature to analyze and surface suspected memory leaks in a graphical format allowing you to quickly drill down into potential issues.

![Eclipse Memory Analyzer](../assets/java-memory-leaks-eclipse-memory-analyzer.png)

### Static Analysis with AI
GitHub CoPilot does a decent job of statically analyzing Java classes for memory leaks in IntelliJ

![GitHub CoPilot Response](../assets/java-memory-leaks-static-analysis-github-copilot-response.png)

On JDK 21, each zlib call on a heap array runs inside a JNI critical region that holds the GC locker. Large payloads (an edsdoj ATLAS record is about 400 KB in record's response and about 630 KB from search-proxy) under concurrent load keep G1 from collecting. Allocations then fail with OutOfMemoryError ("Retried waiting for GCLocker too often") while the heap still holds collectable garbage.

Also, the Deflater created in compress() was never end()ed, so its native zlib memory stayed held until GC ran its cleaner.

## Summary
Memory leaks happen, but there are may ways to help reduce the chances of create them. Understanding
the various categories of leaks can help you be aware of the pitfall when you are coding and
when you are reviewing someone elses code. Utilizing your IDE can help identify leaks before
they are committed. Code reviews can help catch potential leaks. Tools like VisualVM and AI
can help you locate existing, broad, memory leaks.
