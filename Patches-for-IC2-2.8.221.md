# List of patches for IndustrialCraft2 2.8.221 and above
## Bug Fixes
- Fixed issue [0002205](https://bt.industrial-craft.net/view.php?id=2205): Jetpack mode on Quantum Suit not disableable  
- Fixed issue [0002749](https://bt.industrial-craft.net/view.php?id=2749) / [0002582](https://bt.industrial-craft.net/view.php?id=2582) Batch Crafter Dupe with too many overclockers
- Fixed issue [0002694](https://bt.industrial-craft.net/view.php?id=2694) / [0002575](https://bt.industrial-craft.net/view.php?id=2575) Batch Crafter NBT Dupe.
- Fixed issue [0002601](https://bt.industrial-craft.net/view.php?id=2601) Batch Crafter not inserting upgrades / battery like items into appropriate slots with shift + click.
  Current Priority is: Upgrade slots -> Ingredient Slots -> Discharge Slot
- Fixed issue [0002745](https://bt.industrial-craft.net/view.php?id=2745): Crash the world with Electrolyzer, Fluid Pulling Upgrade and Pump Attachment
- Fixed issue [0002717](https://bt.industrial-craft.net/view.php?id=2717): Client crashed when connecting a bronze fluid pipe with an IE fluid pipe
- Fixed issue [0002586](https://bt.industrial-craft.net/view.php?id=2586): Night vision Goggles can break
- Fixed issue [0002752](https://bt.industrial-craft.net/view.php?id=2752): Bug with Industrial Craft 2 textures
  Obscuration now replaces textures instead of rendering another layer over them
- Fixed issue [0002701](https://bt.industrial-craft.net/view.php?id=2701): Crop-Matron and Crop Harvester ignoring Transformer Upgrades
- Fixed issue [0002596](https://bt.industrial-craft.net/view.php?id=2596) Battery and Energy items that are above the basic tier of the machine are left on the client side as ghost items if the machine contains Transformer Upgrades.
- Fixed issue [0002551](https://bt.industrial-craft.net/view.php?id=2551) IC2 Machines will not auto-output to AE2 Panel ME Interfaces.
- Corrected the Near-Depleted Uranium Cell's recipe output size to 8
- Corrected the statistics of the Energy and Lapotron crystals in the classic profile
- Fixed a bug which displayed all non-fluid classic cell recipes in the [same recipe category](https://imgur.com/a/qkECYYD)
- Fixed issue JEI Transfer Handler for Batch Crafter forcing a client to re-open the GUI to change the recipe after setting one with JEI.
- Fixed Scanner name overlapping Scan Results in the GUI.
- Fixed Air Quality and Terrain Nutrients calculations for the crops ([#32](https://github.com/Su5eD/IC2-Patcher/issues/32) | [#35](https://github.com/Su5eD/IC2-Patcher/issues/35))
- Fixed cables loosing properties on chunk load. ([#30](https://github.com/Su5eD/IC2-Patcher/issues/30))

## QoL
- Made Universal Fluid Cell work like a bucket.
- Made all IC2 Jetpacks possible to disable. To toggle the jetpack, press the <code>mode switch key</code> while <code>sneaking</code>.
- Night vision goggles, Nano Suit and Quantum Suit now clear their night vision effect immediately after disabling it.

## Balance
- Added option to change the HU generated per Coil in the Electric Generator.
- Added option to change the HU per Heat Exchanger in the Liquid Heat Exchanger.
- Made Generator consume fuel from the internal buffer every 20 ticks when Energy Buffer is fuel, instead of every tick.
- Made QuantumSuit Night Vision not apply blindness.
- Made NanoSuit Fall Damage Absorption reduce the damage if it exceeds the 10 block limit, instead of applying the full fall damage.
- Changed IC2 Reactor to be Multi-Packet energy source, allowing it to send more than 8192EU/t while staying on EV.

## Optimization
- [Experimental] Made Push/Pull upgrades bit more smarter, making them less performance hungry.