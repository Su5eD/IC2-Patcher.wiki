# List of patches for IndustrialCraft2 2.8.221 and above
- Fixed issue [0002205](https://bt.industrial-craft.net/view.php?id=2205): Jetpack mode on Quantum Suit not disableable  
  To toggle the jetpack, press the *mode switch key* while *sneaking*

- Fixed issue [0002749](https://bt.industrial-craft.net/view.php?id=2749) / [0002582](https://bt.industrial-craft.net/view.php?id=2582) Batch Crafter Dupe with too many overclockers
- Fixed issue [0002694](https://bt.industrial-craft.net/view.php?id=2694) / [0002575](https://bt.industrial-craft.net/view.php?id=2575) Batch Crafter NBT Dupe.
- Fixed issue [0002601](https://bt.industrial-craft.net/view.php?id=2601) Batch Crafter not inserting upgrades / battery like items into appropriate slots with shift + click.
  Current Priority is: Upgrade slots -> Ingredient Slots -> Discharge Slot
- Fixed issue [0002745](https://bt.industrial-craft.net/view.php?id=2745): Crash the world with Electrolyzer, Fluid Pulling Upgrade and Pump Attachment
- Fixed issue [0002717](https://bt.industrial-craft.net/view.php?id=2717): Client crashed when connecting a bronze fluid pipe with an IE fluid pipe
- Fixed issue [0002586](https://bt.industrial-craft.net/view.php?id=2586): Night vision Goggles can break
- Night vision goggles now clear their effect immediately after disabling
- Fixed issue [0002752](https://bt.industrial-craft.net/view.php?id=2752): Bug with Industrial Craft 2 textures
  Obscuration now replaces textures instead of rendering another layer over them
- Fixed issue [0002701](https://bt.industrial-craft.net/view.php?id=2701): Crop-Matron and Crop Harvester ignoring Transformer Upgrades
- Fixed issue [0002596](https://bt.industrial-craft.net/view.php?id=2596) Battery and Energy items that are above the basic tier of the machine are left on the client side as ghost items if the machine contains Transformer Upgrades.
- Fixed issue [0002551](https://bt.industrial-craft.net/view.php?id=2551) IC2 Machines will not auto-output to AE2 Panel ME Interfaces.
- Corrected the Near-Depleted Uranium Cell's recipe output size to 8
- Corrected the statistics of the Energy and Lapotron crystals in the classic profile
- Fixed a bug which displayed all non-fluid classic cell recipes in the [same recipe category](https://imgur.com/a/qkECYYD)
- Fixed issue JEI Transfer Handler for Batch Crafter forcing a client to re-open the GUI to change the recipe after setting one with JEI. Possibly fixes similar issues due to added compatibility of transferring Arrays over the network.
