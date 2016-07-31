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

### Pushing Aguments to Lua

Push arguments on a table rather than using a well-defined function signature. This lets the metric types grow and shrink without changing the API on the Lua side. This is in contrast to cls in the OSDs, which has well-defined input/output bufferlists.

For Mantle we'd like the API to grow and shrink as we explore which metrics matter. The downside of this approach is that the Lua side must be aware of what metrics the C++ side is exposing. But we figure that the Mantle developer will be in touch with MDS internals anyways.

### `lua_pcall` vs. `lua_call`

Here we use pcall instead of call because we want to handle (via ignoring) potential errors here. We do not want the error propogating up the call chain. The cls Lua class wants to handle the error itself because it must fail gracefully from error. For Mantle, we don't care if a Lua error crashes our balancer; we just won't use it and fall back to the default balancer.

Also, the performance improvement of using lua_call over lua_pcall would not be leveraged here because the balancer is invoked every 10 seconds (default). We'll take the pretty error handling features of pcall.

References: [Stack Overflow 1](http://stackoverflow.com/questions/16691486/how-to-decide-using-lua-call-or-lua-pcall) and [Stack Overflow 2](http://stackoverflow.com/questions/16642073/whats-the-difference-behind-normal-function-call-and-pcall)

### Iterating Over Tables Returned by Lua

Iterating through tables returned by Lua is done through the stack. A dummy value is pushed onto the stack and the next iterator replaces the top of the stack with a (k, v) pair. After reading each value remove it but keep the key for the next call to `lua_next`. 

Reference: [blog](https://eliasdaler.wordpress.com/2016/02/16/using-lua-with-c-iterating-over-lua-tables/)






## Notes

testing

What is disable

kernel client creates

Should this be structured like modules for dynamically loading classes? Before I did this because I didn't want Lua to be a dependency... but now that Sage pulled them in we don't have to do that anymore.

cmake or automake?