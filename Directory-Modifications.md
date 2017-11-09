# Directory Modifications

Certain attributes should not be considered modifiable when adding / updating an entry. Marking a property as StoreGenerated or ReadOnly when mapping solves this problem. Each directory may have its own set of read only / store generated attributes, but the common name of the entry should always be marked as Read Only. This attribute is part of the distinguished name so changing it requires a separate command. See Move Entry and Rename Entry.

- Add 
- Update 
- Delete 
- Rename Entry 
- Move Entry 
- Add Attribute 
- Delete Attribute 
- Event Listeners