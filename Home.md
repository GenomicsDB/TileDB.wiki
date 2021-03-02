TileDB is a new system for efficient management of scientific data, i.e., of massive quantities of data that are naturally represented by **multi-dimensional arrays**. TileDB is written in C++ for Ubuntu Linux, CentOS Linux and Mac OS X, and open-sourced under the [MIT license][mit-license]. The current release focuses on the TileDB storage manager module exposed as a C API library, which makes it easy for programmers to write applications for diverse, complex, parallel, scientific data analytics. 

Visit the [TileDB paper][tiledb-paper]
as well as [TileDB tutorials][tiledb-tutorials] to read the detailed documentation on the internal TileDB mechanics and the usage of the C API library.

Building `TileDB` itself is pretty simple. Checkout [Building TileDB](https://github.com/OmicsDataAutomation/TileDB/wiki/Building-TileDB) for more details.

```
git clone https://github.com/OmicsDataAutomation/TileDB.git
cd TileDB
mkdir build
cd build
cmake ..
make -j4
```

[mit-license]: https://github.com/Intel-HLS/TileDB/blob/master/LICENSE
[tiledb-paper]: https://people.csail.mit.edu/stavrosp/papers/vldb2017/VLDB17_TileDB.pdf 
[tiledb-tutorials]: https://github.com/OmicsDataAutomation/TileDB/wiki/TileDB-Tutorials
