# Static Calls Overview

The _static class_ package uniquely uses functions which modifies the two data structures: _Item_ and _Inventory_. While retaining all functionality, this package reduces the amount of new functions created during object instantiation. While you have to require two modules per module, the flow is smooth in that everything is uniform.

## Test Class

This is an overview of how functions would be implemented. It tries to demonstrate one singular way to involve each function. The files are not commented and reliance on the wiki is suggested.

## Util Classes

The purpose of these classes were to group functions which modify their prefix names. For example, _InventoryUtil_ modifies objects instantiated from **InventoryFactory.instance():Finalize()**. Doing so, a lot of identical functions can be avoided being made. For example, making a 100x100 inventory would yield _100 * 100 * Function_Count_, along with the data.

### Inventory Util

_Inventory_ **Add1D** - Inserts an item into an Inventory made in such fashion as **InventoryFactory.instance():as1D():Finalize()**. Arguments: _inventory_, _inp_ut_ item. Returns passed _inventory_.

_Void_ **Fill1D** - Takes the item _contents_, clones it, and places it into every slot in the 1D _inventory_. If contents is a table, the existing table will be replaced. The size and length of _inventory_ is updated. Arguments: _inventory_, _contents_. Returns: void.

_Void_ **Fill2D** - Like Fill2D, but for each row, each column is filled with _contents_, being _contents_ is an item. If _contents_ is a 2D table, the existing table will be replaced. The size and length of _inventory_ is updated. Arugments _inventory_, _contents_. Returns: void.

_Table_ **Empty** - Replaces the old table reference by setting the _Contents_ of _inventory_ to a new table. Argmuents: _inventory_. Returns: The old, dereferenced from **_inventory_.Contents** table.

