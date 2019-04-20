## CraftTweaker

TODO: Add conversion support for other mods
* Mekanism Gases
* Thaumcraft Aspects
* More

### Add Conversions
```
# ItemStack output from a list of inputs
#mods.projecteintegration.PEI.addConversion(IItemStack output, IIngredient[] inputs)
mods.projecteintegration.PEI.addConversion(<minecraft:dragon_egg>, [<minecraft:ender_pearl>*10, <minecraft:endstone>*100]);

# FluidStack output from a list of inputs
#mods.projecteintegration.PEI.addConversion(ILiquidStack output, IIngredient[] inputs)
mods.projecteintegration.PEI.addConversion(<fluid:water>, [<minecraft:ice>]);
```