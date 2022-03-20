`
***
Currency:
  Vault:
    Name: '&cdollar'
    Symbol: '&c$'
  '1': # to create new currency  just copy this and rename and change the number in order
    ID: RevToken  # this is what you use as a reference to the currency it's also case sensitive
    Name: '&cToken'
    Symbol: '&c❂'
    Item:
      Name: '&cTokens %Amount%'
      type:
        ==: org.bukkit.inventory.ItemStack
        type: MAGMA_CREAM
      Lore:
      - ' '
      - '&7Hint: right click while holding %Amount%'
      Glow: true
    Withdraw: true
    Commands:
    - token
    - tokens

  '2':
    ID: RevCoin
    Name: '&cCoin'
    Symbol: '&c✿'
    Item:
      Name: '&cCoin %Amount%'
      type:
        ==: org.bukkit.inventory.ItemStack
        type: DOUBLE_PLANT
      Lore:
      - ' '
      - '&7Hint: right click while holding %Amount%'
      Glow: true
    Withdraw: true
    Commands:
    - coin
    - cn
  '3': # I don't recommend using this option 
    ID: TokenManager  
    Placeholder: '%tm_tokens%'
    SetCommand: tm set %Player% %Amount%
    Name: '&cToken'
    Symbol: '&cTM'
    Item:
      Name: '&cTokenManager %Amount%'
      type:
        ==: org.bukkit.inventory.ItemStack
        type: STONE
      Lore:
      - '&6Extracted by &f%Player%'
      - ' '
      - '&7Hint: right click while holding %Amount%'
      Glow: true
    Withdraw: true
    Commands:
    - Ttoken
    - ttm
  '4':  # here how to create new currency
    ID: Gems
    Name: '&cGems'
    Symbol: '&c✿'
    Item:
      Name: '&cGems %Amount%'
      type:
        ==: org.bukkit.inventory.ItemStack
        type: DOUBLE_PLANT
      Lore:
      - ' '
      - '&7Hint: right click while holding %Amount%'
      Glow: true
    Withdraw: true
    Commands:
    - Gems
    
LastTimeCurrencySeconds: 60`
***

***
