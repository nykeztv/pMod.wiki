# Your First Currency

Currencies in pMod was created to work with any game-mode at ease. At the time this guide was created there's no current in-game configuration for this. The pre-defined functions are to be used with dark-rp. in rare cases they may work with other gamemodes.


Navigate to `lua/policepack/currency/sv_currency.lua` open the file.

***


* `local sCurrencyName = "darkrp"`
This is purely cosmetic. This is used to in-game for admins to see what the current currency is as well as developers. It is recommend you change this, but not required.

***

`function ElitePolice.Currency:AddMoney(ply, amount)`

**Purpose:** _Allows pMod to use the gamemode's currency to add/subtract_

Editing is quite simple. All we do is put in what our  mutator function is. For example if my game-mode currency uses ply:addCoins(ply, amount) then we will put that in.

**Our new mutator:** `function ElitePolice.Currency:AddMoney(ply, amount)     ply:addCoins(amount) end`

***

`function ElitePolice.Currency:canAfford(ply, amount)`

**Purpose:** _Allow pMod to determine if the user can afford to spend money required._

So. It's the same as above, we need to use our gamemodes accessor to determine if the user can afford to use the money requested. If our game-mode function uses ply:HasCoins(amount) then we will put that.

**Our new function:** `function ElitePolice.Currency:canAfford(ply, amount)    ply:HasCoins(amount)  en`d




