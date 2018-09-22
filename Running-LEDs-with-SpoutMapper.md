First, you must have a TSV file that contains the positions of all your LEDs, in order the data connections are wired (the map file). You can generate this file with [cymapper](https://github.com/tgreiser/cymapper) for example.

Open or create a copy of [SpoutMapper](https://github.com/CymaSpace/AudioluxProcessing/tree/master/SpoutMapper) that corresponds to the number of pixels you want to run. The naming convention is SpoutMapper720 runs 720 pixels.

```
# The spout sender name can be customized
String spoutName = "led";
# Put your map file in .../Processing/AudioluxProcessing/<Your Spout Mapper>/data, and enter the name here
String filename = "roof-right.tsv";
# Connect your teensy via USB and set the COM port here
String comPort = "COM6";
# Enter the pixel count
int pixelCount = 450;

...
# Make sure the size of the processing window matches the size of your Spout content
size(1280, 720, P2D);
```

Run SpoutMapper and start your Spout stream sending on channel 'led'. Your LEDs should respond.