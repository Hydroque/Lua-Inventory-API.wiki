# Item Factory Class Overview

The goal for _Item Factory_ is to addition on subsets of data. This allows _Item_ to be created without having unnecessary data, especially when the _data_ is saved per _Item_. This is where _Static Calls_ package trumps _Procedural_ package. The _Static Class_ package owns methods which enable factors of an _Item_. However, in procedural, for each _Item_, new functions are created time and time again. 100x100 inventory would contain, for example, **100 * 100 * Function_Count**. This is not such a problem in 1D _Inventory_ structures.

You will need an instance to be created, which contains a bunch of functions which define how the final product will turn out, using _finalize_.

## Item Factory API 

_Instance_ **instance** - Arguments: none. Creates one empty _Instance_. Returns: created _Instance_.

## Instance API

_ItemFactory_ **withCall** - Arguments: _func_. Enables the _Item_ to have a function. Specified _function_ is the set function. Returns: self.

_ItemFactory_ **withStack** - Arguments: _stack_, _max_. Enables the _Item_ to be stackable. Specified _stack_ is the current number of items. _max_ is the limit the stack and rise to. _max_ is useful to set to one when you want an unlimited stack. Returns: self.

_ItemFactory_ **withMetadata** - Arguments: _data_. Enables the _Item_ to have data stored. Specified _metadata_ is the data set to the item. It should be a table. Userdata doesn't work with some of the API. Returns: self.

_Item_ **finalize** - Arguments: _id_. Each _Item_ has an id number or string allocated to reference what it is. Enables the _Item_ to have _id_ as id. Loads in the data gathered. Returns: The _Item_ crafted.

