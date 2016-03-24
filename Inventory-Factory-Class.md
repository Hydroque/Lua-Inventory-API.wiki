# Inventory Factory Class Overview

The goal for _Inventory Factory_ is to addition on subsets of data. This allows _Inventories_ to be created without having unnecessary data, especially when the _data_ is saved. This is where _Static Calls_ package trumps _Procedural_ package. The _Static Class_ package owns methods which enable factors of an _Inventory_. However, in procedural, for each _Inventory_, new functions are created time and time again.

You will need an instance to be created, which contains a bunch of functions which define how the final product will turn out, using _finalize_.

## Item Factory API

_Instance_ **instance** - Arguments: none. Creates one empty _Instance_. Returns: created _Instance_.

## Instance API

_InventoryFactory_ **as1D** - Arguments: _dimx_. Enables the Inventory to support only 1D array of items. It's length is capped to _dimx_. Returns: self.

_InventoryFactory_ **as2D** - Argument: _dimx_, _dimy_. Enables the Inventory to support only 2D array of items. It's length is capped to _dimx_ and width is capped to _dimy_.

_Inventory_ **finalize** - Arguments: none. Loads in the data gathered. Returns: The _Inventory_ crafted.
