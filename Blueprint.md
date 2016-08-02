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

## Implementation Details

### Expose Metrics to Lua Balancer

Push arguments on a table rather than using a well-defined function signature. This lets the metric types grow and shrink without changing the API on the Lua side. This is in contrast to cls in the OSDs, which has well-defined input/output bufferlists.

For Mantle we'd like the API to grow and shrink as we explore which metrics matter. The downside of this approach is that the Lua side must be aware of what metrics the C++ side is exposing. But we figure that the Mantle developer will be in touch with MDS internals anyways.

On the Lua side, we expose the metrics as a table inside a table. The Lua code can index into this table to get any metric. Pushing 


### Compile/Execute the Balancer

Here we use pcall instead of call because we want to handle (via ignoring) potential errors here. We do not want the error propogating up the call chain. The cls Lua class wants to handle the error itself because it must fail gracefully from error. For Mantle, we don't care if a Lua error crashes our balancer; we just won't use it and fall back to the default balancer.

Also, the performance improvement of using lua_call over lua_pcall would not be leveraged here because the balancer is invoked every 10 seconds (default). We'll take the pretty error handling features of pcall.

References: [Stack Overflow 1](http://stackoverflow.com/questions/16691486/how-to-decide-using-lua-call-or-lua-pcall) and [Stack Overflow 2](http://stackoverflow.com/questions/16642073/whats-the-difference-behind-normal-function-call-and-pcall)

### Parsing Lua Response

We force the Lua policy engine to return an array of values, corresponding to the amount of load to send to each MDS. We do not allow the MDS to return a table of MDSs and metrics because we want the decision to be completely made on the on Lua side.

Iterating through tables returned by Lua is done through the stack. A dummy value is pushed onto the stack and the next iterator replaces the top of the stack with a (k, v) pair. After reading each value remove it but keep the key for the next call to `lua_next`. 

Reference: [blog](https://eliasdaler.wordpress.com/2016/02/16/using-lua-with-c-iterating-over-lua-tables/)

### Debugging

Logging in a Lua policy will appear in the MDS log (`/var/log/mds.a.log`). The syntax is the same as the cls logging interface:

```bash
BAL_LOG(0, "this is a log message")
```

It is implemented by passing a function that wraps the `dout` logging framework (`dout_wrapper`) to Lua with the `lua_register()` primitive. The Lua code is actually calling the `dout` function in C++.

References: [blog](http://gamedevgeek.com/tutorials/calling-c-functions-from-lua/), [StackOverflow](call c++ function from lua)

### Testing
./vstart -n -l

./ceph mds set allow_multimds true --yes-i-really-mean-it; ./ceph mds set max_mds 5; for i in a b c; do ./ceph --admin-daemon out/mds.$i.asok config set debug_ms 0; ./ceph --admin-daemon out/mds.$i.asok config set debug_mds_balancer 20; done

## Notes

testing

What is disable

kernel client creates

Should this be structured like modules for dynamically loading classes? Before I did this because I didn't want Lua to be a dependency... but now that Sage pulled them in we don't have to do that anymore.

cmake or automake?

### TODO: write guide for adding metrics