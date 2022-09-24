# Java Interview Questions

Association vs Abstraction vs Composition - https://stackoverflow.com/questions/885937/what-is-the-difference-between-association-aggregation-and-composition

hashcode and equals override cases

when to use serialization vs externalizable interface

What is CopyOnWriteArrayList

How will you design your custom Connection Pool in Java?

how hashmap put and get method work
(https://stackoverflow.com/questions/11559954/internals-of-how-the￾hashmap-put-and-get-methods-work-basic-logic-only)

rehashing and race condition, infinite loop
(https://stackoverflow.com/questions/10655239/rehashing-process-in￾hashmap-or-hashtable

https://stackoverflow.com/questions/19691920/collision-resolution￾in-java-hashmap)

strong reference and weak reference Java
(https://www.geeksforgeeks.org/types-references-java/
https://community.oracle.com/blogs/enicholas/2006/05/04/

understanding-weak-references
https://stackoverflow.com/questions/299659/whats-the-difference￾between-softreference-and-weakreference-in-java)

synchronisation in java (https://stackoverflow.com/questions/
5168272/threading-and-synchronisation-in-java)

Is it better to synchronize critical sections of getInstance() 
method or the whole getInstance() method
ways to iterate over Map in Java and complexity

enumeration iterator and listiterator in java

Why clone is protected

Where we prefer composition over inheritance

Inner class and types

### Multithreading
diff btw countdown latch and cyclic barrier (1. countDown() can be 

called from anywhere by any other thread/threads while no of threads 

need to reach barrier point of execution for everyone to proceed)

How do you pass a job from Thread 1 to Thread 2 to Thread 3 (like assembly line - using queue)

How do you avoid a deadlock in Java

difference between Executor.submit() and Executer.execute() methods

Class and object level locking

Future for completed tasks - Completable Future - java 8

Lock on object and release (this) exception

Own countdownLatch, Cyclic Barrier and Priority Queue

@Transactional annotation

Intrinsic Locks and Synchronisation - video

List & set replacements in concurrent package

AutoClosable

Java Garbage Collection Types

JVM switch

Create custom heap

Create LRU cache

Class loaders

Initialiser and linker

Immutable

Natural ordering in pq

Distributed scheduling java

Kadanes Algo to find GC-rich regions

There is a very big text file containing words? How would you read & process it to print the below output?

Class and object level locking

Synchronisation

Future for completed tasks - Completable Future - java 8

Why clone is protected

Lock on object and release (this) exception

Concurrent gc

Where we prefer composition over inheritance

Inner class

Running gc forcefully

Own countdown watch, Cyclic Barrier and Priority Queue

### Design Patterns

difference btw factory and abstract factory pattern
(http://javarevisited.blogspot.in/2013/01/difference-between￾factory-and-abstract-factory-design-pattern-java.html
https://en.wikipedia.org/wiki/Abstract_factory_pattern)

difference btw di and factory
(https://stackoverflow.com/questions/557742/dependency-injection-vs￾factory-pattern)

### Servlet

servlet load on startup

Servlet init param in web.xml

Servlet context param in web.xml

spring bean-factory vs application-context (lazy getBean() vs eager)

Spring architecture

Hibernate architecture

How easy spring boot is - dictionary app

Servlet life cycle

is servlet thread safe

What are servlet filters

forward vs send-redirect in servlet

PrintWriter vs Servlet Output Stream

Loader vs listener in spring
(https://stackoverflow.com/questions/11815339/role-purpose-of￾contextloaderlistener-in-spring)

what is Servlet listener

### Hibernate

Hibernate inheritance type - table per class etc
https://stackoverflow.com/questions/5787957/reentrantsynchronization-behavior-with-synchronized-statements

hibernate n+1 problem

Flushing in hibernate session


***

——————————————————————————————————————————————————————————————————
			Interview Questions
——————————————————————————————————————————————————————————————————


*******************************
****  Java  ****
*******************************

-> Abstraction
https://www.geeksforgeeks.org/abstraction-in-java-2/

-> Overloading 
(Important Points:-
1. Overloaded methods MUST change the argument list (signature),
2. signature does not include return type
3. Overloaded methods CAN change the return type, (change parameters + return type) 
4. Overloaded methods CAN change the access modifier (change parameters + access modifier)
5. Overloaded methods CAN declare new or broader checked exceptions, 
6. A method can be overloaded in the same class or in a subclass

-> overload by ONLY changing return type - No :: But overloading by change parameters and return type - Yes (Example is Math.min for int, long, float and double)
https://stackoverflow.com/questions/2439782/overload-with-different-return-type-in-java

-> Method overloading Integer to String :: Special case (Method overloading and null error in Java) => looks for specific
https://www.geeksforgeeks.org/method-overloading-null-error-java/

-> Overloading with Auto-boxing
https://www.geeksforgeeks.org/method-overloading-autoboxing-widening-java/

-> Dynamic dispatch and upcasting
https://www.geeksforgeeks.org/dynamic-method-dispatch-runtime-polymorphism-java/

-> Static method overriding - 
https://www.geeksforgeeks.org/can-we-overload-or-override-static-methods-in-java/

-> Rules of overriding
https://www.geeksforgeeks.org/overriding-in-java/

-> overriding  :: covariant parameter types in methods make overloading, because of different type
https://stackoverflow.com/questions/12439649/why-are-contravariant-parameter-types-in-java-not-allowed-for-overriding

-> overriding  :: Java allows the return type to be covariant in overriding

--> Java type conversions
https://way2java.com/casting-operations/java-int-to-double/

-> narrowing in java
https://stackoverflow.com/questions/23949132/what-exactly-is-narrowing-type-conversion-in-java

-> Association, Composition and Aggregation in Java
https://www.geeksforgeeks.org/association-composition-aggregation-java/

-> strong reference, weak reference and phantom reference Java
https://www.geeksforgeeks.org/types-references-java/
https://community.oracle.com/blogs/enicholas/2006/05/04/understanding-weak-references
https://stackoverflow.com/questions/299659/whats-the-difference-between-softreference-and-weakreference-in-java
https://dzone.com/articles/finalization-and-phantom
https://docstore.mik.ua/orelly/java-ent/jnut/ch13_01.htm

-> Writing to File Java IO
http://www.baeldung.com/java-write-to-file

-> What is serialization
https://stackoverflow.com/questions/447898/what-is-object-serialization/31651945#31651945
http://www.jusfortechies.com/java/core-java/serialization.php

-> When child class is serialized does parent class get serialized?
Ans: No, If parent is not extending Serializable interface, parents field don't get serialized. - if classes higher in hierarchy implements Serializable interface , there constructor will be executed
Java serialization process only continues in object hierarchy till the class is Serializable
https://javarevisited.blogspot.com/2011/04/top-10-java-serialization-interview.html#ixzz5HO13qI74

-> object is serializable but it includes a reference to a non-serializable -> NotSerializableException
http://java-questions.com/Serialization-interview-questions.html

-> when to use serialization vs externalizable interface
https://stackoverflow.com/questions/817853/what-is-the-difference-between-serializable-and-externalizable-in-java

-> Oracle Qns on serialization
http://www.oracle.com/technetwork/java/javase/tech/serializationfaq-jsp-136699.html#whyserial
http://www.oracle.com/technetwork/articles/java/javaserial-1536170.html

-> if serialVersionUID check fails - InvalidClassException is thrown

-> Hashcode and equals override cases
https://www.geeksforgeeks.org/override-equalsobject-hashcode-method/
https://javaranch.com/journal/2002/10/equalhash.html
http://www.techiekunal.in/2017/12/hashcode-and-equals-override-interview.html)

-> how Hashmap put and get method work
https://stackoverflow.com/questions/11559954/internals-of-how-the-hashmap-put-and-get-methods-work-basic-logic-only
http://www.nurkiewicz.com/2014/04/hashmap-performance-improvements-in.html

-> Hashmap get infinite loop
https://stackoverflow.com/questions/35534906/java-hashmap-getobject-infinite-loop

-> ClassNotFoundException and NoClassDefFoundError
https://dzone.com/articles/java-classnotfoundexception-vs-noclassdeffounderro

-> ways to iterate over Map in Java and complexity
http://www.sergiy.ca/how-to-iterate-over-a-map-in-java/

-> try with resource thing should implement
AutoClosable - interface and close() method. - An object that may hold resources (such as file or socket handles) needs this. It is part of Garbage collection with Automatic Resource Management in Java. File/StreamClasses/Socket does not go to Heap, they go to native memory. So they are non garbage collectable.
https://stackoverflow.com/questions/18510031/will-stream-classes-or-connections-considered-as-a-resource-leak-in-java

-> working of put in HashSet
if object is duplicate then no insertion - https://www.geeksforgeeks.org/internal-working-of-sethashset-in-java/

-> how arraylist grows (new array and shifting)
creates new array and copy elements after it reaches threshold

-> Thread states and meanings
https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.State.html

-> Countdownlatch vs cyclic barrier
http://www.baeldung.com/java-cyclic-barrier
https://www.geeksforgeeks.org/java-util-concurrent-cyclicbarrier-java/
http://javarevisited.blogspot.in/2012/07/cyclicbarrier-example-java-5-concurrency-tutorial.html
https://stackoverflow.com/questions/10156191/real-life-examples-for-countdownlatch-and-cyclicbarrier

-> sleep vs wait vs yield
https://stackoverflow.com/questions/1036754/difference-between-wait-and-sleep
http://javarevisited.blogspot.in/2011/12/difference-between-wait-sleep-yield.html

-> Lock interface hierarchy
https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/locks/package-tree.html

-> Condition interface Example
http://javarevisited.blogspot.in/2015/06/java-lock-and-condition-example-producer-consumer.html

-> How do you pass a job from Thread 1 to Thread 2 to Thread 3 (like assembly line - using queue)
	
-> How do you avoid a deadlock in Java

-> rehashing and race condition, infinite loop
(https://stackoverflow.com/questions/10655239/rehashing-process-in-hashmap-or-hashtable
https://stackoverflow.com/questions/19691920/collision-resolution-in-java-hashmap)

-> synchronisation in java	
https://stackoverflow.com/questions/5168272/threading-and-synchronisation-in-java

-> Is it better to synchronize critical sections of getInstance() method or the whole getInstance() method

-> atomic operations in java
https://stackoverflow.com/questions/4756536/what-operations-in-java-are-considered-atomic

-> Java memory model and concurrency (Imp)
http://tutorials.jenkov.com/java-concurrency/java-memory-model.html

-> difference btw factory and abstract factory pattern
(http://javarevisited.blogspot.in/2013/01/difference-between-factory-and-abstract-factory-design-pattern-java.html
https://en.wikipedia.org/wiki/Abstract_factory_pattern)

-> difference btw di and factory
https://stackoverflow.com/questions/557742/dependency-injection-vs-factory-pattern

-> does Hashset allow multiple same keys and null

-> hashtable vs hashMap
https://stackoverflow.com/questions/40471/differences-between-hashmap-and-hashtable

-> difference between Executor.submit() and Executer.execute() methods

-> enumeration iterator and listiterator in java

-> Class and object level locking

-> Future for completed tasks - Completable Future - java 8

-> Why clone is protected

-> Lock on object and release (this) exception

-> Concurrent GC

-> what takes more memory, Integer or int
https://www.javamex.com/tutorials/memory/object_memory_usage.shtml

-> Where we prefer composition over inheritance
http://javarevisited.blogspot.in/2013/06/why-favor-composition-over-inheritance-java-oops-design.html

-> Inner class and types
https://www.geeksforgeeks.org/inner-class-java/

-> Running GC forcefully

-> Own countdownLatch, Cyclic Barrier and Priority Queue

-> Intrinsic Locks and Synchronisation - video

-> Exchangers in Java

-> Reentrant synchronization
https://stackoverflow.com/questions/5787957/reentrant-synchronization-behavior-with-synchronized-statements

-> List & set replacements in concurrent package (CopyOnWriteArrayList and CopyOnWriteArraySet)

-> why enum singleton are better
http://javarevisited.blogspot.in/2012/07/why-enum-singleton-are-better-in-java.html

-> volatile keyword
https://stackoverflow.com/questions/17748078/simplest-and-understandable-example-of-volatile-keyword-in-java/47695757#47695757
http://javarevisited.blogspot.in/2011/06/volatile-keyword-java-example-tutorial.html
http://tutorials.jenkov.com/java-concurrency/volatile.html
https://stackoverflow.com/questions/19744508/volatile-vs-atomic

-> atomic in Java
https://stackoverflow.com/questions/4756536/what-operations-in-java-are-considered-atomic

-> Immutability in Java
https://www.journaldev.com/129/how-to-create-immutable-class-in-java

-> Condition Interface Example
http://javarevisited.blogspot.in/2015/06/java-lock-and-condition-example-producer-consumer.html

-> Good and bad of CMS Collector
https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/cms.html

-> Immutability
https://howtodoinjava.com/core-java/basics/how-to-make-a-java-class-immutable/
https://www.journaldev.com/129/how-to-create-immutable-class-in-java

-> use case for System.gc()

-> Sorting algo in Arrays.sort() and Collections.sort()
https://stackoverflow.com/questions/32334319/why-does-collections-sort-use-mergesort-but-arrays-sort-does-not

-> Why is it bad practice to call System.gc()?
https://stackoverflow.com/questions/2414105/why-is-it-bad-practice-to-call-system-gc

-> Does finally always execute in Java?
https://stackoverflow.com/questions/65035/does-finally-always-execute-in-java?rq=1

-> force GC to run
-> https://stackoverflow.com/questions/20893268/is-there-a-way-to-schedule-a-full-garbage-collection-in-java?noredirect=1&lq=1
https://stackoverflow.com/questions/1481178/how-to-force-garbage-collection-in-java
create fantom reference to force gc

-> finalize() vs phantom reference
finalize will be run by JVM, not sure when. While we can create ReferenceQueue and pass to PhantomReference along with object. So will keep on polling queue so when GC will run and collect the reference from Queue, we will poll will return null, and we will know.
Example - Load a big file 70% of RAM size. It will go to native memory and after use we will call finalize() which will call close but we will never know if this file is removed from memory or still there.
If we want to load same size file again and old file is there so it will give OutOfMemoryError. To avoid this we can use PhantomReference and ReferenceQueue to be aware of when GC removed file from memory. After this check we can load 2nd file without error.
https://dzone.com/articles/finalization-and-phantom

-> Locking in java - Optimistic vs Pessimistic
Non blocking(optimistic/CAS) algorithms use low-level machine instructions which are atomic to ensure the atomicity of higher-level operations.
https://dzone.com/articles/java-concurrency-%E2%80%93-part-6
https://stackoverflow.com/questions/32796868/locking-in-java-optimistic-vs-pessimistic
Optimistic - AtomicInteger and other classes - non blocking - Compare and Swap (CAS) - disconnected/distributed mode - dirty check is there
Pessimistic - synchronised/locking - connected mode - blocking flow, delay

-> getting results from ExecutorService as they are completed - ExecutorCompletionService's
https://stackoverflow.com/questions/4912228/when-should-i-use-a-completionservice-over-an-executorservice
ExecutorService = incoming queue + worker threads
CompletionService = incoming queue + worker threads + output queue

-> how much memory Reference variable take - it is a pointer so - 32 bit or 64 bit (machine dep)
https://stackoverflow.com/questions/1348008/memory-allocation-how-much-space-does-a-reference-occupy-in-java

-> how much memory String "hello" will take - on 64 bit => 36 + length() * 2
https://stackoverflow.com/questions/4385623/bytes-of-a-string-in-java

-> problems with hashmap
http://skasturi.blogspot.in/2011/12/goldmansachs-interview-experience.html
[Question 4: As my project is on hierarchical hashmaps he asked me the time complexity of various operations on Hashmaps which I told him. Then he asked me the problems that occur with various type of hashmaps. The following are what I explained: 
Hashmaps have the following problems:
i) Boxing, Unboxing. - only works for Objects.
ii) Memory allocation. - rehashing
iii) Open-addressing - vs - Separate chaining. - collision resolution 
iv) Size of the hash table. - key distribution]


-> What is overloading an interface? Why would you do that?
<T> T[] toArray(T[] a); method in Collection Interface. <T> is type from argument

-> Diamond Problem

-> Linear Probing Vs Quadratic Probing

-> References Vs Pointers, Why do we need references when we have pointers?

-> what is classpath in java

-> print series 010203040506.. using multi-threading 1st thread will print only 0 2nd thread will print only even numbers and 3rd thread print only odd numbers.

-> Generics in Java - questions
http://javarevisited.blogspot.in/2012/06/10-interview-questions-on-java-generics.html

-> Java 8
https://www.mkyong.com/tutorials/java-8-tutorials/

-> how enum works in java
https://stackoverflow.com/questions/32354107/how-are-enums-internally-represented-in-java
https://www.geeksforgeeks.org/enum-in-java/

-> island of isolation problem - circular referencing

-> polymorphism cases with Object - String

-> can Array be volatile

-> why we have checked exceptions

-> finally on system.err

-> why logger is private static final
https://sbforge.org/sonar/rules/show/squid:S1312?layout=false

-> Catching java.lang.OutOfMemoryError?
https://stackoverflow.com/questions/2679330/catching-java-lang-outofmemoryerror
https://stackoverflow.com/questions/3058198/can-the-jvm-recover-from-an-outofmemoryerror-without-a-restart?noredirect=1&lq=1
https://stackoverflow.com/questions/352780/when-to-catch-java-lang-error?noredirect=1&lq=1
https://stackoverflow.com/questions/88235/dealing-with-java-lang-outofmemoryerror-permgen-space-error?rq=1

-> when to throw checked exceptions?

-> exception hierarchy?
https://www.geeksforgeeks.org/checked-vs-unchecked-exceptions-in-java/

-> create cache which will not be garbage collected by JVM

-> how LinkedHashMap preserves order, put method implementation

-> custom threads in ExecutorService, given thread priority in task

-> restrict object from garbage collection - static or Singleton - global state
https://stackoverflow.com/questions/4127458/when-would-the-garbage-collector-erase-an-instance-of-an-object-that-uses-single

-> OS threads, process scheduling and java native threads
https://stackoverflow.com/questions/2653458/understanding-javas-native-threads-and-the-jvm
https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/4_Threads.html
https://stackoverflow.com/questions/15983872/difference-between-user-level-and-kernel-supported-threads?rq=1
http://www.personal.kent.edu/~rmuhamma/OpSystems/Myos/threads.htm
http://web.cs.ucdavis.edu/~pandey/Teaching/ECS150/Lects/05scheduling.pdf

-> create java memory leak
https://stackoverflow.com/questions/4948529/easiest-way-to-cause-memory-leak-in-java?noredirect=1&lq=1

->  s3 = s1 + s2 how it works? using StringBuilder

-> create custom lock class
https://codereview.stackexchange.com/questions/97568/simple-implementation-of-a-reentrantlock

-> why we need synchronised for wait and notify

-> How BigDecimal works

-> MainThread has 1 task list and worker threads. how MT will execute sync flow so that MT moves when all threads are done.

-> can class level lock and object level lock work in parallel
https://stackoverflow.com/questions/3718148/java-class-level-lock-vs-object-level-lock

-> index based ds for multiple threads -> PriorityBlockingQueue is from concurrent package
https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/PriorityBlockingQueue.html

-> is PriorityQueue thread safe? No, it belongs to util package

-> Getting Exception Stack Trace to String value
https://www.fromdev.com/2010/06/10-simple-string-utility-methods-for.html

-> hidden features of java
https://stackoverflow.com/questions/15496/hidden-features-of-java

-> Java cheatsheet for Print
https://introcs.cs.princeton.edu/java/11cheatsheet/

-> concurrency vs parallelism

-> Runnable vs Callable in Java, is there difference of cancellation?

-> how callable works

-> no covariance between primitives
https://stackoverflow.com/questions/22154572/method-return-value-covariance-for-primitives-is-it-works

*******************************
****  SQL  *****
*******************************

ACID properties

GroupBy

Self Join and Alias(table/query)

Normalization

-> Indexing in MySQL DB
https://dev.mysql.com/doc/refman/5.7/en/mysql-indexes.html

-> can we index date/string type column in MySQL
it is better if they are in numeric format, string makes index size bigger and there is limit on memory size of index.
Unfortunately, indexes can only be used starting at the beginning. You don't have to use the whole index, but the query has to use its components in order starting with the first.
https://stackoverflow.com/questions/1898453/does-index-on-varchar-make-performance-difference

-> innoDb vs MyIsam
https://dba.stackexchange.com/questions/1/what-are-the-main-differences-between-innodb-and-myisam

Full text search - Elastic search uses inverted index, even mysql MyISAM uses same.

Views Vs Tables, Triggers, Joins

condition inside aggregate functions
https://stackoverflow.com/questions/5434557/filtering-inside-count-in-sql-server

-> safe and idempotent methods in REST
https://blog.4psa.com/wp-content/uploads/Blog.Rest_.jpg

*******************************
****  Servlet  *****
*******************************
-> Servlet life cycle

-> is servlet thread safe

-> What are servlet filters
https://stackoverflow.com/questions/4720942/difference-between-filter-and-listener-in-servlet-java-ee

-> what is Servlet listener
https://www.journaldev.com/1945/servletcontextlistener-servlet-listener-example

-> servlet load on startup

-> Servlet init param in web.xml

-> Servlet context param in web.xml

-> Servlet:- Send redirect vs forward
https://stackoverflow.com/questions/2047122/requestdispatcher-forward-vs-httpservletresponse-sendredirect

-> PrintWriter vs ServletOutputStream
https://way2java.com/servlets/java-printwriter-vs-servletoutputstream/


*******************************
****  Hibernate  ****
*******************************

-> Hibernate architecture

-> Hibernate inheritance type - table per class etc
https://www.dineshonjava.com/hibernate/implementing-inheritance-in-hibernate/

-> Flushing in hibernate session

-> hibernate n+1 problem


*******************************
****  Design  ****
*******************************

-> Design patterns examples from JDK
https://stackoverflow.com/questions/1673841/examples-of-gof-design-patterns-in-javas-core-libraries

-> Strategy Design Pattern
https://www.journaldev.com/1754/strategy-design-pattern-in-java-example-tutorial
https://www.geeksforgeeks.org/strategy-pattern-set-1/

-> How will you design your custom Connection Pool in Java?

-> Create custom heap
https://courses.cs.washington.edu/courses/csep521/07wi/prj/rick.pdf

-> LRU Implementation
http://www.allprogrammingtutorials.com/tutorials/implementing-lru-cache-in-java.php

-> Tinty URL

-> Whatsapp / FB Messenger - Chat

-> Netflix / Youtube - Streaming

-> Uber Cab Booking

-> Design Snake And Ladder Game - you identify all the classes and its member variable and methods and relationship among different classes.

-> Design Conference Room Allocation system considering the time and number of rooms available constraints.

-> Design a parking lot system

-> Design a traffic light system

-> Design an olympic game

-> Implement a Library System

-> Suppose you have to design an election campaign application
The class which I told him were: State, Constituency, Candidate, Party, Voter.

-> Design cricbuzz.

-> Design notification system.

-> implement stack. I did it using an arraylist.

-> Load balancing

-> How Load Balancing works
Software - HAProxy - https://www.youtube.com/watch?v=L6U0PcESQ4Y
Hardware

-> Client Server Architecture.

-> Connection pool

** Airtel Interview
-> how life cycle management is implemented in spring framework. how will you manage bean life cycle in your own container implementation. UIDAI service
A
B
C		Common Module :: using common service to fetch user info from UIDAI. inputs send to UIDAI are (#aadharNo, binary thumb impression data).
D

Common module will be used by all A,B,C and D. they all will have jar for common module.
I require to implement PreProcessingHook and PostProcessingHook. design pattern for life cycle management?

https://www.gridshore.nl/2008/08/09/the-life-cycle-pattern/

——————————
-> managing congustion in assigning new no for new vehicle
HR A 12 9999
HR B 12 0000
——————————
-> airtel various services and milestones
process users request for new mobile no activation
event based architecture was proposed. Accepted

-> searching mobile no for user LIKE Query (%1234%) 
***1111***

-> caching REST web services

-> CAP theorem

-> cache strategy

-> create own blocking queue
https://netjs.blogspot.in/2017/10/how-to-create-your-own-blockingqueue-java-program.html


Resources
http://dancres.github.io/Pages/
https://gist.github.com/vasanthk/485d1c25737e8e72759f
https://github.com/shashank88/system_design
https://www.hiredintech.com/classrooms/system-design/lesson/52
https://github.com/checkcheckzz/system-design-interview
http://journal.stuffwithstuff.com/2013/12/08/babys-first-garbage-collector/
https://github.com/donnemartin/system-design-primer#layer-4-load-balancing
http://www.puncsky.com/blog/2016/02/14/crack-the-system-design-interview/


-> API gateway throtelling


*******************************
****  Spring  ****
*******************************

-> Spring architecture

-> Spring
Inject singleton bean in prototype bean
https://prasanthnath.wordpress.com/2013/03/21/injecting-a-prototype-bean-into-a-singleton-bean/
http://dolszewski.com/spring/accessing-prototype-bean-in-singleton/

-> Spring Interview Questions
https://intellipaat.com/interview-question/spring-interview-questions/
http://www.baeldung.com/spring-interview-questions
https://www.journaldev.com/2696/spring-interview-questions-and-answers

-> Inject string bean to constructor
https://stackoverflow.com/questions/41570821/spring-how-to-inject-a-string-bean-to-the-constructor
https://www.petrikainulainen.net/programming/spring-framework/spring-from-the-trenches-injecting-property-values-into-configuration-beans/

-> Role based authorisation in spring security
https://docs.spring.io/spring-security/site/docs/4.0.4.RELEASE/apidocs/org/springframework/security/access/annotation/Secured.html

-> Difference Between @Controller, @Component, @Repository, and @Service Annotations
https://stackoverflow.com/questions/6827752/whats-the-difference-between-component-repository-service-annotations-in

-> bean-factory vs application-context (lazy getBean() vs eager)
http://www.oodlestechnologies.com/blogs/Difference-between-BeanFactory-and-ApplicationContext

-> Loader vs listener in spring
https://stackoverflow.com/questions/11815339/role-purpose-of-contextloaderlistener-in-spring

-> @Transactional annotation

-> Spring Steriotypes

-> way of creating beans
https://docs.spring.io/spring-javaconfig/docs/1.0.0.m3/reference/html/creating-bean-definitions.html

-> Spring exception handling
https://www.journaldev.com/2651/spring-mvc-exception-handling-controlleradvice-exceptionhandler-handlerexceptionresolver

-> Design patterns used in Spring Framwork
https://blog.eduonix.com/java-programming-2/learn-design-patterns-used-spring-framework/

-> How Spring IOC container works
https://blog.eduonix.com/java-programming-2/learn-design-patterns-used-spring-framework/
https://stackoverflow.com/questions/230084/internals-of-spring-framework-and-other-ioc-containers

-> Spring Bean Life Cycle

==========================================================
Learning Agenda
---------------

Distributed scheduling java

There is a very big text file containing words ? How would you read & process it to print the below output.
Divide and Conquer - Video

Learn Apache Kafka

http://www.michael-noll.com/blog/2014/08/18/apache-kafka-training-deck-and-tutorial/
http://www.michael-noll.com/blog/2013/03/13/running-a-multi-broker-apache-kafka-cluster-on-a-single-node/
https://cognitiveclass.ai/courses/simplifyingdatapipelines/

Learn Java Lambda
https://www.youtube.com/watch?v=Oif7Udc5ImM&list=PLKCk3OyNwIzv6qi-LuJkQ0tGjF7gZTpqo

Java 8 Features
https://www.youtube.com/watch?v=SmAFtvff4fE&list=PLKCk3OyNwIztET9OeMGT5qZgTATTCkTvF
https://www.youtube.com/watch?v=SmAFtvff4fE&list=PLKCk3OyNwIztF-LUBWV1F4s3UzSYKNI-T

Java 9
https://www.youtube.com/watch?v=ihlx-uoKEl4&list=PLX8CzqL3ArzXN3lil7kns0RRJoMcEJ_9O

Microservice patterns
https://www.youtube.com/watch?v=84W9iY3CwdQ&list=PLX8CzqL3ArzXN3lil7kns0RRJoMcEJ_9O&index=10

Learn Drools - Business Rule Engine

Quantum Computing Mooc
https://onlinecourses.nptel.ac.in/noc18_cy07/preview

Github Trending
https://github.com/trending/java
http://codekata.pragprog.com/


Generic SD
https://softwareengineeringdaily.com/

Cassandra
https://academy.datastax.com/courses

Apache Kafka
https://www.confluent.io/online-talks/

base problems Algo
https://www.educative.io/collection/5642554087309312/5679846214598656

Microservices
https://www.youtube.com/watch?v=PFQnNFe27kU
https://www.youtube.com/watch?v=sHNYcEOsxp4
https://www.youtube.com/watch?v=wgdBVIX9ifA
https://www.youtube.com/watch?v=kb-m2fasdDY
https://www.youtube.com/watch?v=Ijs55IA8DIk


Coding prep and sea of problems

https://www.geeksforgeeks.org/how-to-prepare-for-acm-icpc/
http://codeforces.com/gyms
https://www.deadline24.pl/contest/deadline24/
https://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=604
https://www.quora.com/What-are-the-various-online-programming-contests


===============================================================
Goldman Sachs Questions
===============================================================
OS - Critical section problem, 

Network
https://www.geeksforgeeks.org/layers-osi-model/
https://www.geeksforgeeks.org/basics-computer-networking/

===============================================================
Algorithms: 1. Tree – Preoder, PostOrder, Inorder 2. Graph – DFS vs BFS
String matching like Robin karp? or KMP
1 - Implement a BST with the methods `put(t)`, `contains(t)` and `in_order_traversal`. Get the failing unit tests to pass. 
Balanced tree. Insert function. Height of tree. - Theory
8) tree given with 2 nodes having same child. Find that sort of thing in tree.
9) find the common ancestor of 2 nodes in binary tree
-> need to store phone numbers such that we will search all numbers starting from 987, or 98765 like this.  - Trie
-> recursive in order traversal
-> in-order and reverse in-order together

-> Anagram and Palindrome

-> Given circular linked list, detect loop in it.
https://www.geeksforgeeks.org/detect-and-remove-loop-in-a-linked-list/

-> Min flip to make binary string alternate.
https://www.geeksforgeeks.org/number-flips-make-binary-string-alternate/

-> Find all permutations of string
http://javarevisited.blogspot.in/2015/08/how-to-find-all-permutations-of-string-java-example.html
https://www.geeksforgeeks.org/write-a-c-program-to-print-all-permutations-of-a-given-string/

Maximum possible stolen value from houses.
https://www.geeksforgeeks.org/find-maximum-possible-stolen-value-houses/

Find smallest element in sorted rotated array
https://www.geeksforgeeks.org/find-minimum-element-in-a-sorted-and-rotated-array/

1 - A robot can only move in four directions , UP(U), DOWN(D),LEFT(L),RIGHT(R). Given a string consisting of instructions to move , output the co-ordinates of robot after the executing the instructions. Initial position of robot is at origin(0,0).
https://www.geeksforgeeks.org/position-of-robot-after-given-movements/

-> sum of fraction, with simplified output 
https://www.geeksforgeeks.org/program-to-add-two-fractions/

-> Find First Unique
Ref: https://www.geeksforgeeks.org/given-a-string-find-its-first-non-repeating-character/

-> given an array, need to go from 0-n, with atmost no. Of steps as a[i]. Find minimum steps we need for given array.(this was a dp solution)
https://www.geeksforgeeks.org/minimum-number-of-jumps-to-reach-end-of-a-given-array

-> Find Second Smallest 
https://www.geeksforgeeks.org/to-find-smallest-and-second-smallest-element-in-an-array/

-> First Missing Positive
https://www.geeksforgeeks.org/find-the-smallest-positive-number-missing-from-an-unsorted-array/

-> string compactor test. (8 Compress String)	• aabbbcc would go to a2b3c 	• abc would go to a1b1c1

-> Count unique substring of length k 
https://www.geeksforgeeks.org/count-number-of-substrings-with-exactly-k-distinct-characters/

-> Longest Uniform Substring - https://github.com/SushiGuy/goldman-sachs-test/blob/master/goldman-solution.cs
(https://www.geeksforgeeks.org/length-of-the-longest-substring-without-repeating-characters/)

-> Fibonacci Series for very large n
https://www.geeksforgeeks.org/large-fibonacci-numbers-java/

-> Child can take 1, 2, 3 steps. No of ways to take n stairs in m steps.
https://www.geeksforgeeks.org/count-ways-reach-nth-stair/

-> length of smallest subarray whose sum is greater than the target value
https://www.geeksforgeeks.org/minimum-length-subarray-sum-greater-given-value/

-> 6 generate rand(7) from rand(5) - 
https://www.geeksforgeeks.org/generating-random-numbers-in-java/

-> pair in BST with given sum

-> Two linked lists - represent numbers, Subtract linked list.

-> Form the largest possible number from the array of number.
https://www.geeksforgeeks.org/given-an-array-of-numbers-arrange-the-numbers-to-form-the-biggest-number/

-> sAnagram
https://www.geeksforgeeks.org/print-pairs-anagrams-given-array-strings/

-> Given an array of integers and a sum, output the number of pairs  whose addition is equal to the given sum
https://www.geeksforgeeks.org/count-pairs-with-given-sum/

-> separate even and odd in linkedList keeping order same

===============================================================
Puzzle - 
===============================================================
-: Water Jug Puzzle

-: https://www.geekyprep.com/puzzles/85/Round-Table-Coin-Game. Variant of this questions on Square table instead of Round Table.

-: 8 COINS PUZZLE
http://www.cut-the-knot.org/blue/EightCoins.shtml

-: GOLD FOR SEVEN DAYS
http://www.mytechinterviews.com/gold-for-7-days-of-work

-: angle between hour hand and minute hand at a given time.

-: given a rod, and length wise cost. Return maximum profit we can get.


-: 25 HORSES PUZZLE
http://www.programmerinterview.com/index.php/puzzles/25-horses-3-fastest-5-races-puzzle/

-: DOOR 1 HAVING HAPPINESS BUT DOOR 2 NOT . PERSON 1 WILL ALWAYS SPEAK TRUTH AND PERSON 2 IS A LIAR. YOU HAVE TO ASK 1 SAME QUESTION TO BOTH THE PERSONS TO FIND OUT WHICH DOOR IS HAVING HAPPINESS

===============================================================
===============================================================
Microsoft Interview
===============================================================
===============================================================
Experience
https://www.geeksforgeeks.org/microsoft-interview-experience-set-167-7-years-experienced/
https://www.geeksforgeeks.org/microsoft-interview-experience-set-137-software-engineer-ii/
https://www.geeksforgeeks.org/find-the-k-most-frequent-words-from-a-file/


https://www.glassdoor.co.in/Interview/Skype-Interview-Questions-E35331.htm	

Trees
https://www.youtube.com/watch?v=sqVefIEttT0&list=PLC3855D81E15BC990

DP	
https://www.youtube.com/watch?v=T4bY72lCQac&list=PLqM7alHXFySGPTfjt1BlSpX96dYQIaYIq

(Step-1): You should have practical understanding of the Algorithms (e.g. When to use BackTracking, When to Use Divide and Conquer, Why double hashing required?, Where brute force concept can be applied?) (50 Hours).

(Step-2): You should have practical understanding of Data Structures e.g. (Practical use cases related to :when to use circular buffer , or when to use adjacently list or the combination of both or something else to solve the problem ).

https://www.youtube.com/watch?v=XKu_SEDAykw&list=PL6kXTIZonAlHC1_dnZfIXxZnljR8hRPrf


Theory
===============================================================
HTTP (at the protocol level)
Databases (indexes, query planning)
CDNs
Caching (LRU cache, memcached, redis)
Load balancers
Distributed worker systems

client-server
https://medium.com/@maneesha.wijesinghe1/what-happens-when-you-type-an-url-in-the-browser-and-press-enter-bb0aa2449c1a
https://www.geeksforgeeks.org/computer-network-arp-works/
https://www.geeksforgeeks.org/layers-osi-model/

Material For Coding
-------------------
https://www.hackerrank.com/domains/tutorials/cracking-the-coding-interview
https://leetcode.com/problemset/all/
https://www.byte-by-byte.com/coding-interview-questions/all/
https://medium.freecodecamp.org/demystifying-dynamic-programming-3efafb8d4296
https://www.topcoder.com/community/data-science/data-science-tutorials/dynamic-programming-from-novice-to-advanced/

http://javarevisited.blogspot.in/2015/12/30-microsoft-interview-questions-for-software-development-engineers.html


OS coding
https://stackoverflow.com/questions/43180/what-are-some-resources-for-getting-started-in-operating-system-development?rq=1