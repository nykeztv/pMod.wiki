# Your First Currency

Currencies in pMod was created to work with any game-mode at ease. At the time this guide was created there's no current in-game configuration for this.


Navigate to `lua/policepack/currency/sv_currency.lua` open the file.

***

`function ElitePolice.Currency:AddMoney(ply, amount)`

**Purpose:** _Allows pMod to use the gamemode's currency to add/subtract_

Editting is quite simple. All we do is put in what our  mutator function is. For example if my game-mode currency uses ply:addCoins(ply, amount) then we will put that in.

**Our new mutator:** `function ElitePolice.Currency:AddMoney(ply, amount)     ply:addCoins(amount) end`

***


