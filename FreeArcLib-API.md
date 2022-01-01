Two API sets:
* fast API: low-level C++ API, usually consumed by static linking with freearc library
* stable API: flexible parameters via ProtoBuf, may be consumed from DLL and other languages

Stable API is a thin layer over the fast API, marshaling arguments and results between ProtoBuf messages and C structs or multiple function arguments. Semi-automatically derived from the fast API.


Managing a database:
* db = Create() - create an empty database.
* Clear(db) - reset the database to an empty state.
* Close(db) - free memory occupied by the database.

Adding files to an archive:
* Scan(db, scan_settings) - scan disk according to the settings, adding found files to the database
* Sort(db, sort_criteria) - sort files in the database
* Add(db, compression_settings) - create an archive from the files in the database

Extracting files from an archive:
* ReadDir(db, readdir_settings) - read the archive directory, adding these files to the database
* Size(db) - return number of files in the database
* List(db, range) - list files in the given range
* Extract(db, extraction_settings) - extract files listed in the database from the archive

