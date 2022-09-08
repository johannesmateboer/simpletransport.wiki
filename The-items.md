SimpleTransport has the following blocks:

* Conveyor-belt
* Conveyor-up
* Demag-conveyor
* Detector
* Destructor
* Extractor
* Upper Extractor
* Inserter
* Upper inserter
* OPI (Overflow Protected Inserter)
* Puller
* Vactractor

## Conveyor-belt

This is the basic belt. Just put it on the ground and it will move items that are dropped on it. 

## Conveyor-up

This belt, made with a stick below the normal belt, will get your items upwards. 

## Demag-conveyor

This one works together with the Extractor (read more about that below). When items are magnetised, you cannot pick them up and they will not despawn. However, if they go over this belt, they will be demagnetised and return to the normal state.

## Detector

This belt will emit a redstone-signal (strength 15) when an item goes over it. 

## Destructor

To get rid of your excess items, you can pump them into the destructor. They will be burned.

## Extractor

To get items out of an inventory, you use the extractor. It will take items from the inventory and drop it in front of it (even when there's no belt in front). When you give the extractor redstone power, the items will be magnetised.

You can rightclick on the extractor to set the filter. When no items are added, the extractor will extract everything. When you fill it, the extractor becomes a whitelist-filter and only extract what you want.

## Upper extractor

This extractor works the same as the default one, but it looks for inventories above it. For example, if you put a chest on top, the extractor will pull the items out, and drop them in front of it. 

## Inserter

The inserter is a simple tool: it inserts items passed to it in the attached inventory. 

## Upper inserter

This one's the same as the Inserter, but it does it above him. Putting a chest on top will make the inserter put all items in it. 

You can also put a belt on top of this one to make your conveyor go vertical! 

## OPI (Overflow Protected Inserter)

The OPI solves overflow-problems. This device is put next to the belt, so it can pull items from the belt. When attached to an inventory, it will first check if it can insert. If so, it does. otherwise, it will not pull the item from the belt.

It's also filtered, so you can pull specific items from the belt.

## Puller

The Puller can pull items from the belt. It then drops then on the other side of the puller. With this tool you can split items from one belt into their own belts. 

And yes, it's filtered. 

## Vactractor

The vactractor is a hopper-like, with an addition: it can suck in items in a 4 x 4 square. Every item on the ground in that area will be sucked in, and put in an inventory below it. If no inventory is attached, it will drop the items below it.



