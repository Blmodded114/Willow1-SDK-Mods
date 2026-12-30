As of version 1.2, other mods can register InventoryBalanceDefinitions to receive hybrid parts and also register custom parts to be distributed through unique weapons.

Custom weapons:

```
def register_custom_ibds(*ibds: str) -> None:
    """
    Enables additional InventoryBalanceDefinitions to receive hybrid parts.
    Use the full object path. For example:
    "mod_package.Weapons.MyGun"
    """
```
Custom parts:
```
def register_custom_hybrid_parts(
    *parts: str,
    manufacturers: str | list[str] | set[str] | tuple[str,...] | None=None,
) -> None:
    """
    Adds more WeaponPartDefinitions to be distributed throughout registered weapons.
    Args:
        *parts: WeaponPartDefinition full object paths
            for example "mod_package.Parts.MyCustomPart"
        manufacturers: optional manufacturer names,
            such as "Jakobs" or ["Maliwan","Hyperion"]. If not specified,
            the manufacturer is guessed based on the parts name which won't
            always work
    """
```
