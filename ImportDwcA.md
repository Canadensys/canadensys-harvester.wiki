# Import Darwin Core Archive into buffer space
-draft-

This step allows to import the content of a Darwin Core Archive into the buffer schema. The usage of a buffer schema ensure data integrity on the public portion of the portal during the import process.

# What it is doing?
The order may differ depending on the setup
* Read DwcA (locally or remotely)
* Read Eml file (to extract contact information)
* Read Dwc file line
* Process data line
* Insert processed data line
* Insert raw data line
* Insert contact information