The following explains how you can create your own Guis with Honey.

However, for this to work, the user must use the Honey Mod,otherwhise this feature does not work. If you want to make sure everyone uses Honey, [enable the Force Honey option in Settings](https://github.com/TheWebcode/Honey/wiki/This-page-was-not-found-:\()

First you have to design your own screen. Create a new Java class for this. We call our screen ExampleScreen:

```java
public class ExampleScreen {
}
```

This class must implement the HScreen interface, and thus also includes these 3 methods:

```java
public class ExampleScreen implements HScreen {
    @Override
    public List<HWidget> getWidgets() {
        return null;
    }

    @Override
    public int sizeX() {
        return 0;
    }

    @Override
    public int sizeY() {
        return 0;
    }
}
```

`Size X` and `Size Y` are pretty self-explanatory. Here you can set the size of your gui. Here we create a gui with the size of `240x90`.

```java
public class ExampleScreen implements HScreen {
    @Override
    public List<HWidget> getWidgets() {
        return null;
    }

    @Override
    public int sizeX() {
        return 240;
    }

    @Override
    public int sizeY() {
        return 90;
    }
}
```

`getWidgets()` is an ArrayList that returns all widgets in the gui. We'll add a button and some text here. However, there are also other widgets, you can find a [description for each here](https://github.com/TheWebcode/Honey/wiki/This-page-was-not-found-:\()

```java
    @Override
    public List<HWidget> getWidgets() {
        return Arrays.asList(
                new HLabel("Example Screen", 4, 0, 4, 1),
                new HButton("Close", "gui_button_close", 1, 4, 8, 2)
        );
    }
```

With that, our gui is finished. We can now open it with the HoneyScreenS2CPacket. We use an extra method for this as an example.
First we create the `Packet`, then we set the screen to open.

```java
    public void openGui(){
        HoneyScreenS2CPacket packet = new HoneyScreenS2CPacket();
        packet.setScreen(new ExampleScreen());
    }
```

In order for the packet to arrive where it is supposed to arrive, we still have to make a few changes:

```java
    public void openGui(){
        HoneyScreenS2CPacket packet = new HoneyScreenS2CPacket();
        packet.setScreen(new ExampleScreen());
        packet.setSenderUUID(HoneyUUID.SERVER);
        packet.setReceiverUUID(HoneyUUID.ALL_PLAYERS);
    }
```

Now we send the package with the following line of code:

```java
        HoneyPacketServer.sendPacket(packet);
```

To learn more about how packets work and how to send them correctly, [click here](https://github.com/TheWebcode/Honey/wiki/This-page-was-not-found-:\()
