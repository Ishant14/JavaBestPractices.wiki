### Significance of SerialVersionUID in Serialization Process

The SerialVersionUID is very important field for a serializable class and you should always define it. If you don't define then JVM will calculate this value by reading structure of class e.g. number of instance variable, their types etc. This means, next time you add another instance variable or you rmeove old one, you risk of getting a different SerialVersionUID and if that happens you won't be able to restore object saved by previous version of your program.

This has actually happend to us when one of the developer accidently removed the SerialVersionUID from one of the user preferences class and when user download and run the new version of our Java application, his preferences was all gone. He was a trader and for them their preferences means a lot, it was hard time to console and pacify him before we reverted back his GUI to previous version and restored his preferences. I am sure, you would never want to upset your clients and user.

### Few Important points regarding serialization 👍 

1)The value of static variable is not persisted during Serialization.

2)Thetransient variables are not persisted as well.

3)Any NonSerializable field, which is not static or transient will break Serialization process by throwing 
ava.io.NotSerializableException.

4)The constructor of serializable class is not called during Serialization.

### Refer below links for information and questions 💯 

1)http://javarevisited.blogspot.in/2011/04/top-10-java-serialization-interview.html
2)https://www.mkyong.com/java-best-practices/understand-the-serialversionuid/

