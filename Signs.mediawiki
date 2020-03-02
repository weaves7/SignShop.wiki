Sign	       Admin	Description
[Buy]	         No	Buy an item from the shop chest for the price specified on the 4th line
[Sell]	         No	Sell an item to the shop chest for the price specified on the 4th line
[Trade]	         No	Trades one set of items for another, 2 chests required
[Share]	         No	Link to another SignShop to split profits, lines 2 and 3 are for the other players, line 4 is for % 
amounts (e.g. "25/50" for 75% to others)
[Bank]	         No	Link to another SignShop to make the shop take/give money to a bank account, The bank account is specified on line 2 of the sign (Note: you must own the bank account for this to work)
[Donate]	 No	Gives an item to the shop chest
[DonateHand]     No	Donates the item in your hand to the shop chest
[Dispose]	 No	Takes the item in your hand and safely decomposes the material
[Slot]	         No	Gives a random item from the selected chest items (not the entire inventory) to the player
[DeviceOn]	 No	Turns a lever on
[DeviceOff]	 No     Turns a lever off
[Toggle]	 No 	Toggles a lever
[Device]	 No	Temporarily turns on a lever
[DeviceItem]     No     Temporarily turns on a lever using items as payment
[Jukebox]	 No	Allows players create jukeboxes by placing music discs in a chest
[Restricted]     No	Makes it so only certain permission groups can use the linked SignShop (listed on lines 2, 3, and 4)
[gBuy]	         Yes	Buy an item from the shop chest, but the owner receives no money
[gSell]	         Yes	Sell an item to the shop chest, and the player receives money, but not from the owner
[iBuy]	         Yes	Buy an item from the "shop", money goes to noone, infinite items
[iSell]	         Yes	Sell an item to the "shop", infinite money, item disappears
[iTrade]	 Yes	Trades one set of items for another, infinite stock
[Class]	         Yes	Takes the user's inventory and replaces it with items from a chest, infinite stock
[Kit]	         Yes	Gives the buyer a set of items once (infinite stock), must be reset using ResetKit sign before they can use it again
[ResetKit]	 Yes	Allows a player to use a Kit sign again
[iBuyXP]	 Yes	Buy the number of XP levels on the third line of the sign
[iSellXP]	 Yes	Sell the number of XP levels on the third line of the sign
[iXPBuy]	 Yes	Buy an item using raw XP points on the third line of the sign
[iXPSell]  	 Yes	Sell an item using raw XP points on the third line of the sign
[iSlot]	         Yes	Gives a random item from the selected chest items with infinite stock
[Day]	         Yes	Turns the time to day
[Night]	         Yes	Turns the time to night
[Rain]	         Yes	Turns on rain + thunder
[ClearSkies]     Yes	Turns off rain + thunder
[Repair]	 Yes	Repairs the current item
[Heal]	         Yes	Fully heals the player
[Enchant]	 Yes	Sells the enchantments from the item in the chest
[Disenchant]     Yes	Removes enchantments from an item
[TpToOwner]	 Yes	An example of a custom sign for running commands
[Command]	 Yes	Allows players to run commands on the 2nd and 3rd lines of the sign
[UserCommand]    Yes	Allows players to run commands on the 2nd and 3rd lines of the sign as if they typed it themselves
[Promote]	 Yes	Promotes players to the permission group listed on the 2nd line of the sign

"Admin" signs require OP or SignShop.Admin.* to create

P.S. If the sign you are looking for isn't here, you can create custom signs in the config. Just add it to the signs: section and give it the appropriate blocks. If you need help, make sure to chec