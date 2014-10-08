Kickstart reference
-------------------

```sh
clearpart --all --initlabel --drives=vda,vdb

part swap1 --size=500 --label=swap1 --fstype=swap --ondisk=vda
part swap2 --size=500 --label=swap2 --fstype=swap --ondisk=vdb

part raid.1 --grow --ondisk=vda
part raid.2 --grow --ondisk=vdb

raid / --level=1 --device=md0 --fstype=ext4 --label=root raid.1 raid.2
```

Nix version
-----------

```nix
{
  storage = {
    partition.raid1.grow = true;
    partition.raid1.isPartOf = [ "disk.vda" ];
    partition.raid1.after = [ "partition.swap1" ]; # ¹

    partition.raid2.grow = true;
    partition.raid2.isPartOf = [ "disk.vdb" ];
    partition.raid2.after = [ "partition.swap2" ]; # ¹

    partition.swap1.type = "partition";
    partition.swap1.size = "500M";
    partition.swap1.isPartOf = [ "disk.vda" ];

    partition.swap2.type = "partition";
    partition.swap2.size = "500M";
    partition.swap2.isPartOf = [ "disk.vdb" ];

    mdraid.root.level = 1;
    mdraid.root.isPartOf = [ "partition.raid1" "partition.raid2" ];

    disk.vda.clear = true;
    disk.vda.initlabel = true;

    disk.vdb.clear = true;
    disk.vdb.initlabel = true;
  };

  fileSystems."/" = {
    label = "root";
    fsType = "ext4";
    storage = "mdraid.root";
  };

  swapDevices = [
    { label = "swap1"; storage = "partition.swap1"; }
    { label = "swap2"; storage = "partition.swap2"; }
  ];
}
```

  1. *Note that the `after` attribute isn't needed in this case and only for illustration purposes, because by default partitions are ordered by size so on almost all systems, `swap1`/`swap2` will be the first partitions on the disks.*