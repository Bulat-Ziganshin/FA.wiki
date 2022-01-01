Two API sets:
* Fast API: the actual C++ implementation, employing multiple function parameters, C structs, and C++ exceptions
* Stable API: a thin layer over the fast API, marshaling most arguments/results/exceptions in ProtoBuf messages

Fast API isn't intended to be consumed directly, except for reaching maximum speed in some cases (custom filters, custom sort order, listing files). Instead, Stable API provides a stable, language-agnostic API that can be consumed by static or dynamic linking. It semi-automatically maps to the Stable API.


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

