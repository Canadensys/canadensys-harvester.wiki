# Move to public schema

Once we have the entire DwcA file loader into the buffer schema, we can move it to the publicly visible schema.

# What it is doing?

* Process GIS columns (in buffer schema)
* Delete previous records for the resource
* Move all the records of the resource
* Compute the unique values
* Record import event