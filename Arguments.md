One big thing about ColourAnvil is Arguments. By typing () at the beginning of the text entry in the Anvil GUI, you can enter in an argument that will modify the item farther than just adding colour. One argument is (l), which allows you to add a line of lore to the item in the Anvil GUI, This can be coupled with an :, which can allow you to enter further information to the Argument.


## Workings of an Argument:

eg:   (if:3)  =   (prefix:value)

To the left of the :, it is the prefix for the argument, in this case it is "if", which is the Prefix for adding ItemFlags. To the right of the :, is the value, this is optional in most cases, but can allow further functionality. In this case, the value is 3, so when the Argument is called, it will find the ItemFlag that has the value of 3

## Base Arguments

l - add a section of lore to the given item, giving it a value will set the lore on the corresponding lore line, up to a limit (refer to config.yml for limit).

r - will remove lore from an item until a given length, which is what value it's given

unbreak - toggles weather an item is unbreakable or not. It has a permission of ca.unbreak

if - Add/Remove an ItemFlag from an Item. using a value, it will select the ItemFlag that has that value and apply/remove that ItemFlag from the item