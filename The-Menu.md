## The Static Menu

There is an object called `uiState` in `ClientApp/store/uiStore.ts` with an array property called `menuItems` which describes the static menu items that will appear on the site's navigation menu. See the `MenuItem` interface in the same file for documentation of the format the array's items must fit.

One of the menu items must have a true `dataHook` property, which tells the framework which menu item is the root where all dynamically added data items will be appended.

## Dynamic Menu Items

In order to get your data to appear on the front end site, at least one of your [Entity Framework](https://docs.microsoft.com/en-us/ef/core/) entity classes must be decorated with the `MenuClassAttribute` class attribute (see `Data.Attributes.CustomAttributes` for documentation). Classes with this attribute will be automatically added to the site's main navigation menu.

The `Category` property allows you to customize the exact structure of the menu, and to locate your class exactly where you wish within it. It accepts a string with the format "`supertype/type/subtype`", with as many levels in the hierarchy as you like. The class you are decorating is always the last segment in the chain, and the string used for the segment will replace the class name as the menu item's text. If any segment prior to the last doesn't already exist in the menu, it will be added; and if any other data classes re-use those segments, they will be combined.

## Entities without Menu Items

Any entity classes which you do not decorate with the `MenuClassAttribute` will not appear on the navigation menu, and therefore will only be accessible on the client front end through navigation properties on the items which you _do_ add to the menu. This allows you to define certain classes as "top-level" classes which can be accessed directly, while others are "child" types which are only found by clicking through properties on the top-level items.

This can be especially helpful for classes which are in a [many-to-one relationship](https://docs.microsoft.com/en-us/ef/core/modeling/relationships), or are the dependent entity in a [one-to-one relationship](https://docs.microsoft.com/en-us/ef/core/modeling/relationships), since it is more likely that users should interact with them only in the context of their "parent" object, and not as a collection unto themselves. This is not required, however, provided you design your relationships and cascade scenarios well.