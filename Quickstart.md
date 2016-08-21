# Quickstart

## Mantle with `vstart.sh`

1. Start Ceph:

    ```bash
    ./vstart.sh -n -l
    ```

2. Put the balancer into RADOS:

    ```bash
    ./rados put --pool=cephfs_metadata_a test.lua mds/balancers/test.lua  
    ```

3. Activate multiple active MDSs:

    ```bash
    ./ceph mds set allow_multimds true --yes-i-really-mean-it;
    ./ceph mds set max_mds 5;
    for i in a b c; do 
      ./ceph --admin-daemon out/mds.$i.asok config set debug_ms 0;
     ./ceph --admin-daemon out/mds.$i.asok config set debug_mds_balancer 2;
    done
    ```

4. Activate Mantle:

    ```bash
    ./ceph mds set balancer test.lua
    ```

5. Mount CephFS:

     ```bash
     ./ceph 
     ```