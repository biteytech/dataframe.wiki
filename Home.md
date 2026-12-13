Welcome to the dataframe wiki!

# Dataframe Release Notes
## Version 1.3.1 (2026-12-12)
* added built-in `GroupByReduction.count()` and `sumLong(String)`, which can aggregate in one pass
* reused full buffer chunks when growing variable-length columns and added `ensureByteCapacity(long)` to their builders
* fixed overlapping bulk buffer copies and enforced logical limits on absolute access
* fixed column equality and hash codes for Java lists, slices, and columns stored in different byte orders
* made binary memory mapping read-only and preserved file contents when reading sliced columns
* added typed JDBC `ResultSet.getObject` getters and SQL column type metadata
* preserved SQL aliases when caching query results and fixed JDBC round trips for instants, dates, and null blobs
* expanded regression coverage and ran shared JDBC integration tests on SQLite and H2
## Version 1.3.0 (2026-12-06)
* **requires Java 25 or higher**
* sped up sorting and grouping by string keys by caching decoded strings
* optimized compound buffer equality and bulk writes, boolean filtering, and hash join setup
* fixed normalized string builders to reject nulls when `NONNULL` is requested
* corrected JDBC cursor state for empty results and made `ResultSet.getRow()` return zero after the last row
* made JDBC getters throw `SQLException` for closed results and invalid column indexes or labels
* fixed reading non-ASCII normalized string dictionaries from version 1 binary files
* fixed source positions and error handling in bulk buffer copies
* expanded regression coverage for binary compatibility, buffer boundaries, joins, and grouping
* added an opt-in [JMH benchmark suite](https://github.com/biteytech/dataframe/blob/v1.3.0/dataframe/dataframe-benchmarks/README.md)
* updated test dependencies and Maven build plugins
## Version 1.2.12 (2026-12-05)
* fixed incorrect row matches when joining on sliced fixed ASCII, UUID, or instant keys
* fixed binary reads and memory mapping to reject truncated data
* fixed grouping of decimal keys with different scales
* fixed appending columns with different byte orders
* fixed reading fixed ASCII string widths from big-endian binary files
* fixed null padding in left joins when right-hand columns are sorted or distinct
* fixed sorting and grouping on keys that contain nulls
* preserved the distinction between empty strings and nulls in CSV round trips for normalized and fixed ASCII strings
* fixed backward cursor movement with `ResultSet.relative()`
## Version 1.2.11 (2023-06-18)
* added `DataFrame::joinLeft(DataFrame, String[], String[])`
## Version 1.2.10 (2023-05-27)
* bumped sqlite-jdbc to 3.41.2.2
## Version 1.2.9 (2022-12-31)
* added `DataFrameToStringOptions`
* added `DateColumn::of(int...)`
## Version 1.2.8
* added missing getters to `DataFrame` and `Row`
## Version 1.2.7
* added `FixedAsciiColumn`
* updated `InstantColumn` to support ~2^31 elements (previously limited to ~2^31 / 3)
## Version 1.2.6
* support for `NormalStringColumn` in `DataFrame::asResultSet`
## Version 1.2.5
* bug fixes for memory-mapped dataframes
## Version 1.2.4
* support for memory-mapped dataframes
* support for converting between Java records and `DataFrame`
## Version 1.2.3
* `NormalStringColumn` supports 65536 distinct values, up from 256
* performance micro-optimizations
## Version 1.2.2
* added `BlobColumn`
* reverted: optimized sorting of ASCII-only string columns
## Version 1.2.1
* improved support for `NormalStringColumn`
## Version 1.2.0
* **requires Java 17**
* fully support columns with up to ~2^31 elements
* `StringColumn` supports any amount of text data (previously limited to 2 GB)
* sealed `DataFrame` interface
* replaced Joda-Beans with Java records
## Version 1.1.7
* improved implementation of `StringColumn::normalize`
* optimized sorting of ASCII-only string columns
* updated `UuidColumn` to support ~2^31 elements (previously limited to ~2^30)
## Version 1.1.6
* added specialized `evaluate` method to primitive column types
* added specialized clean and filter methods to Byte/Short/FloatColumn
* updated `clean` and `filter` for NormalStringColumn
## Version 1.1.5
* fixed bug in `NonNullVarLenColumn::checkDistinct`
* added support for `DataFrame.asResultSet().getMetaData()`
## Version 1.1.4
* improved support for direct allocation mode (`-Dtech.bitey.allocateDirect=true`) by reducing large heap allocations
## Version 1.1.3
* proper handling of key column in select/dropColumns
## Version 1.1.2
* added Column::filter method
* performance improvements
## Version 1.1.1
* added Column::clean method
* support custom null value in CSV file parsing
* added `InstantColumn`
## Version 1.1.0
* JPMS and Maven modularization
## Version 1.0.0
* First publicized release.