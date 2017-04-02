### What is Generics in Java ? What are advantages of using Generics?

Generic in Java is added to provide compile time type-safety of code and removing risk of ClassCastException at runtime which was quite frequent error in Java code, for those who doesn’t know what is type-safety at compile time, it’s just a check by compiler that correct Type is used in correct place and there should not be any ClassCastException.

### How Generics works in Java ? What is type erasure ?

Generics in Java was added to provide type-checking at compile time and it has no use at run time, so java compiler uses type erasure feature to remove all the generics type checking code in byte code and insert type-casting if necessary. Type erasure ensures that no new classes are created for parameterized types; consequently, generics incur no runtime overhead.

For example if we have a generic class like below;

public class Test\<T extends Comparable\<T\> {

    private T data;
    private Test\<T\> next;

    public Test(T d, Test\<T\> n) {
        this.data = d;
        this.next = n;
    }

    public T getData() { return this.data; }}

The Java compiler replaces the bounded type parameter T with the first bound interface, Comparable, as below code:

public class Test {

    private Comparable data;
    private Test next;

    public Node(Comparable d, Test n) {
        this.data = d;
        this.next = n;
    }

    public Comparable getData() { return data; }}

### What is the difference between the raw type List and the parameterized type List\<Object\>? 
        
       List rawlist;
        List<Object> objectList;
        
        List<String> stringList = new ArrayList<String>();
        stringList.add("ishant");
        stringList.add("gaurav");
        
        rawlist=stringList;
        objectList=stringList; //it is illegal , compile time error
        

### Difference between List and List\<?\> ?

List : it is a list of anytype , so you can add object to it.
List\<?\> :it is a list of unknown type, so you can not add any arbitary object as element to it.

List : Since it is a list of anytype , so you can assign type of list to it.
List\<?\>: Since it is a list of unknwon type, so you assign any list to it.

### Difference between List\<?\> and List\<Object\> ?

List<?> : List is of unknown type,so you can assign type of list to it.
List<Object> : List is of unknown type, so you can assign only List<Object> to it not any other type. Sometime people think since String is also an object or a subclass of Object class So we can List<String> to List<Object> which is actually not allowed in Java.

Java actually support subtyping between List type not just type for example. you can do the below 👍 

List<Object> list;
        ArrayList<Object> arrayList = new ArrayList();
        arrayList.add(new Object());

        LinkedList<Object> linkedList = new LinkedList<Object>();
        linkedList.add(new Object());

        list=arrayList;
        list=linkedList;

        ArrayList<String> arrayList1 = new ArrayList<String>();
        arrayList1.add("ishant");

        list=arrayList1; // it is illegal, Sicne does not support subytpe at type leve;


### How to create Generic class . write code for that ?

See in code section.
