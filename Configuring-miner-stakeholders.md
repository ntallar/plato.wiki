## Slot definition

Time in the Cardano Enterprise client is divided in slots of equal length, being the beginning of the first the timestamp of the genesis block. The duration of each slot is defined in `mantis.ouroboros.slot-duration`.

## Configuring initial miner stakeholders

The client can be configured with the addresses of the wallets that should are allowed to mine, for example for allowing addresses _edde8656c35fcb7126c61fc6e2673734425a72bf_ and _240653414e3d40764a0fc75af372bb6458f8600a_ to mine from the start, the client should be configured with:

```
mantis.ouroboros.slot-minerStakeHolders-mapping =
  {
     1:  ["edde8656c35fcb7126c61fc6e2673734425a72bf","240653414e3d40764a0fc75af372bb6458f8600a"]
  }
```

This means that from slot 1 onwards, the list of stakeholders allowed to mine will only be the ones with the desired addresses.

## Changing the allowed miners

If it's desired to add or remove addresses from the allowed miners, it can be done by selecting a **future slot number** as the starting point from which only the new set addresses will be allowed to mine. For example, if from slot 20 onwards we want to remove the permission to mine to _240653414e3d40764a0fc75af372bb6458f8600a_, the configuration has to be changed to:

```
mantis.ouroboros.slot-minerStakeHolders-mapping =
  {
     1:  ["edde8656c35fcb7126c61fc6e2673734425a72bf","240653414e3d40764a0fc75af372bb6458f8600a"]
     20: ["edde8656c35fcb7126c61fc6e2673734425a72bf"]
  }
```

As the configuration file is being changed, this requires not only **restarting the client** but **making this change on all the nodes on the network and restarting them as well**.

**Note**: It is important to not remove the allowed miners for old slots, only new entries can be added to `slot-minerStakeHolders-mapping`

## Obtaining the current slot number

???