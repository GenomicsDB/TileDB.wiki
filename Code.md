<a name="organization"/>

# Organization

The code is organized into the following directories:
* `core`<br>
  The files for the core TileDB storage manager.
* `examples`<br> 
  The tutorial examples. See [TileDB examples][tiledb-examples] to get a good idea on using TileDB.
* `test`<br>
  C++ unit tests for TileDB using [catch2](https://github.com/catchorg/Catch2)
* `doc`<br>
  Contains the Doxygen configuration files.

If you wish to dive into the implementation details of TileDB, we recommend the following steps:
* **Step 1 - Learn the TileDB internal mechanics**<br>
  Visit [TileDB Mechanics][tiledb-mechanics] and read the TileDB Mechanics 101 tutorial.
* **Step 2 - Learn the C API code**<br>
  Visit [TileDB API][tiledb-c-api] and read through files `core/include/c_api/constants.h`, `core/include/c_api/c_api.h` and `core/src/c_api/c_api.cc`. If support for additional compression algorithms is needed, also read through `core/include/codec/codec.h` and `core/src/codec/coded.cc`. Visit
* **Step 3 - Run all the TileDB examples**<br>
  Visit the [TileDB Examples][tiledb-examples], read the TileDB C API tutorial, and run all the examples locally. Also try to study the code of the examples.
 **Step 4 - Dive deeper into the rest of the classes**<br>
  For each C API function, follow the code and read through the rest of the files in `core/include` and `core/src`

<a name="documentation"/>

# Documentation

All the header files in `core/include` are fairly documented with Doxygen. Simply run:

    make doc

in your build directory and open `doxygen/html/index.html` in your browser. You can navigate from there to all the TileDB header files.

<a name="testing"/>

# Testing

Running `make tests` should run a subset of examples - see `examples/run_examples.sh` and
all the C++ unit tests using [Catch2](https://github.com/catchorg/Catch2)

    make tests

[tiledb-mechanics]: https://github.com/OmicsDataAutomation/TileDB/wiki/TileDB-Mechanics.md#tiledb-mechanics
[tiledb-mechanics]: https://github.com/OmicsDataAutomation/TileDB/wiki/TileDB-Mechanics.md#tiledb-c-api
[tiledb-examples]: https://github.com/OmicsDataAutomation/TileDB/wiki/TileDB-Tutorials.md#tiledb-examples
[build-TileDB]: https://github.com/OmicsDataAutomation/TileDB/wiki/Building-TileDB