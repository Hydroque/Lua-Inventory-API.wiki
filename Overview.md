# Lua-Inventory-API Overview

## Terminology
The term **structure** refers to a function which creates a table managed by functions. Similar names are: Classes, structs, and objects. They will be used interchangeably.

## Package Organization
The main difference between the two packages are each are implemented with a certain design in mind. The _procedural_ package implements methods for each item and for each inventory, while _static_ offers functions to modify each item and inventory. While the latter has optimizations, the _procedural_ design can be seen in both packages in some structures.

## Dependency Relevance
Some classes are made specifically for RBX.Lua, in which use functions and methods from userdata that isn't in native to Lua 5.2. This project is based off 5.2 model. This is only a problem for instances of where **unpack()** and **table.unpack()** are used and in some cases with userdata, or tables, where a metatable would pop the # (len) metamethod.

## Test Class

This is an overview of how functions would be implemented. It tries to demonstrate one singular way to involve each function. The files are not commented and reliance on the wiki is suggested. The API is fairly simple though.

