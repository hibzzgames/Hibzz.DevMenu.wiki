# API Reference
This page contains the API reference for the `Hibzz.DevMenu` package for Unity. It shows all the public classes, methods, properties, and events that are available for use in your scripts.

## DevMenu
### Functions
`Card DevMenu.Add(string title)`

Adds a new card with the given title to the developer menu
- `string title` - The title of the card
- `returns` - A reference to the newly created card

<br>

`void DevMenu.Close()`

Closes the developer menu

<br>

`bool DevMenu.Delete(Card card)`

Deletes the given card from the developer menu
- `Card card` - A reference to the card to delete
- `returns` - `true` if the card was deleted, `false` otherwise

<br>

`bool DevMenu.Delete(string title)`

Searches for a card with the given title and deletes it from the developer menu

- `string title` - the title of the card to delete
- `returns` - `true` if the card was deleted, `false` otherwise

<br>

`DevMenu.Open()`

Opens the developer menu

### Properties
`bool DevMenu.IsOpen`

Gets whether the developer menu is currently open or not

## Card
### Functions
`void Card.Add<T>(string fieldname)`

Adds a new field of the requested type with the given name to the card
- `string fieldname` - The name of the field
- `T` - The type of the field. See remarks for supported types

**Remarks**
There are limited types that can be used with this function. The following types are supported:
- int
- float
- string
- bool
- enum

<br>

`T Card.Get<T>(string fieldname)`

Gets the value from a field with the given name (automatically casts to the requested type if possible)
- `string fieldname` - The name of the field
- `T` - The type of the field

<br>

`void Card.SetTitle(string title)`

Sets the title of the card
- `string title` - The new title of the card

<br>

`void Card.Show(bool show)`

Shows or hides the card
- `bool show` - `true` to show the card, `false` to hide it

<br>

`void Card.Toggle()`

Toggles the card between open and closed

### Properties
`bool Card.IsOpen`

Gets whether the card is currently open or not

`UnityAction Card.OnApply`

An action that is called when the confirm button on the card is pressed. Only settable.

`string Card.Title`

Gets the title of the card
