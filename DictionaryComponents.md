#Introduction

This section contains utility components for using with NSDictionary class.

#Details
Components in this section include:

 * OxICDictionaryConverter, which reads properties from an object and copies it recursively into dictionaries. It relies on class wrapper in order to acces and enumerate properties. The only restriction is that the object can't contain cyclic references.
 * OxICDictionaryProxy, which allows accessing a dictionary through standar "setter/getter" methods in a protocol/class.

Both components have a boolean property:

 * capitalizeFields: Converts first letter in field names to uppercase. This property can be helpful if your data uses Pascal case convention (for example, data coming from a .NET service).