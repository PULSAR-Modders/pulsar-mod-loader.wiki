Modded items can be registered using the ItemMod class, found at `PulsarModLoader.Content.Items.ItemMod`. The ItemMod class has two overridable values, one for the PLPawnItem and another for the item name. The `Name` variable is purely an ID value, and must be unique for the item to load. It does not set the pawn item name.

```C#
class PizzaPawnItemMod : ItemMod
{
    public override string Name => "Pizza";

    public override PLPawnItem PLPawnItem => new PizzaPawnItem();
}
```