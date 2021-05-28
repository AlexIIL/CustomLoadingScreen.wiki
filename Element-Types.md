Element Types, for 1.12.2:

# References

A few of the fields may be references rather than their actual objects.
These should be strings (such as "config/test/image_background") rather than their objects. CLS automatically modifies references in the following ways:

* If a reference doesn't start with a namespace then it uses "customloadingscreen" as it's default namespace instead of "minecraft".
* If a reference starts with "sample/", then it is changed to "&lt;namespace&gt;:sample/&lt;type&gt;/&lt;path&gt;.json"
* If a reference starts with "config/" then it loads from "&lt;minecraft-directory&gt;/config/customloadingscreen/&lt;type&gt;/&lt;path&gt;.json" rather than looking through resource packs.
    * If the reference is to a config then it's type is ommitted.
* Otherwise it will be changed to "&lt;namespace&gt;:&lt;type&gt;/&lt;path&gt;.json"

# Config

A json object, where all of these fields must be present:

* "renders": an array of RenderingPart (or references to them)
* "factories": an array of Factory (or references to them)
* "actions": An empty array. (Actions haven't been implemented yet).

Plus any of these optional fields:

* "parent": a string, pointing to a Config. Fields in the parent will be added before any fields in the existing array.
* "variables": An array of Variable
* "constants": An array of Constant
* "functions": an array of Function

# 

