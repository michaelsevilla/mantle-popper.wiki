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

testing

What is disable

kernel client creates

Should this be structured like modules for dynamically loading classes? Before I did this because I didn't want Lua to be a dependency... but now that Sage pulled them in we don't have to do that anymore.

TRY: (1) get CPP flags added to -I of Dencoder (2) figure out how other libraries are added to dencoder (3) add Lua headers to global variables (4) use variables to print out what the headers are

```
  CXX      mds/libmds_la-MDSDaemon.lo
  CXX      mds/libmds_la-MDSRank.lo
  CXX      mds/libmds_la-Server.lo
  CXX      mds/libmds_la-MDCache.lo
  CXX      mds/libmds_la-Migrator.lo
  CXX      mds/libmds_la-MDBalancer.lo
  CXXLD    libmds.la
  CXX      mds/ceph_dencoder-MDSDaemon.o
  CXX      mds/ceph_dencoder-MDSRank.o
  CXX      mds/ceph_dencoder-Server.o
  CXX      mds/ceph_dencoder-MDCache.o
  CXX      mds/ceph_dencoder-Migrator.o
  CXX      mds/ceph_dencoder-MDBalancer.o
mds/MDBalancer.cc:35:19: fatal error: lua.hpp: No such file or directory
 #include <lua.hpp>
                   ^
compilation terminated.
make[2]: *** [mds/ceph_dencoder-MDBalancer.o] Error 1
make[2]: Leaving directory `/ceph/src'
make[1]: *** [all-recursive] Error 1
make[1]: Leaving directory `/ceph/src'
make: *** [all] Error 2
```

Need to find out how dencoder is called from the higher levels -- how do you pass in -I?

