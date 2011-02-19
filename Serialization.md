# Overview
Since one of Tahrir's goals is to use as little bandwidth as possible, it is important that it have an efficient data representation.  [Google Gson](http://code.google.com/p/google-gson/) is a wonderfully easy-to-use serialization tool that converts ordinary Java objects to JSON, and back again.  Unfortunately for us, JSON is not especially space efficient, even when compressed.

So, we decided to implement something similar that can take Java objects and serialize them in an extremely efficient way to raw bytes.  Here are a few examples of how it compared to the stock serialization (both without any additional compression), taken from the unit tests:

    Primitive types serialized to 63 bytes, compared to 142 bytes for stock serialization.
    Collections types serialized to 53 bytes, compared to 379 bytes for stock serialization.
    Object types serialized to 14 bytes, compared to 280 bytes for stock serialization.

As you can see, Tahrir serialization achieves anything from a 2X to a 20X improvement over stock Java serialization!

# Limitations

As with Google Gson, Tahrir serialization must place some restrictions on what can be serialized.  In particular, Tahrir cannot serialize objects that contain circular references, in fact that will result in a stack overflow.  Also, Tahrir cannot serialize classes with generic types, unless they are explicitly supported (as with any subclass of Map and Collection), or you register a new [TahrirSerializer](https://github.com/sanity/tahrir/blob/master/src/main/java/tahrir/io/serialization/TahrirSerializer.java) for them.

# Simple usage example

See the [Serialization unit tests](https://github.com/sanity/tahrir/tree/master/src/test/java/tahrir/io/serialization) for some examples of how to use Tahrir serialization.

# Source
The source code for Tahrir's serialization package can be found [here](https://github.com/sanity/tahrir/tree/master/src/main/java/tahrir/io/serialization).  You'll find that it is very self-contained, we may break this out into its own separate project at some point in the future.
