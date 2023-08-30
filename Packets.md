## Creating a Packet

Creating a packet is pretty easy. To do this, we first create an `ExamplePacket` class that extends the `HoneyPacket` class:

```java
public class ExamplePacket extends HoneyPacket {
    @Override
    public void read(PacketBuffer buffer) {
  
    }

    @Override
    public void write(PacketBuffer buffer) {

    }
}
```

You now have to implement the two methods `read()` and `write()`. We'll explain what they do later. Now let's add some data to our package

## Add data

In our example, our packet should transmit a number and a string. For this we first create two attributes as well as a getter and a constructor with the attributes:

```java
public class ExamplePacket extends HoneyPacket {
    private String aString;
    private int aNumber;

    public ExamplePacket(String aString, int aNumber) {
        this.aString = aString;
        this.aNumber = aNumber;
    }

    public int getaNumber() {
        return aNumber;
    }

    public String getaString() {
        return aString;
    }

    @Override
    public void read(PacketBuffer buffer) {

    }

    @Override
    public void write(PacketBuffer buffer) {

    }
}
```

That was quite a lot, but we can't send the package like that yet. In order to understand more precisely how the packet must be structured, you have to understand how Honey Packets work. When a packet arrives at the client, it first creates an object of it without any attributes. That's why we also have to **add an empty constructor, i.e. without parameters. This is important, otherwise our packet will not work in the end!**

```java
public class ExamplePacket extends HoneyPacket {
    private String aString;
    private int aNumber;

    //This Constructor is very important!!!
    public ExamplePacket() {}

    public ExamplePacket(String aString, int aNumber) {
        this.aString = aString;
        this.aNumber = aNumber;
    }

    public int getaNumber() {
        return aNumber;
    }

    public String getaString() {
        return aString;
    }

    @Override
    public void read(PacketBuffer buffer) {

    }

    @Override
    public void write(PacketBuffer buffer) {

    }
}
```

Alright, so the client creates an object via the empty constructor. But then our attributes are still null...right! This is where the read() and write() methods come into play. The client creates an "empty packet", and then calls the read() method to assign a value to attributes. This means that we can take the value of `aString` and `aNumber` from the `buffer` of the `read()` method, and assign it to them:

```java
@Override
    public void read(PacketBuffer buffer) {
        //Reading a String from the buffer
        int length = buffer.readInt();
        byte[] stringBytes = new byte[length];
        buffer.readBytes(stringBytes);
        String stringFromTheBuffer = new String(stringBytes, StandardCharsets.UTF_8);

        //Reading the number from the buffer
        int numberFromTheBuffer = buffer.readInt();

        //Assigning them to the attributes
        this.aString = stringFromTheBuffer;
        this.aNumber = numberFromTheBuffer;
    }
```

With this we have finished the read() method. But to be able to read something from the buffer, we have to write it to it first. This is done by the server in the write() method. However, it is important that the client reads in the same order as the server wrote. That is, if the server first writes a number, then a long, then a string, and then another number, the client must read this in exactly the same order, and not in any other arbitrary order. Here is an example:

**This is possible:**


| Server writes | Client reads |
| :-------------: | :------------: |
|      int      |     int     |
|      int      |     int     |
|    String    |    String    |
|     long     |     long     |
|      int      |     int     |
|    String    |    String    |

**This is not possible:**


| Server writes | Client reads |
| :-------------: | :------------: |
|      int      |    String    |
|      int      |     int     |
|    String    |     int     |
|     long     |     int     |
|      int      |     long     |
|    String    |    String    |

**Server and client must read and write in the same order!**


### Excursus: writing a string to a buffer

Since you cannot write a string directly to a buffer, you convert it to bytes. Then you first write the length of the bytes to the buffer, then the bytes themselves. This looks like this:

```java
byte[] bytes = aString.getBytes(StandardCharsets.UTF_8);
        buffer.writeInt(bytes.length);
        buffer.writeBytes(bytes);
```

Reading works the same way. Here you first read the length of the bytes, then create a byte[] with this size, and then write the bytes. From this byte[] you can then create a string. This looks like this:


```java
int length = buffer.readInt();
        byte[] stringBytes = new byte[length];
        buffer.readBytes(stringBytes);
        String stringFromTheBuffer = new String(stringBytes, StandardCharsets.UTF_8);
```

What does the `write()` method in our package look like now? We first write a string, then an int to the buffer:

```java
@Override
    public void write(PacketBuffer buffer) {
        byte[] bytes = aString.getBytes(StandardCharsets.UTF_8);
        buffer.writeInt(bytes.length);
        buffer.writeBytes(bytes);

        buffer.writeInt(aNumber);
    }
```

This completes our packet class. Now we can create a package.


## Creating a Packet


Now we create an Example Packet. We can do this easily using our previously written constructor:

```java
        ExamplePacket packet = new ExamplePacket("hello!", 1);

```

Our package is almost ready to be sent, but before that we need to define where it comes from and where it should go. Since it comes from the server, we use HoneyUUID.Server.


```java
        ExamplePacket packet = new ExamplePacket("hello!", 1);
        packet.setSenderUUID(HoneyUUID.SERVER);

```

As a target we can either specify the UUID of a specific player, or simply HoneyUUID.ALL_PLAYERS. This way every player will receive the packet.

```java
        ExamplePacket packet = new ExamplePacket("hello!", 1);
        packet.setSenderUUID(HoneyUUID.SERVER);
        packet.setReceiverUUID(HoneyUUID.ALL_PLAYERS);

```

Now we send the packet with the following line of code:

```java
        HoneyPacketServer.sendPacket(packet);

```
