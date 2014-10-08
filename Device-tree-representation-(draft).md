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