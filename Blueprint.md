# Blueprint

## Summary

Currently, CephFS can migrate directories to balance metadata load. The policies for when, where, and how much to migrate a are hard coded into the metadata balancing module. Mantle is a programmable metadata balancer built into the MDS. The idea is to protect the mechanisms for balancing load (migration, replication, fragmentation) but stub out the balancing policies using Lua.

## Owners

- Michael Sevilla (mikesevilla3@gmail.com)
- Name
- Name

## Interested Parties

- Name (Affiliation)
- Name (Affiliation)
- Name (Affiliation)

## Current Status

Sits alongside the current implementation and it's enabled with a string in `ceph.conf`. There is a branch that has Mantle re-based on jewel called [cls-lua-mantle-jewel](https://github.com/michaelsevilla/ceph/tree/cls-lua-mantle-jewel).

## Detailed Description

There are 4 components:

1. add hooks into MDS: push back and forth by `pushnumber` into a dictionary
2. version of metadata balancer in MDSMap
3. MDS reads balancers from RADOS

## References

### Iterating Over Tables Returned by Lua

Iterating through tables returned by Lua is done through the stack. A dummy value is pushed onto the stack and the next iterator replaces the top of the stack with a (k, v) pair. After reading each value remove it but keep the key for the next call to `lua_next`. 

Reference: [[Stack Overflow](https://eliasdaler.wordpress.com/2016/02/16/using-lua-with-c-iterating-over-lua-tables/)]





## Notes

testing

What is disable

kernel client creates

Should this be structured like modules for dynamically loading classes? Before I did this because I didn't want Lua to be a dependency... but now that Sage pulled them in we don't have to do that anymore.

cmake or automake?