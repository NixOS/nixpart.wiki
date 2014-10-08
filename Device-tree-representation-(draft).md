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

Nix variant 1
-------------

```nix
{
  vda.clear = true;
  vda.initlabel = true;

  vda.physical.swap1 = {
    size = "500M";
    fsType = "swap";
  };

  vda.virtual.raid1.grow = true;

  vdb.clear = true;
  vdb.initlabel = true;
  
  vdb.physical.swap2 = {
    size = "500M";
    fsType = "swap";
  };
  
  vdb.virtual.raid2.grow = true;

  raid.physical = {
    root = {
      label = "root";
      fsType = "ext4";
      mdName = "md0";

      devices = [ "vda.raid1" "vdb.raid2" ];
    };
  };
}
```

Pros:
  - Can specify the device tree to its full extent
  - Has no "dummy" devices (as in `raid.1`/`raid.2` in the Kickstart reference)
  - Integrates very well into the NixOS module system
  - Easy to extend

Cons:
  - Can get deeply nested for complex storage configurations
  - Not quite obvious what `physical` and `virtual` actually means
  - Device references are stringly typed
  - Volume order is not clear and would be sorted by a weight value in the implementation
  - Physical devices can't be easily distinguished from virtual ones

Nix variant 2
-------------

```Nix
{
  clearpart.initlabel = true;
  clearpart.drives = [ "vda" "vdb" ];

  part.swap1.size = "500M";
  part.swap1.fsType = "swap";
  part.swap1.label = "swap1";
  part.swap1.onDisk = "vda";
  
  part.swap2.size = "500M";
  part.swap2.fsType = "swap";
  part.swap2.label = "swap1";
  part.swap2.onDisk = "vda";
  
  part.raid1.virtual = true;
  part.raid1.grow = true;
  part.raid1.onDisk = "vda";
  
  part.raid2.virtual = true;
  part.raid2.grow = true;
  part.raid2.onDisk = "vda";

  raid."/".label = "root";
  raid."/".level = 1;
  raid."/".device = "md0";
  raid."/".fsType = "ext4";
  raid."/".raidDevices = [ "raid1" "raid2" ];
}
```

Pros:
  - Flat nesting hierarchy
  - Easy to translate from Kickstart syntax
  - Device ordering is easier to implement by using a list

Cons:
  - Can't represent the device tree to its full extent
  - Not very flexible and extension can be tedious
  - Feels quite imperative

Nix variant 3
-------------

```nix
{
  partitions = { 
    raid1.type = "partition";
    raid1.grow = true;
    raid1.device = "vda";
    raid1.after = [ "swap1" ];
    
    raid2.type = "partition";
    raid2.grow = true;
    raid2.device = "vdb";
    raid2.after = [ "swap2" ];

    swap1.type = "partition";
    swap1.size = "500M";
    swap1.device = "vda";

    swap2.type = "partition";
    swap2.size = "500M";
    swap2.device = "vdb";
    
    root.type = "mdraid";
    root.level = 1;
    root.devices = [ "raid1" "raid1" ];
  };

  storageDevices = {
    vda.clear = true;
    vda.initlabel = true;

    vdb.clear = true;
    vdb.initlabel = true;
  };

  fileSystems."/" = {
    label = "root";
    fsType = "ext4";
    partition = "root";
  };

  swapDevices = [
    { label = "swap1"; partition = "swap1"; }
    { label = "swap2"; partition = "swap2"; }
  ];
}
```

Pros:
  - Integrates nicely into the current NixOS configuration
  - Flat hierarchy
  - Exposes the full flexibility of the blivet device tree
  - Allows specifying the order without lists

Cons:
  - Difficult to type-check during module evaluation

Nix variant 4
-------------

A variation of variant 3, using systemd unitfile-like directives, as suggested by [@lethalman](/lethalman):

```nix
{
  partitions = {
    raid1.grow = true;
    raid1.requires = [ "vda.device" ];
    raid1.after = [ "swap1.partition" ];

    raid2.grow = true;
    raid2.requires = [ "vdb.device" ];
    raid2.after = [ "swap2.partition" ];

    swap1.size = "500M";
    swap1.requires = [ "vda.device" ];

    swap2.size = "500M";
    swap2.requires = [ "vdb.device" ];
  };

  mdraidDevices = {
    root.level = 1;
    root.requires = [ "raid1.partition" "raid2.partition" ];
  };

  storageDevices = {
    vda.clear = true;
    vda.initlabel = true;

    vdb.clear = true;
    vdb.initlabel = true;
  };

  fileSystems."/" = {
    label = "root";
    fsType = "ext4";
    requires = [ "root.mdraid" ];
  };

  swapDevices = [
    { label = "swap1"; requires = [ "swap1.partition" ]; }
    { label = "swap2"; requires = [ "swap2.partition" ]; }
  ];
}
```

With partitioning-related attributes in only one module-global attribute:

```nix
{ 
  partitions = { 
    raid1.type = "partition";
    raid1.grow = true; 
    raid1.requires = [ "vda.disk" ];
    raid1.after = [ "swap1.partition" ];
    
    raid2.type = "partition";
    raid2.grow = true; 
    raid2.requires = [ "vdb.disk" ];
    raid2.after = [ "swap2.partition" ];

    swap1.type = "partition";
    swap1.size = "500M";
    swap1.requires = [ "vda.disk" ];
    
    swap2.type = "partition";
    swap2.size = "500M";
    swap2.requires = [ "vdb.disk" ];
    
    root.type = "mdraid";
    root.level = 1; 
    root.requires = [ "raid1.partition" "raid2.partition" ];

    vda.type = "disk";
    vda.clear = true;
    vda.initlabel = true;

    vdb.type = "disk";
    vdb.clear = true;
    vdb.initlabel = true;
  };
  
  fileSystems."/" = {
    label = "root";
    fsType = "ext4";
    requires = [ "root.mdraid" ];
  };

  swapDevices = [
    { label = "swap1"; requires = [ "swap1.partition" ]; }
    { label = "swap2"; requires = [ "swap2.partition" ]; }
  ];
}
```

Remix of variant 3 and 4 (aka variant 5)
----------------------------------------

```nix
{ 
  partitions = { 
    raid1.type = "partition";
    raid1.grow = true; 
    raid1.isPartOf = [ "vda.disk" ];
    raid1.after = [ "swap1.partition" ];

    raid2.type = "partition";
    raid2.grow = true; 
    raid2.isPartOf = [ "vdb.disk" ];
    raid2.after = [ "swap2.partition" ];

    swap1.type = "partition";
    swap1.size = "500M";
    swap1.isPartOf = [ "vda.disk" ];

    swap2.type = "partition";
    swap2.size = "500M";
    swap2.isPartOf = [ "vdb.disk" ];

    root.type = "mdraid";
    root.level = 1;
    root.isPartOf = [ "raid1.partition" "raid2.partition" ];

    vda.type = "disk";
    vda.clear = true;
    vda.initlabel = true;

    vdb.type = "disk";
    vdb.clear = true;
    vdb.initlabel = true;
  };

  fileSystems."/" = {
    label = "root";
    fsType = "ext4";
    partition = "root.mdraid";
  };

  swapDevices = [
    { label = "swap1"; partition = "swap1.partition"; }
    { label = "swap2"; partition = "swap2.partition"; }
  ];
}
```

Types as attribute names, as suggested by [@rbvermaa](/rbvermaa), which has the advantage that we can properly construct the option types around it:

```nix
{ 
  partitions = { 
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
    partition = "root.mdraid";
  };

  swapDevices = [
    { label = "swap1"; partition = "swap1.partition"; }
    { label = "swap2"; partition = "swap2.partition"; }
  ];
}
```