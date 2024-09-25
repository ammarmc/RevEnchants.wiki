![image](https://user-images.githubusercontent.com/25089437/154840982-0632df3e-2bcb-4c98-8eb3-fdffb4e11b5d.png)
![image](https://user-images.githubusercontent.com/25089437/154840990-0047f1cf-4b39-41d0-8a9d-9b1a588dae8e.png)

![image](https://user-images.githubusercontent.com/25089437/154841002-2395170e-1313-4165-bb8a-12d961658f97.png)
# RevEnchants
- RevEnchants is a Minecraft plugin for multiple game modes, mainly Prison  

# Start
1. Open RevEnchantsPlus.zip 
2. Drag and drop the following jar files into the `/plugins` directory:
  - [NBT API](https://www.spigotmc.org/resources/nbt-api.7939/)
  - RevEnchantsPlusOld.jar for versions 1.8 to 1.19
  - RevEnchantsPlus.jar for versions 1.21 +
  - RevWorldEditGuardApiOld***
	- ***ONLY USE THIS if your server runs on **versions 1.8 - 1.14**
	- You must use **worldedit-bukkit-6.1.9** and **worldguard-6.2** for this to work!
  - RevWorldEditGuardApiNew
	- Use this if your server runs on **versions 1.14 - 1.18**
	- You must use **worldedit-bukkit-7.2.6** and **worldguard-bukkit-7.0.5** for this to work!  
  - RevWorldEditGuardApiLatest
	- Use this if your server runs on **versions 1.21+**
	- You must use **worldedit-latest update** and **worldguard-latest update** for this to work!  
3. Restart the server
- Get your license key by opening a ticket in our [Discord server](discord.gg/dUWt9PEht7)
- open `/plugins/RevEnchants/License.yml` 
- Add the license, like so:  
![image](https://cdn.discordapp.com/attachments/950358652882145330/951037490800775209/licensedemo.png)


# Set up Mines
- Get any Mines plugin 
	- Recommended and supported:
		- **JetsPrisonMines**
		- **PrisonMines**
		- **Mines**
- Create the mine (must have region the same size as the mine)
  - Select the mine with worldguard and do /rg create mine-a
  - Add the required flags (**YOU MUST ADD THESE FLAGS FOR THE PLUGIN TO WORK**)
    - `/rg flag mine-a RevEnchants-Mine allow`
    - `/rg flag mine-a RevEnchants-Explosive allow`
    - `/rg flag mine-a RevEnchants-JackHammer allow`  
    - `/rg flag mine-a RevEnchants-ThorHammer allow`
    - `/rg flag mine-a RevEnchants-Laser allow`
    - `/rg flag mine-a RevEnchants-MeteorShower allow`   
    - `/rg flag mine-a RevEnchants-BigBang allow`  
    - if you can't find the flags go to plugins/RevWEGApi/Config.yml and add them to the list and restart
- **restart the server after adding all the flags and creating the regions**
- **restart the server after adding all the flags and creating the regions**
- **restart the server after adding all the flags and creating the regions**
- **restart the server after adding all the flags and creating the regions**
# Enchants
## Chance
  - Most Enchants have `Chance:` and `Increase-Chance-by:` options
  - `Chance: 1`
    - This is the chance that Enchants start at Level 1
  - `Increase-Chance-by: 0.1`
    - This is the chance that each level will increase its chance
    - We will call this the _Total Chance_, where Total Chance = chance + (Increase-Chance-by * Level)
      - For example, if the level is 5, the Chance is 1, and `Increase-Chance-by` is 0.1:  
	  The Total Chance at level 5 will be 1.5

## Test Chance
  - Use `/re test EnchantsID BlocksAmount` (ex. `/re test Explosive 1000`)
  - This will show you the current configuration and a lot of other information about the test
  - ![image](https://user-images.githubusercontent.com/25089437/154818373-28a7e647-68ce-46f1-8108-805621587633.png)
  - This shows you what happens if a player has Explosive level 1 and 1000 blocks
  - Explosive will activate 24 times at the current chance
  - ![image](https://user-images.githubusercontent.com/25089437/154818385-0eb89631-e123-4ead-a224-c983c7a1c9d4.png)
  - other levels' info
  - ![image](https://user-images.githubusercontent.com/25089437/154818409-b8846ea3-8be5-4718-b6db-0abb021942bc.png)
  - ![image](https://user-images.githubusercontent.com/25089437/154818417-f630bf85-2ca2-4f74-b8d3-a4a11f99d16d.png)
  - ![image](https://user-images.githubusercontent.com/25089437/154818423-b382c529-8307-4b39-9727-5278ab8f247f.png)
  - ![image](https://user-images.githubusercontent.com/25089437/154818430-a444c474-3ae2-4c66-8294-ea2a134cfd93.png)
## Fortune 
  - If chance success
      - If `MultiplyByLevel` is `true`
         - fortune  level * blocks 
      - If `MultiplyByLevel` is `false`
         - gets random number between Min and Max
         random number * blocks
# Set up Currency.yml
  - To create a new currency, just copy Option 1 or 2
  - `ID:` is the id of the token (the ID reference of the currency)
  - `Command:` is the prefix that the player types to access the currency
# MultiBreak
  - MultiBreak represents the blocks broken by **JackHammer** or **Explosive**
  - So, if `MultiBreak` is `true` in `KeysDiscover` Enchants, 
  - **KeysDiscover** will apply to the blocks broken by **JackHammer** or **Explosive**  
  with the same chance as any normal blocks to receive a crate key upon mining it
  - If you feel that the success rate is too high, there is an option to limit the success, called `MultiBreakMaxSuccess`
  - If `MultiBreakMaxSuccess` is `8` and **JackHammer** broke 200 blocks, the maximum amount of keys 
  discovered will be 8
# Enchant slots 
  - Unlock new slots to have more enchants for your pickaxe
  - You can enable/disable this in `Enchants.yml` 
  - `Start: 2` changes how many slots the player's pickaxe starts with
  - `Max: 9` is the maximum amount of slots that a player's pickaxe can have
  - You can obtain slots using `/re Enchantslots [player] [Amount]`
  - You can add slots to create/store or award them when a player prestiges
# Shard slots 
  - Unlock new slots to have more shards on your pickaxe
  - You can disable/enable this in `Shards.yml` 
  - `Start: 2` is how many slots the player's pickaxe start with
  - `Max: 6` is the maximum amount of slots that a player's pickaxe can have
  - You can obtain slots using `/re shardslots [player] [Amount]`
  - You can add slots to create/store or give them when a player prestiges
# Energy
  - This is a system to level up your pickaxe
  - You can disable/enable this in `Energy.yml` 
  - `Start: 1000` is how much energy you need to level up your pickaxe
  - `Increase: 500` is how much the cost will increase for the next level
  - `Percentage: true` increases cost by a percentage if it is set to true
# Level
  - `Max: 100` sets the maximum level of the pickaxe
  - To disable this, just remove the placeholder from the Lore section of the pickaxe
  - You can execute commands on level-up or award Enchant and Shard slots
  - ![image](https://user-images.githubusercontent.com/25089437/154839955-1119df9e-b527-4036-ad7d-6b152331e8c2.png)
# CustomDurability
  - You can disable/enable this in `CustomDurability.yml`
  - `Start: 1000` is how much Durability the player's pickaxe starts with
  - `Increase-by-level: 1000` it's time they buy unbreaking enchantment to increase by this
# LuckyBlock 
  - When a LuckyBlock is mined (ex. Sponge block), special commands will run
  - You can disable/enable this in `LuckyBlock.yml` 
# Drops
  - You can disable/enable this in `Drops.yml` 
  - `Enabled` if you enable this, **RevEnchants** will handle the block's drop(s)
  - `FixDrops: true` this will fix ores like coal and redstone and lapis lazuli so that they do not drop more than one item
  - `Change:  Enabled` if you enable this, you can change specific drops 
  -  _On my server, I have coal ore drop coal ore instead of coal_ 
  -  ![image](https://user-images.githubusercontent.com/25089437/154840339-e4041863-35ce-474d-81cd-bd0ab0d47295.png)
# Tools
  - Check `Tools.yml` to add more tools, like the Netherite Pickaxe
# Lore
  - This depends on your settings, so I recommend to configure this last
  - if you added more shards slotsm you need to add Placeholders to the Lore 
     - %Rev_Shard_4_Name% %Rev_Shard_4_Level%
     - %Rev_Shard_5_Name% %Rev_Shard_5_Level_Formatted%
     - %Rev_Shard_6_Name% %Rev_Shard_6_Level_Roman%
  - Enchants Lore Placeholder
     - %Rev_Enchant_Efficiency_Colour% get player enchants Colour
     - %Rev_Enchant_Efficiency_Name% get enchants Name
     - %Rev_Enchant_Efficiency_Level% get enchants Level
         - %Rev_Enchant_Efficiency_Formatted%
         - %Rev_Enchant_Efficiency_Roman%
  - I highly recommend you to remove placeholders that you did not use or are disabled from the lore
# LostShard
  - This is a way for the player to obtain a random Shard
  - You can add LostShard to crates or sell them in a store
  - You can disable it or enable it in LostShard.yml 
  - LostShard has the ability to create multiple tiers
  - When a player redeems it, it will give a random shard and level from the list for that tier
  - Tier 1: (`/re Lostshard player 1 1`)  tier 2:  (`/re Lostshard player 2 1`)
  - ![image](https://user-images.githubusercontent.com/25089437/154840779-2d03325f-e844-4fca-9f66-7115a9098efb.png)
  - ![image](https://user-images.githubusercontent.com/25089437/154840824-d668e6bc-fb78-4b92-9748-709966d7f07a.png)
# FAQ
- Nothing yet
# API
  - [Download API](https://github.com/ammarmc/RevEnchants/raw/main/RevEnchantsApi.jar)
  - `long getCurrency(OfflinePlayer p, String CurrencyID)`
  - `depositCurrency(OfflinePlayer p, long Amount,String CurrencyID, CurrencyReceiveReason Reason)`
  - `withdrawCurrency(OfflinePlayer p, long Amount,String CurrencyID)`
  - `setCurrency(OfflinePlayer p,long Amount,String CurrencyID)`
  - `String getCurrencyName(String CurrencyID)`
  - `String getCurrencySymbol(String CurrencyID)`
      - `CurrencyID` can be found in `Currency.yml`  
      - RevEnchants has multiple currencies, and can create more  
         - This must also be an option in your plugin config to get CurrencyID id or what currency to use  
           in order to get th amount of currency a player has
# Placeholder
  - %RevEnchants_Currency_CurrencyID% (show tokens) 
    - Ex. 
    - %RevEnchants_Currency_RevToken%
    - %RevEnchants_Currency_RevToken_FormattedA%
    - %RevEnchants_Currency_RevToken_FormattedB%

  - %RevEnchants_LastTime_Currency_CurrencyID%  (collected tokens in the last minute)
    - Ex.
    - %RevEnchants_LastTime_Currency_RevToken% 
    - %RevEnchants_LastTime_Currency_RevToken_FormattedA%
    - %RevEnchants_LastTime_Currency_RevToken_FormattedB%

  - %RevEnchants_Tool_Flag_Energy%  show Energy 
    - %RevEnchants_Tool_Flag_Energy_FormattedA%
    - %RevEnchants_Tool_Flag_Energy_FormattedB%

  - %RevEnchants_LastTime_Energy%  (collected Energy in the last minute)
    - %RevEnchants_LastTime_Energy_FormattedA%
    - %RevEnchants_LastTime_Energy_FormattedB%

  - %RevEnchants_Tool_Energy_Progress%   
  - %RevEnchants_Tool_Energy_Percentage%  
  - %RevEnchants_Tool_Durability_Progress%  
  - %RevEnchants_Tool_Durability_Percentage%  
  - %RevEnchants_Durability_Cost%  
  - %RevEnchants_Momentum_Time%   
  - %RevEnchants_Momentum_Momentum%  
  - %RevEnchants_Momentum_Percentage%  

  - %RevEnchants_Tool_Enchant_EnchantID% (get Enchants' level) 
    - Ex.; Please make sure the ID is the same as the one in the config **Enchants name is case sensitive**
    - %RevEnchants_Tool_Enchant_Efficiency% 

  - %RevEnchants_Enchant_Cost_EnchantID% (get Enchants' cost at player level)
    - Ex.; Please make sure the ID is the same as the one in the config **Enchants name is case sensitive**
    - %RevEnchants_Enchant_Cost_Efficiency%  
    - %RevEnchants_Enchant_Cost_Efficiency_FormattedA%  
    - %RevEnchants_Enchant_Cost_Efficiency_FormattedB%  

  - %RevEnchants_Enchant_CostOF_Number_EnchantID% (get Enchants' cost for next 5 levels)
    - Ex.; Please make sure the ID is the same as the one in the config **Enchants name is case sensitive**
    - Ex.; Please make sure the Number to get total of next levels you want get price of
    - if you change Number to 5 it will give you the total cost of the next 5 level 
    - %RevEnchants_Enchant_CostOF_5_Efficiency%  
    - %RevEnchants_Enchant_CostOF_5_Efficiency_FormattedA%  
    - %RevEnchants_Enchant_CostOF_5_Efficiency_FormattedB%  
    - if you change Number to 10 it will give you the total cost of the next 10 level 
    - %RevEnchants_Enchant_CostOF_10_Efficiency%  
    - %RevEnchants_Enchant_CostOF_10_Efficiency_FormattedA%  
    - %RevEnchants_Enchant_CostOF_10_Efficiency_FormattedB%  


  - %RevEnchants_Enchant_CurrentChance_EnchantID% (get Enchants' Current Chance) 
    - Ex.; Please make sure the ID is the same as the one in the config **Enchants name is case sensitive**
    - %RevEnchants_Enchant_CurrentChance_Efficiency% 
    - %RevEnchants_Enchant_CurrentChance_Efficiency_FormattedA% 
    - %RevEnchants_Enchant_CurrentChance_Efficiency_FormattedB% 


  - %RevEnchants_Tool_Flag_FlagID% (get flag level) 
   - Ex.  
   - %RevEnchants_Tool_Flag_Level% (get tool level) 
    - Flags List
     - Blocks
     - Level
     - MaxLevel
     - Enchants_Slots
     - MaxEnchants_Slots
     - UsedEnchants_Slots
     - Shards_Slots
     - MaxShards_Slots
     - Energy
     - MaxEnergy
     - Durability
     - MaxDurability
     - Owner
     - MaxEnergy
# Lag and Tps Drop
 - RevEnchants was tested with 200 players online and maintained 20 TPS while all three options to increase performance were enabled
 - **You have three options to increase performance:**
 ## Option 1
 - Reduce Lore Tool update
    - `Lore.yml` 
    - ![image](https://user-images.githubusercontent.com/25089437/156234034-5b8219df-7883-4996-825a-e6fecaa4e2d9.png)
    - require server restart
 ## Option 2
 - Reduce NBT requests
    - `Config.yml`
    - ![image](https://user-images.githubusercontent.com/25089437/156234472-05607d54-5ea4-4420-8ae6-00b09d6f5723.png)
    - require server restart
 ## Option 3
 - Reduce JackHammer blocks loop
    - `JackHammer.yml`
    - ![image](https://user-images.githubusercontent.com/25089437/156234595-0ac699f1-bf98-44fd-97d2-24e6a63850e6.png)
    - require server restart
 ## Option 4 (for FAWE)
 - This is very important if you have FastAsyncWorldEdit
 - Disable the options shown below: 
 - ![image](https://user-images.githubusercontent.com/25089437/156615482-8e95078a-7e84-4069-a991-e1efe3e2bab6.png)

# Permissions
 - RevEnchants.Admin
 - RevEnchants.AutoLevelUpTool
 - RevEnchants.Shards
 - RevEnchants.AutoRepair
 - RevEnchants.Repair
 - RevEnchants.Explosive
 - RevEnchants.JackHammer
 - RevEnchants.BigBang
 - RevEnchants.MeteorShower
 - RevEnchants.ThorHammer
 - RevEnchants.Laser
 - RevEnchants.Extract
 - RevEnchants.Withdraw.CurrencyID
 - example:
 - RevEnchants.Withdraw.RevToken
# Commands
 - `/Shards`
 - `/RevEnchants`
 - `/re help`
 - `/re shardslots player Amount`
 - `/re Enchantslots player Amount`
 - `/re Energy player Amount`
 - `/re Lostshard player id Amount`
 - `/re Shard player id level`
 - `/re buyEnchants player id level`
 - `/re Currency add CurrencyId player Amount`
 - `/re Currency set CurrencyId player Amount`
 - `/re Currency remove CurrencyId player Amount`
 - `/re Currency item CurrencyId player Amount`
 - `/re test EnchantsID BlocksAmount`
 - `/re SaveItem (hold item in hand)`
  - This command will save the item in `SetupItems.yml`
  - Then, you can copy it and use it to configure your configs
 - `/RevAutolevelup`
 - `/RevAutoRepair`
 - `/Extract Amount/all`
 - `/JackHammer`
 - `/MeteorShower`
 - `/BigBang`
 - `/Laser`
 - `/Explosive`
 - `/RevRepair`
 - `/RevMomentum`
 - *What was the command to use tokens?* 
 - It is in `Currency.yml` option commands
  - Ex.
  - `/token`
  - `/token player`
  - `/token Withdraw Amount`
  - `/token add player Amount`
  - `/token  set player Amount`
  - `/token remove player Amount`