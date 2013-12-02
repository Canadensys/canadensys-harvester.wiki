Here is a list of assumptions made for the current canadensys-haverster implementation.

* The targeted database follows the [canadensys-data-access schema](https://github.com/Canadensys/canadensys-data-access/tree/master/script/occurrence).
* ID values in the imported DwC-A are unique within the file.
* Each imported resource is uniquely identified (currently by the `sourcefileid` field).