Here is a list of assumptions made for the current canadensys-haverster implementation.

* The targeted database follows the [canadensys-data-access schemas](https://github.com/Canadensys/canadensys-data-access/tree/master/script/occurrence).
* The ID value from the imported DwcA is unique within the file.
* Each resource imported is uniquely identified (currently by the `sourcefileid` field).