<a name="organization"/>

# Organization

The code is organized into the following directories:
* `core`<br>
  The files for the core TileDB storage manager.
* `examples`<br> 
  The tutorial examples from the [TileDB website][tiledb-website]
* `test`<br>
  Google tests for TileDB
* `doc`<br>
  Contains the Doxygen configuration files.

If you wish to dive into the implementation details of TileDB, we recommend the following steps:
* **Step 1 - Learn the TileDB internal mechanics**<br>
  Visit the [TileDB tutorials][tiledb-tutorials] and read the TileDB Mechanics 101 tutorial.
* **Step 2 - Run all the TileDB examples**<br>
  Visit the [TileDB tutorials][tiledb-tutorials], read the TileDB C API tutorial, and run all the examples locally. Also try to study the code of the examples.
* **Step 3 - Learn the C API code**<br>
  Read through files `core/include/c_api/constants.h`, `core/include/c_api/c_api.h` and `core/src/c_api/c_api.cc`
* **Step 4 - Dive deeper into the rest of the classes**<br>
  For each C API function, follow the code and read through the rest of the files in `core/include` and `core/src`

<a name="documentation"/>

# Documentation

All the header files in `core/include` are fairly documented with Doxygen. Simply run:

    make doc

in your build directory and open `doxygen/html/index.html` in your browser. You can navigate from there to all the TileDB header files.

<a name="testing"/>

# Testing

We have set up the [Google Test][google-test] infrastructure for code testing for TileDB. All the tests are in directory `test`. We will be constantly augmenting our tests in the future releases. To run the tests, follow the instructions of the [Building TileDB][build-TileDB] section.

[tiledb-website]: https://web.archive.org/web/20180107202521/http://istc-bigdata.org:80/tiledb/ 
[tiledb-tutorials]: https://web.archive.org/web/20171230150211/http://istc-bigdata.org:80/tiledb/tutorials/index.html
[build-TileDB]: https://github.com/OmicsDataAutomation/TileDB/wiki/Building-TileDB
[google-test]: https://github.com/google/googletest