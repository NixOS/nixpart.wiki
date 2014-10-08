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
    partition.raid1.isPartOf = [ "vda.disk" ];
    partition.raid1.after = [ "swap1.partition" ];

    partition.raid2.grow = true;
    partition.raid2.isPartOf = [ "vdb.disk" ];
    partition.raid2.after = [ "swap2.partition" ];

    partition.swap1.type = "partition";
    partition.swap1.size = "500M";
    partition.swap1.isPartOf = [ "vda.disk" ];

    partition.swap2.type = "partition";
    partition.swap2.size = "500M";
    partition.swap2.isPartOf = [ "vdb.disk" ];

    mdraid.root.level = 1;
    mdraid.root.isPartOf = [ "raid1.partition" "raid2.partition" ];

    disk.vda.clear = true;
    disk.vda.initlabel = true;

    disk.vdb.clear = true;
    disk.vdb.initlabel = true;
  };

  fileSystems."/" = {
    label = "root";
    fsType = "ext4";
    storage = "root.mdraid";
  };

  swapDevices = [
    { label = "swap1"; storage = "swap1.partition"; }
    { label = "swap2"; storage = "swap2.partition"; }
  ];
}
```