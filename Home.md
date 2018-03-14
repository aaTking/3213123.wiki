# --------------------------------------------------
# EpicCraftingsPlus by Ajneb97 
# If you find bugs, please contact with me:
# https://www.spigotmc.org/members/ajneb97.43796/
# --------------------------------------------------
# I suggest you to use IDs instead of item names! Here you can find a list:
# IDs: http://www.minecraftinfo.com/idlist.htm
# Materials Link: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
# --------------------------------------------------
# -> decorative-menu-item / menu-previous-page-item / click-to-craft-item <- Name/ID of the item.
# -> firework-on-craft <- Set to true if you want to spawn a firework when a player craft an item on the plugins GUI. If not, set to false.
# -> block-ecraft-command <- This option works if you want to make specific Crafting Places with the /ecraft setplace command
# blocking the access to the /ecraft command.
# -> enable-categories <- Enable/Disable the Categories Inventory
# -> hide-craftings-with-permissions <- This will hide craftings with permissions if the player doesn't have the necessary permissions.
# -> workbench-attach <- If this option is enabled that means that all normal crafting tables will activate the EpicCraftings menu.
# POWDERS ARE NOT YET IMPLEMENTED!!
# -> powders-enabled <- This option works with the success-rate option on craftings. If this option is enabled, users will obtain powders when they
# fail crafting and item. Powders can be used to increase the probability of success of different craftings.
# -> powders-effect <- If this option is set to 5, that means that when using 1 powder, it will increase the success rate by 5%
# 
# -> Categories (id) <- Name/ID of the category item
# -> Categories (name) <- Custom Name of the category item
# -> Categories (lore) <- Custom Lore of the category item
# -> Categories (slot) <- Slot of the item on the Categories Inventory
# 
# -> Crafts (id) <- Name/ID of the item to craft.
# -> Crafts (name) <- Here you can set a custom name for the item. You can use color codes.
# -> Crafts (lore) <- Here you can set a custom lore for the item. You can use color codes. You can remove this section if you don't want
# a lore for the item. You can add more lines if you want.
# You can use the variable: %player% to add the name of the user who is crafting the item.
# -> Crafts (enchants) <- Names of the enchantments that the item will have with the level of the enchant respectively.
# Here you can find a list with all the enchantments: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html
# You can remove this section if you don't want enchantments for the item.
# -> Crafts (permission) <- Here you can add a custom permission to craft this item.
# -> Crafts (hide-flags) <- With this you can hide some ItemFlags like the attributes, enchants and more. You can find all the flags names here:
# https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
# -> Crafts (requires) <- Here you can set the items that the player will need to craft the original item.
# Each line means one different item and remember to add a ';' after the ID to set the amount of this item and optional, a name and a lore.
# For example if the 'requires option' have two lines ('264;15' and '266;10'), that means that the player will need 15 Diamonds and
# 10 Gold Ingots to craft the original item. You can put a maximum of 15 required items. 
# Just remember: 'id;amount;name;lore-line1;lore-line2;...;ENCHANTS:ENCHANTNAME1,level:ENCHANTNAME2,level' (This is just for the required items).
# -> Crafts (cooldown) <- Here you can set a cooldown (in seconds) for the item to craft.
# -> Crafts (command) <- Instead of giving an item, with this option you can execute a command to a player.
# -> Crafts (command-on-click) <- Here you can set a specific command that will execute from the console when a player right click the item.
# -> Crafts (command-wait) <- The amount of seconds the player need to wait to execute again the previous command.
# -> Crafts (hide-required-items-flags) <- If is set to true, the flags of the required items (enchantments, armor..) will be hidden.
# -> Crafts (success-rate) <- The probability of success of the item. If is set to 25 that means that there will be a 75% of chance to fail, and lose the items.
# -> Crafts (success-rate-failed-message) <- The message that will be sended to the player if he fails to create the item.
# -> Crafts (random) <- Here you can set different random crafts, so when using the items to craft, the user will receive a random craft already created.
# More info on the EpicCraftingsPlus page on Spigot.
# -> Crafts (extra-requires) <- If you want extra requirements for the item to be crafted.
# You can find a more specific tutorial on the plugin page.
# https://www.spigotmc.org/resources/epiccraftingsplus-fully-configurable-crafts-1-8-1-11.39967/
Config:
  decorative-menu-item: '160:3'
  menu-page-item: '262'
  click-to-craft-item: '61'
  craft-with-money-item: '351:10'
  firework-on-craft: true
  new-version-reminder: true
  block-ecraft-command: false
  enable-categories: true
  hide-craftings-with-permissions: true
  workbench-attach: false
  cooldown-notification-messages: true
  log-file:
    enabled: true
    clear-log-time: 7
  Categories:
    weapons_armor:
      id: '276'
      name: '&6&l炼制武器'
      lore:
      - '&0sword012'
      slot: 11
    wuqi:
      id: '276'
      name: '&6&l特殊武器'
      lore:
      - '&0sword014'
      slot: 12
    weapons2:
      id: '311'
      name: '&6&l炼制护甲'
      lore:
      - '&0armor012'
      - '&002armor012'
      slot: 13
    ddsdfsa:
      id: '311'
      name: '&6&l炼制战甲'
      lore:
      - '&002armor006'
      slot: 14
    weapons3:
      id: '414'
      name: '&6&l炼制宝石'
      lore:
      - '&0icco030'
      slot: 15
    weapons4:
      id: '291'
      name: '&6&l炼制手套'
      lore:
      - '&0tt000'
      slot: 20
    weapons5:
      id: '291'
      name: '&6&l炼制戒指'
      lore:
      - '&0jj001'
      slot: 22
    weapons6:
      id: '291'
      name: '&6&l炼制项链'
      lore:
      - '&0xx001'
      slot: 24
    weapons7:
      id: '291'
      name: '&6&l炼制雕纹'
      lore:
      - '&0dd008'
      slot: 29
    weapons8:
      id: '414'
      name: '&6&l炼制材料'
      lore:
      - '&0ico025'
      slot: 31
    qita:
      id: '414'
      name: '&6&l其它炼制'
      lore:
      - '&0ico033'
      slot: 33
  Crafts:
    黑风斧1:
      id: '276'
      amount: '1'
      name: '&7&l黑风斧&f[&b精致&f]'
      lore:
      - '&0sword023'
      - '&c需要等级: 50'
      - '&f物理攻击: +57'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&0&9&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&0&9&2&e'
      - '&d✡ &3被动技能: &7[&b余威&7]'
      - '&7 - 偶尔附加微量群伤'
      - ''
      - '&c物理攻击: &b+57 &7/ §d68 &7/ §692'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '276;1;&8黑风&7斧[破损];&0sword023;&e&o火灵聚集而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢2层&c离火魂;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;30;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制黑风斧
      extra-requires:
      - money,50000
    黑风斧2:
      id: '276'
      amount: '1'
      name: '&7&l黑风斧&f[&6传说&f]'
      lore:
      - '&0sword023'
      - '&c需要等级: 50'
      - '&6物理攻击: +92'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&0&9&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&0&9&2&e'
      - '&d✡ &3被动技能: &7[&b余威&7]'
      - '&7 - 偶尔附加微量群伤'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '276;1;&8黑风&7斧[破损];&0sword023;&e&o火灵聚集而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢2层&c离火魂;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 黑风剑3
      extra-requires:
      - money,50000
    玄木杖1:
      id: '284'
      amount: '1'
      name: '&b玄木杖&f[&b精致&f]'
      lore:
      - '&0rod011'
      - '&c需要等级: 50'
      - '&f法术强度: +129'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&0&9&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&0&9&2&e'
      - '&b仙源充能-1阶'
      - ''
      - '&c法术强度: &b+129 &7/ §d138 &7/ §6156'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b玄木杖[破损];&0rod011;&e&o黑风真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢2层&c黑风蜘蛛;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;30;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制玄木杖
      extra-requires:
      - money,50000
    玄木杖2:
      id: '284'
      amount: '1'
      name: '&b玄木杖&f[&6传说&f]'
      lore:
      - '&0rod011'
      - '&c需要等级: 50'
      - '&6法术强度: +156'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&0&9&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&0&9&2&e'
      - '&b仙源充能-1阶'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b玄木杖[破损];&0rod011;&e&o黑风真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢2层&c黑风蜘蛛;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 玄木杖3
      extra-requires:
      - money,50000
    玄铁锭:
      id: '414'
      amount: '1'
      name: '&7&l玄铁锭&f[合成材料]'
      lore:
      - '&0iccoo146'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 1080 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7玄铁粉末&f[合成材料];&0iccoo183;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 玄铁锭
      extra-requires:
      - money,500
    玄铁块:
      id: '414'
      amount: '1'
      name: '&7&l玄铁块&f[合成材料]'
      lore:
      - '&0iccoo180'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 64800 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;32;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 玄铁块
      extra-requires:
      - money,5000
    玄铁结晶:
      id: '414'
      amount: '1'
      name: '&6&l玄铁结晶&f[合成材料]'
      lore:
      - '&0iccoo193'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 3800000 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l玄铁块&f[合成材料];&0iccoo180;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 64800 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 99
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 玄铁结晶
      extra-requires:
      - money,50000
    玻璃1:
      id: '160:3'
      amount: '1'
      name: '&7'
      requires:
      - 160:15;2
      category: weapons8
    离火锭:
      id: '414'
      amount: '1'
      name: '&7&l离火锭&f[合成材料]'
      lore:
      - '&0iccoo208'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 1080 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7离火粉末&f[合成材料];&0iccoo192;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 离火锭
      extra-requires:
      - money,500
    离火块:
      id: '414'
      amount: '1'
      name: '&7&l离火块&f[合成材料]'
      lore:
      - '&0iccoo044'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 64800 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;32;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 离火块
      extra-requires:
      - money,5000
    离火结晶:
      id: '414'
      amount: '1'
      name: '&6&l离火结晶&f[合成材料]'
      lore:
      - '&0iccoo054'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 3800000 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l离火块&f[合成材料];&0iccoo044;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 64800 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 99
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 离火结晶
      extra-requires:
      - money,50000
    乙木锭:
      id: '414'
      amount: '1'
      name: '&7&l乙木锭&f[合成材料]'
      lore:
      - '&0iccoo116'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 1080 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 乙木锭
      extra-requires:
      - money,500
    乙木块:
      id: '414'
      amount: '1'
      name: '&7&l乙木块&f[合成材料]'
      lore:
      - '&0iccoo153'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 64800 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;32;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 乙木块
      extra-requires:
      - money,5000
    乙木结晶:
      id: '414'
      amount: '1'
      name: '&6&l乙木结晶&f[合成材料]'
      lore:
      - '&0iccoo132'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 3800000 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l乙木块&f[合成材料];&0iccoo153;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 64800 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 99
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 乙木结晶
      extra-requires:
      - money,50000
    玻璃2:
      id: '160:3'
      amount: '1'
      name: '&7'
      requires:
      - 160:15;2
      category: weapons8
    灵石锭:
      id: '414'
      amount: '1'
      name: '&7&l灵石锭&f[合成材料]'
      lore:
      - '&0iccoo149'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 1080 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 灵石锭
      extra-requires:
      - money,500
    灵石块:
      id: '414'
      amount: '1'
      name: '&7&l灵石块&f[合成材料]'
      lore:
      - '&0iccoo147'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 64800 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;32;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 灵石块
      extra-requires:
      - money,5000
    灵石结晶:
      id: '414'
      amount: '1'
      name: '&6&l灵石结晶&f[合成材料]'
      lore:
      - '&0iccoo167'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 3800000 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l灵石块&f[合成材料];&0iccoo147;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 64800 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 99
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 灵石结晶
      extra-requires:
      - money,50000
    雷霜锭:
      id: '414'
      amount: '1'
      name: '&7&l雷霜锭&f[合成材料]'
      lore:
      - '&0iccoo084'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 1080 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7雷霜粉末&f[合成材料];&0iccoo074;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 雷霜锭
      extra-requires:
      - money,500
    雷霜块:
      id: '414'
      amount: '1'
      name: '&7&l雷霜块&f[合成材料]'
      lore:
      - '&0iccoo083'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 64800 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;32;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 雷霜块
      extra-requires:
      - money,5000
    雷霜结晶:
      id: '414'
      amount: '1'
      name: '&6&l雷霜结晶&f[合成材料]'
      lore:
      - '&0iccoo082'
      - '&4装备分解得到'
      - '&7'
      - '&7能卖给武器店'
      - '&a店铺收购价 3800000 铜钱'
      - '&7炼化装备需要用到'
      unbreakable: 'false'
      requires:
      - 414;60;&7&l雷霜块&f[合成材料];&0iccoo083;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 64800 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 99
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 雷霜结晶
      extra-requires:
      - money,50000
    玻璃3:
      id: '160:3'
      amount: '1'
      name: '&7'
      requires:
      - 160:15;2
      category: weapons8
    丝绸2品:
      id: '171:13'
      amount: '1'
      name: '&2丝绸&7[&b2品&7]'
      lore:
      - '&0'
      - '&4非常漂亮的丝绸'
      - '&4用来做衣服再好不过了'
      - '&7'
      - '&a店铺收购价 1080 铜钱'
      - '&f也许炼制会用到一些'
      unbreakable: 'false'
      requires:
      - 171:11;60;&7丝绸&7[&f1品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 18 铜钱;&f也许炼制会用到一些
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 丝绸2品
      extra-requires:
      - money,500
    丝绸3品:
      id: '171:4'
      amount: '1'
      name: '&3丝绸&7[&63品&7]'
      lore:
      - '&0'
      - '&4非常漂亮的丝绸'
      - '&4用来做衣服再好不过了'
      - '&7'
      - '&a店铺收购价 64800 铜钱'
      - '&f也许炼制会用到一些'
      unbreakable: 'false'
      requires:
      - 171:13;60;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;32;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 丝绸3品
      extra-requires:
      - money,5000
    丝绸4品:
      id: '171:14'
      amount: '1'
      name: '&4丝绸&7[&c顶阶&7]'
      lore:
      - '&0'
      - '&4非常漂亮的丝绸'
      - '&4用来做衣服再好不过了'
      - '&7'
      - '&a店铺收购价 3800000 铜钱'
      - '&f也许炼制会用到一些'
      unbreakable: 'false'
      requires:
      - 171:4;60;&3丝绸&7[&63品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 64800 铜钱;&f也许炼制会用到一些
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons8
      success-rate: 99
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 丝绸4品
      extra-requires:
      - money,50000
    农场困难炼制护臂:
      id: '291:24'
      amount: '1'
      name: '&9&6霸天护臂&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 20'
      - ''
      - '&e经过一翻炼制的护臂'
      - '&3散发着迷人的光泽'
      - '&0xx034'
      - '&5分解可得到 50 玄铁粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &b+7 &7/ §d9 &7/ §615'
      - '&b真气护体: &7+1'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6生绣的霸天护臂;&e&o已经生锈,看起来没什么大用;&3&o也许你可以试着将它炼制一翻;&0xx034;&a店铺收购价 300 铜钱;&a装备出处:
        &e牛家村农场困难模式;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons4
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 农场困难炼制护臂
      extra-requires:
      - money,5000
    农场困难炼制护臂2:
      id: '291:24'
      amount: '1'
      name: '&9&6霸天护臂§f[§6传说§f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 20'
      - ''
      - '&e经过一翻炼制的护臂'
      - '&3散发着迷人的光泽'
      - '&0xx034'
      - '&5分解可得到 50 玄铁粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: §615'
      - '&b真气护体: &7+1'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6生绣的霸天护臂;&e&o已经生锈,看起来没什么大用;&3&o也许你可以试着将它炼制一翻;&0xx034;&a店铺收购价 300 铜钱;&a装备出处:
        &e牛家村农场困难模式;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons4
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 农场困难炼制护臂3
      extra-requires:
      - money,6000
    农场英雄掉落项链:
      id: '291:25'
      amount: '1'
      name: '&9&c红宝石&3项链&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 20'
      - ''
      - '&e经过一翻炼制的项链'
      - '&3散发着迷人的光泽'
      - '&0xx001'
      - '&5分解可得到 50 玄铁粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &b+2-5 &7/ §d3-9 &7/ §64-15'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c红宝石&3项链;&e&o已经生锈,看起来没什么大用;&3&o也许你可以试着将它炼制一翻;&0xx001;&a店铺收购价
        300 铜钱;&a装备出处: &e牛家村农场&c英雄模式;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons6
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 农场炼制红宝石项链
      extra-requires:
      - money,5000
    农场英雄掉落项链2:
      id: '291:25'
      amount: '1'
      name: '&9&c红宝石&3项链§f[§6传说§f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 20'
      - ''
      - '&e经过一翻炼制的项链'
      - '&3散发着迷人的光泽'
      - '&0xx001'
      - '&5分解可得到 50 玄铁粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: §64-15'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c红宝石&3项链;&e&o已经生锈,看起来没什么大用;&3&o也许你可以试着将它炼制一翻;&0xx001;&a店铺收购价
        300 铜钱;&a装备出处: &e牛家村农场&c英雄模式;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons6
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 农场英雄掉落项链3
      extra-requires:
      - money,6000
    封印的白骨雕纹:
      id: '291:26'
      amount: '1'
      name: '&9&f白骨&c雕纹&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 40'
      - ''
      - '&0dd011'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹,对抗高攻boss首选'
      - '&0'
      - '&5分解可得到 50 乙木粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+2'
      - '&b真气护体: &7+1'
      - ''
      - '&c伤害穿透: &b+2 &7/ §d2 &7/ §62-4'
      - '&c真气护体: &b+1 &7/ §d2 &7/ §63'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '291:26;1;§7白骨雕纹§f[被封印];§0dd011;§3可炼化;§a店铺收购价 1380 铜钱;§e装备出处: §f白骨洞二层白骨魂;UNBREAKABLE:true'
      - 414;1;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;32;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons7
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 封印的白骨雕纹
      extra-requires:
      - money,6000
    白骨雕纹传说:
      id: '291:26'
      amount: '1'
      name: '&9&f白骨&c雕纹&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 40'
      - ''
      - '&0dd011'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹,对抗高攻boss首选'
      - '&0'
      - '&5分解可得到 50 乙木粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+2-4'
      - '&b真气护体: &7+3'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&7白骨雕纹&f[被封印];&0dd011;&3可炼化;&a店铺收购价 1380 铜钱;&e装备出处: &f白骨洞二层白骨魂;UNBREAKABLE:true'
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons7
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 封印的白骨雕纹3
      extra-requires:
      - money,6000
    白罗门战甲:
      id: '311'
      amount: '1'
      name: '&b白骨罗门战甲&f[&b精致&f]'
      lore:
      - '&0sword019'
      - '&c生命值: +472'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: &b+472 &7/ §d556 &7/ §6944'
      - ''
      - '(2)&b生命值: &b+357 &7/ §d428 &7/ §6714'
      - '(2)&b法术强度: &b+12 &7/ §d16 &7/ §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&7白骨罗门战甲&f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;&a店铺收购价 300 铜钱;&a装备出处:
        &e白骨洞1-2层精英;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 白罗门战甲
      extra-requires:
      - money,8000
    白罗门战甲传说1:
      id: '311'
      amount: '1'
      name: '&b白骨罗门战甲&f[&6传说&f]'
      lore:
      - '&0sword019'
      - '&c生命值: +714'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: §6944'
      - ''
      - '(2)&b生命值: §6714'
      - '(2)&b法术强度: §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&7白骨罗门战甲&f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;&a店铺收购价 300 铜钱;&a装备出处:
        &e白骨洞1-2层精英;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;4;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 白罗门战甲3
      extra-requires:
      - money,8000
    白罗门护腿:
      id: '312'
      amount: '1'
      name: '&b白骨罗门护腿&f[&b精致&f]'
      lore:
      - '&0sword019'
      - '&c生命值: +472'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: &b+472 &7/ §d556 &7/ §6944'
      - ''
      - '(2)&b生命值: &b+357 &7/ §d428 &7/ §6714'
      - '(2)&b法术强度: &b+12 &7/ §d16 &7/ §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '312;1;&7白骨罗门护腿&f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;&a店铺收购价 300 铜钱;&a装备出处:
        &e白骨洞3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 白罗门护腿
      extra-requires:
      - money,8000
    白罗门护腿传说1:
      id: '312'
      amount: '1'
      name: '&b白骨罗门护腿&f[&6传说&f]'
      lore:
      - '&0sword019'
      - '&c生命值: +714'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: §6944'
      - ''
      - '(2)&b生命值: §6714'
      - '(2)&b法术强度: §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '312;1;&7白骨罗门护腿&f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;&a店铺收购价 300 铜钱;&a装备出处:
        &e白骨洞3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;4;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 白罗门护腿3
      extra-requires:
      - money,8000
    白罗门战靴:
      id: '313'
      amount: '1'
      name: '&b白骨罗门战靴&f[&b精致&f]'
      lore:
      - '&0sword019'
      - '&c生命值: +472'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: &b+472 &7/ §d556 &7/ §6944'
      - ''
      - '(2)&b生命值: &b+357 &7/ §d428 &7/ §6714'
      - '(2)&b法术强度: &b+12 &7/ §d16 &7/ §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&7白骨罗门战靴&f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;&a店铺收购价 300 铜钱;&a装备出处:
        &e白骨洞4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 白罗门战靴
      extra-requires:
      - money,8000
    白罗门战靴传说1:
      id: '313'
      amount: '1'
      name: '&b白骨罗门战靴&f[&6传说&f]'
      lore:
      - '&0sword019'
      - '&c生命值: +714'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: §6944'
      - ''
      - '(2)&b生命值: §6714'
      - '(2)&b法术强度: §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&7白骨罗门战靴&f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;&a店铺收购价 300 铜钱;&a装备出处:
        &e白骨洞4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;4;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 白罗门战靴3
      extra-requires:
      - money,8000
    白罗门头盔:
      id: '280'
      amount: '1'
      name: '&b白骨罗门头盔&f[&b精致&f]'
      lore:
      - §0title011
      - '&c生命值: +472'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: &b+472 &7/ §d556 &7/ §6944'
      - ''
      - '(2)&b生命值: &b+357 &7/ §d428 &7/ §6714'
      - '(2)&b法术强度: &b+12 &7/ §d16 &7/ §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '310;1;§7白骨罗门称号§f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;§3炼化后成为称号;&a店铺收购价 300
        铜钱;&a装备出处: &e白骨洞5层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 白罗门头盔
      extra-requires:
      - money,8000
    白罗门头盔传说1:
      id: '280'
      amount: '1'
      name: '&b白骨罗门头盔&f[&6传说&f]'
      lore:
      - §0title011
      - '&c生命值: +714'
      - '&0sword019'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&a&o随机出现以下一种 纯生命/生命+法强'
      - '(1)&c生命值: §6944'
      - ''
      - '(2)&b生命值: §6714'
      - '(2)&b法术强度: §624'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '310;1;§7白骨罗门称号§f[损坏];&0armor075;&f生命值: +123;&0;&3可炼化;§3炼化后成为称号;&a店铺收购价 300
        铜钱;&a装备出处: &e白骨洞5层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;4;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;120;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 白罗门头盔3
      extra-requires:
      - money,8000
    经验丹小:
      id: '414'
      amount: '1'
      name: '&e★&d经验丹&7(小)&e★'
      lore:
      - '&0ico011'
      - '&c天地精华集于一体'
      - '&c服用后可增加小量经验值'
      - '&3'
      - '&a店铺收购价 100 铜钱'
      - '&7增加 920 经验值'
      unbreakable: 'false'
      requires:
      - 414;3;&7皮毛&7[&f坚硬的皮&7];&0iccoo194;&4人皮还是动物皮??;&4看起来非常恐怖...;&7;&a店铺收购价 35 铜钱;&f也许炼制会用到一些
      - 414;1;&b完整的皮&7[&f坚硬的皮&7];&0iccoo136;&4人皮还是动物皮??;&4看起来非常恐怖...;&7;&a店铺收购价 275
        铜钱;&f也许炼制会用到一些
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;8;&7雷霜粉末&f[合成材料];&0iccoo074;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - 171:11;8;&7丝绸&7[&f1品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 18 铜钱;&f也许炼制会用到一些
      - 414;8;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - 414;8;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - 414;8;&7离火粉末&f[合成材料];&0iccoo192;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - 414;8;&7玄铁粉末&f[合成材料];&0iccoo183;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      category: qita
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,5000
    小小经验丹:
      id: '414'
      amount: '1'
      name: '&e★&d经验丹&7(微)&e★'
      lore:
      - '&0ico011'
      - '&c天地精华集于一体'
      - '&c服用后可增加微量经验值'
      - '&3'
      - '&a店铺收购价 100 铜钱'
      - '&7增加 320 经验值'
      unbreakable: 'false'
      requires:
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&7撩牙&7[&f坚硬的牙&7];&0ico101;&4人还是动物撩牙??;&4看起来非常恐怖...;&7;&a店铺收购价 35 铜钱;&f也许炼制会用到一些
      - 414;3;&7破烂的衣物&7[&f破碎&7];&0ico091;&4应该说是破烂的布条...;&4已经看不出是不是衣服了.;&7;&a店铺收购价
        28 铜钱;&f也许炼制会用到一些
      - 352;3;&7折断的白骨&7[&f破碎&7];&0;&4没什么大用,可以卖点钱吧!;&7;&a店铺收购价 22 铜钱
      - 366;5;&7叫花鸡&7[&f流口水&7];&0;&4酥脆里嫩,非常好吃!;&7;&a店铺收购价 15 铜钱;&7能恢复大量体力
      category: qita
      success-rate: 85
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,2000
    2级红宝石:
      id: '414'
      amount: '1'
      name: '&7*&4精致的红水晶&7*'
      lore:
      - '&0ico072'
      - '&7物理攻击: +15'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;11;&7*&4破碎的红水晶&7*;&0ico068;&7物理攻击: +10;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,15000
    3级红宝石:
      id: '414'
      amount: '1'
      name: '&7*&4完整的红水晶&7*'
      lore:
      - '&0icco065'
      - '&7物理攻击: +30'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;10;&7*&4精致的红水晶&7*;&0ico072;&7物理攻击: +15;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,56000
    4级红宝石:
      id: '414'
      amount: '1'
      name: '&7*&4无瑕的红水晶&7*'
      lore:
      - '&0icco040'
      - '&7物理攻击: +40'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;4;&7*&4完整的红水晶&7*;&0icco065;&7物理攻击: +30;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,270000
    5级红宝石:
      id: '414'
      amount: '1'
      name: '&7*&4完美的红水晶&7*'
      lore:
      - '&0icco030'
      - '&7物理攻击: +50'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;2;&7*&4无瑕的红水晶&7*;&0icco040;&7物理攻击: +40;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,650000
    2级蓝宝石:
      id: '414'
      amount: '1'
      name: '&7*&b精致的蓝水晶&7*'
      lore:
      - '&0ico070'
      - '&7法术强度: +32'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;11;&7*&b破碎的蓝水晶&7*;&0ico069;&7法术强度: +21;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,15000
    3级蓝宝石:
      id: '414'
      amount: '1'
      name: '&7*&b完整的蓝水晶&7*'
      lore:
      - '&0ico071'
      - '&7法术强度: +64'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;10;&7*&b精致的蓝水晶&7*;&0ico070;&7法术强度: +32;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,56000
    4级蓝宝石:
      id: '414'
      amount: '1'
      name: '&7*&b无瑕的蓝水晶&7*'
      lore:
      - '&0icco001'
      - '&7法术强度: +83'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;4;&7*&b完整的蓝水晶&7*;&0ico071;&7法术强度: +64;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,270000
    5级蓝宝石:
      id: '414'
      amount: '1'
      name: '&7*&b完美的蓝水晶&7*'
      lore:
      - '&0icco027'
      - '&7法术强度: +106'
      - '&7'
      - '&8可在天墉城镶嵌'
      unbreakable: 'false'
      requires:
      - '414;2;&7*&b无瑕的蓝水晶&7*;&0icco001;&7法术强度: +83;&7;&8可在天墉城镶嵌'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons3
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,650000
    女娲石2:
      id: '414'
      amount: '1'
      name: '&e★&d&l女娲石结晶&e★&7[&c绝迹&7]'
      lore:
      - '&0icco050'
      - '&b'
      - '&e女娲石10份炼化而成'
      - '&e世间绝品!!'
      - '&b'
      - '&a店铺不收购,买不起'
      - '&7可炼化顶级装备'
      unbreakable: 'false'
      requires:
      - 414;10;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: qita
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,50000
    宠物丹1:
      id: '414'
      amount: '1'
      name: '&e神兽粮食'
      lore:
      - '&0iccoo135'
      - '&3宠物经验:+2500'
      - '&7天墉城宠物店可喂食'
      enchants:
      - ARROW_INFINITE;666
      hide-flags:
      - HIDE_ENCHANTS
      - HIDE_ATTRIBUTES
      unbreakable: 'false'
      requires:
      - 414;1;&7*&e1级兽丹&7*;&0icco125;&b圆润有光泽,不可多得的炼丹材料;&7分解宠物得到;&7;&a店铺收购价 1500 铜钱
      - '414;10;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - '434;10;&b仙风散&7[&f大&7];&0ico055;&b法力回复: 100;&7;&a店铺收购价 10 铜钱;&7能恢复大量法力值'
      - 260;3;&6冰糖葫芦&7[&f甜甜的&7];&0;&4很好吃,酸酸甜甜;&7;&a店铺收购价 5 铜钱;&7能恢复少量体力
      - 414;3;&7撩牙&7[&f坚硬的牙&7];&0ico101;&4人还是动物撩牙??;&4看起来非常恐怖...;&7;&a店铺收购价 35 铜钱;&f也许炼制会用到一些
      category: qita
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: coggedpet giveexp 2500 %player%
      extra-requires:
      - money,500
    宠物丹2:
      id: '414'
      amount: '1'
      name: '&e神兽粮食'
      lore:
      - '&0iccoo135'
      - '&3宠物经验:+3500'
      - '&7天墉城宠物店可喂食'
      enchants:
      - ARROW_INFINITE;666
      hide-flags:
      - HIDE_ENCHANTS
      - HIDE_ATTRIBUTES
      unbreakable: 'false'
      requires:
      - 414;1;&e★&d经验丹&7(微)&e★;&0ico011;&c天地精华集于一体;&c服用后可增加微量经验值;&3;&a店铺收购价 100 铜钱;&7增加
        320 经验值
      - 414;1;&7*&e1级兽丹&7*;&0icco125;&b圆润有光泽,不可多得的炼丹材料;&7分解宠物得到;&7;&a店铺收购价 1500 铜钱
      - '414;10;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 260;3;&6冰糖葫芦&7[&f甜甜的&7];&0;&4很好吃,酸酸甜甜;&7;&a店铺收购价 5 铜钱;&7能恢复少量体力
      - 414;3;&7撩牙&7[&f坚硬的牙&7];&0ico101;&4人还是动物撩牙??;&4看起来非常恐怖...;&7;&a店铺收购价 35 铜钱;&f也许炼制会用到一些
      category: qita
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: coggedpet giveexp 3500 %player%
      extra-requires:
      - money,500
    宠物丹3:
      id: '414'
      amount: '1'
      name: '&e神兽粮食'
      lore:
      - '&0iccoo135'
      - '&3宠物经验:+32000'
      - '&7天墉城宠物店可喂食'
      enchants:
      - ARROW_INFINITE;666
      hide-flags:
      - HIDE_ENCHANTS
      - HIDE_ATTRIBUTES
      unbreakable: 'false'
      requires:
      - 414;1;&7*&e2级兽丹&7*;&0icco126;&b圆润有光泽,不可多得的炼丹材料;&7分解宠物得到;&7;&a店铺收购价 1500 铜钱
      - 414;1;&e★&d经验丹&7(小)&e★;&0ico011;&c天地精华集于一体;&c服用后可增加小量经验值;&3;&a店铺收购价 100 铜钱;&7增加
        920 经验值
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: qita
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: coggedpet giveexp 32000 %player%
      extra-requires:
      - money,5000
    2级兽丹:
      id: '414'
      amount: '1'
      name: '&7*&e2级兽丹&7*'
      lore:
      - '&0icco126'
      - '&b圆润有光泽,不可多得的炼丹材料'
      - '&7分解宠物得到'
      - '&7'
      - '&a店铺收购价 1500 铜钱'
      unbreakable: 'false'
      requires:
      - 414;8;&7*&e1级兽丹&7*;&0icco125;&b圆润有光泽,不可多得的炼丹材料;&7分解宠物得到;&7;&a店铺收购价 1500 铜钱
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&b完整的皮&7[&f坚硬的皮&7];&0iccoo136;&4人皮还是动物皮??;&4看起来非常恐怖...;&7;&a店铺收购价 275
        铜钱;&f也许炼制会用到一些
      category: qita
      success-rate: 90
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 2级兽丹
      extra-requires:
      - money,500
    宠物丹4:
      id: '414'
      amount: '1'
      name: '&e神兽粮食'
      lore:
      - '&0iccoo135'
      - '&3宠物经验:+50'
      - '&7天墉城宠物店可喂食'
      enchants:
      - ARROW_INFINITE;666
      hide-flags:
      - HIDE_ENCHANTS
      - HIDE_ATTRIBUTES
      unbreakable: 'false'
      requires:
      - '414;5;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 392;32
      - 424;1
      - 260;2;&6冰糖葫芦&7[&f甜甜的&7];&0;&4很好吃,酸酸甜甜;&7;&a店铺收购价 5 铜钱;&7能恢复少量体力
      category: qita
      success-rate: 85
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: coggedpet giveexp 50 %player%
      extra-requires:
      - money,50
    宠物丹5:
      id: '414'
      amount: '1'
      name: '&e神兽粮食'
      lore:
      - '&0iccoo135'
      - '&3宠物经验:+100'
      - '&7天墉城宠物店可喂食'
      enchants:
      - ARROW_INFINITE;666
      hide-flags:
      - HIDE_ENCHANTS
      - HIDE_ATTRIBUTES
      unbreakable: 'false'
      requires:
      - '414;10;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 357;20;&6桂花糕&7[&f香喷喷&7];&0;&4又香又甜;&7;&a店铺收购价 5 铜钱;&7能恢复少量体力
      - '414;20;&6包子&7[&f热腾腾&7];&0icco141;&4生命回复: 13;&7;&a店铺收购价 5 铜钱;&7能恢复一些生命值'
      - 414;5;&7撩牙&7[&f坚硬的牙&7];&0ico101;&4人还是动物撩牙??;&4看起来非常恐怖...;&7;&a店铺收购价 35 铜钱;&f也许炼制会用到一些
      category: qita
      success-rate: 80
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: coggedpet giveexp 100 %player%
      extra-requires:
      - money,200
    速度指环:
      id: '291:23'
      amount: '1'
      name: '&9疾风戒指&f[&4珍品&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 40'
      - ''
      - '&e拥有风一般的手速'
      - '&0jj033'
      - ''
      - '&9移动速度: &7+3%'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons5
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 速度指环
      extra-requires:
      - money,15000
    皇灵项链1:
      id: '291:25'
      amount: '1'
      name: '&9&4皇灵&3项链&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 40'
      - ''
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&0xx039'
      - '&5分解可得到 50 灵石粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &b+4-7 &7/ §d5-10 &7/ §67-17'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c皇灵&3项链;&e&o年代久远到几百年...;&3&o可炼制;&0xx039;&a店铺收购价 300 铜钱;&a装备出处:
        &e万神冢皇灵;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;3;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;28;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons6
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制皇灵项链
      extra-requires:
      - money,10000
    皇灵项链2:
      id: '291:25'
      amount: '1'
      name: '&9&c皇灵&3项链&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 40'
      - ''
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&0xx039'
      - '&5分解可得到 50 灵石粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &6+7-17'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c皇灵&3项链;&e&o年代久远到几百年...;&3&o可炼制;&0xx039;&a店铺收购价 300 铜钱;&a装备出处:
        &e万神冢皇灵;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons6
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 皇灵项链3
      extra-requires:
      - money,20000
    火灵护臂1:
      id: '291:24'
      amount: '1'
      name: '&9&6火灵护臂&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 45'
      - ''
      - '&e&o白熊精魂力附着'
      - '&e&o能打出强劲的力道'
      - '&0tt033'
      - '&5分解可得到 50 灵石粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+8-12'
      - '&b真气护体: &7+2'
      - ''
      - '&c伤害穿透: &b+8-12 &7/ §d10-15 &7/ §613-18'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c火灵护臂;&e&o白熊聚气时使用;&e&o不过好像已经损坏严重;&3&o可炼制;&0tt033;&a店铺收购价 300
        铜钱;&a装备出处: &e万神冢1层&c白熊精;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;3;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;28;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons4
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制火灵护臂
      extra-requires:
      - money,10000
    火灵护臂2:
      id: '291:24'
      amount: '1'
      name: '&9&6火灵护臂&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 45'
      - ''
      - '&e&o白熊精魂力附着'
      - '&e&o能打出强劲的力道'
      - '&0tt033'
      - '&5分解可得到 50 灵石粉末'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &6+13-18'
      - '&b真气护体: &6+3'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c火灵护臂;&e&o白熊聚气时使用;&e&o不过好像已经损坏严重;&3&o可炼制;&0tt033;&a店铺收购价 300
        铜钱;&a装备出处: &e万神冢1层&c白熊精;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons4
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 火灵护臂3
      extra-requires:
      - money,20000
    黑风令牌:
      id: '414'
      amount: '1'
      name: '&d黑风洞府令'
      lore:
      - '&0ico114'
      - '&6&o交给黑风小道可开启第四层'
      enchants:
      - FIRE_ASPECT;1
      unbreakable: 'false'
      requires:
      - '414;1;&d黑风洞府令&c[玄];&0ico114;&e&o黑风洞四层开启令牌;&e&o分别为玄、黄、地;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢1-3层&c守卫;&a;&6&o收集三个炼制成整块;&6&o交给黑风小道可开启第四层'
      - '414;1;&d黑风洞府令&c[黄];&0ico114;&e&o黑风洞四层开启令牌;&e&o分别为玄、黄、地;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢1-3层&c守卫;&a;&6&o收集三个炼制成整块;&6&o交给黑风小道可开启第四层'
      - '414;1;&d黑风洞府令&c[地];&0ico114;&e&o黑风洞四层开启令牌;&e&o分别为玄、黄、地;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢1-3层&c守卫;&a;&6&o收集三个炼制成整块;&6&o交给黑风小道可开启第四层'
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;2;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      category: qita
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      extra-requires:
      - money,20000
    黑风戒指:
      id: '291:23'
      amount: '1'
      name: '&9黑风戒指&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 50'
      - ''
      - '&e&o妖魂附着,黑光晃眼'
      - '&0xx020'
      - '&5分解可得到 50 灵石粉末'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &b+2-10 &7/ §d3-13 &7/ §65-20'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d黑风戒指&f[损坏];&0xx020;&e&o黑光发亮,可惜损坏了;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e黑风洞4层&c守卫;UNBREAKABLE:true'
      - 414;6;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;30;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons5
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制黑风戒指
      extra-requires:
      - money,30000
    黑风戒指2:
      id: '291:23'
      amount: '1'
      name: '&9黑风戒指&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 50'
      - ''
      - '&e&o妖魂附着,黑光晃眼'
      - '&0xx020'
      - '&5分解可得到 50 灵石粉末'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &6+5-20'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d黑风戒指&f[损坏];&0xx020;&e&o黑光发亮,可惜损坏了;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e黑风洞4层&c守卫;UNBREAKABLE:true'
      - 414;6;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;56;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons5
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 黑风戒指3
      extra-requires:
      - money,50000
    寒风头盔1:
      id: '310'
      amount: '1'
      name: '&7寒风帽&f[&b精致&f]'
      lore:
      - '&0armor019'
      - '&001armor009'
      - '&c生命值: +575'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o寒星遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '310;1;&7寒风帽&f[损坏];&0armor019;&001armor009;&f生命值: +153;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        500 铜钱;&a装备出处: &e寒风洞1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制寒风头盔
      extra-requires:
      - money,80000
    寒风头盔2:
      id: '310'
      amount: '1'
      name: '&7寒风帽&f[&6传说&f]'
      lore:
      - '&0armor019'
      - '&001armor009'
      - '&c生命值: +1400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '310;1;&7寒风帽&f[损坏];&0armor019;&001armor009;&f生命值: +153;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        500 铜钱;&a装备出处: &e寒风洞1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;7;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 寒风头盔3
      extra-requires:
      - money,230000
    寒风战甲1:
      id: '311'
      amount: '1'
      name: '&7寒风战甲&f[&b精致&f]'
      lore:
      - '&0armor019'
      - '&002armor009'
      - '&c生命值: +575'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o寒星遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '311;1;&7寒风战甲&f[损坏];&0armor019;&002armor009;&f生命值: +153;&0;&3可炼化;&a店铺收购价 500
        铜钱;&a装备出处: &e寒风洞2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制寒风战甲
      extra-requires:
      - money,80000
    寒风战甲2:
      id: '311'
      amount: '1'
      name: '&7寒风战甲&f[&6传说&f]'
      lore:
      - '&0armor019'
      - '&002armor009'
      - '&c生命值: +1400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '311;1;&7寒风战甲&f[损坏];&0armor019;&002armor009;&f生命值: +153;&0;&3可炼化;&a店铺收购价 500
        铜钱;&a装备出处: &e寒风洞2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;7;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 寒风战甲3
      extra-requires:
      - money,230000
    寒风护腿1:
      id: '312'
      amount: '1'
      name: '&7寒风护腿&f[&b精致&f]'
      lore:
      - '&0armor019'
      - '&003armor009'
      - '&c生命值: +575'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o寒星遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '312;1;&7寒风护腿&f[损坏];&0armor019;&003armor009;&f生命值: +153;&0;&3可炼化;&a店铺收购价 500
        铜钱;&a装备出处: &e寒风洞3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制寒风护腿
      extra-requires:
      - money,80000
    寒风护腿2:
      id: '312'
      amount: '1'
      name: '&7寒风护腿&f[&6传说&f]'
      lore:
      - '&0armor019'
      - '&003armor009'
      - '&c生命值: +1400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '312;1;&7寒风护腿&f[损坏];&0armor019;&003armor009;&f生命值: +153;&0;&3可炼化;&a店铺收购价 500
        铜钱;&a装备出处: &e寒风洞3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;7;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 寒风护腿3
      extra-requires:
      - money,230000
    寒风战靴1:
      id: '313'
      amount: '1'
      name: '&7寒风战靴&f[&b精致&f]'
      lore:
      - '&0armor019'
      - '&004armor009'
      - '&c生命值: +575'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o寒星遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&7寒风战靴&f[损坏];&0armor019;&004armor009;&f生命值: +153;&0;&3可炼化;&a店铺收购价 500
        铜钱;&a装备出处: &e寒风洞4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制寒风战靴
      extra-requires:
      - money,80000
    寒风战靴2:
      id: '313'
      amount: '1'
      name: '&7寒风战靴&f[&6传说&f]'
      lore:
      - '&0armor019'
      - '&004armor009'
      - '&c生命值: +1400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&7寒风战靴&f[损坏];&0armor019;&004armor009;&f生命值: +153;&0;&3可炼化;&a店铺收购价 500
        铜钱;&a装备出处: &e寒风洞4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;7;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 寒风战靴3
      extra-requires:
      - money,230000
    古月头盔1:
      id: '310'
      amount: '1'
      name: '&b古月帽&f[&b精致&f]'
      lore:
      - '&0armor026'
      - '&001armor010'
      - '&c生命值: +756'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '310;1;&b古月帽&f[损坏];&0armor026;&001armor010;&f生命值: +183;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        800 铜钱;&a装备出处: &e古月谷1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制古月头盔
      extra-requires:
      - money,250000
    古月头盔2:
      id: '310'
      amount: '1'
      name: '&b古月帽&f[&6传说&f]'
      lore:
      - '&0armor026'
      - '&001armor010'
      - '&c生命值: +1900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '310;1;&b古月帽&f[损坏];&0armor026;&001armor010;&f生命值: +183;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        800 铜钱;&a装备出处: &e古月谷1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 古月头盔3
      extra-requires:
      - money,500000
    古月战甲1:
      id: '311'
      amount: '1'
      name: '&b古月战甲&f[&b精致&f]'
      lore:
      - '&0armor026'
      - '&002armor010'
      - '&c生命值: +756'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&b古月战甲&f[损坏];&0armor026;&002armor010;&f生命值: +183;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e古月谷2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制古月战甲
      extra-requires:
      - money,250000
    古月战甲2:
      id: '311'
      amount: '1'
      name: '&b古月战甲&f[&6传说&f]'
      lore:
      - '&0armor026'
      - '&002armor010'
      - '&c生命值: +1900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&b古月战甲&f[损坏];&0armor026;&002armor010;&f生命值: +183;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e古月谷2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 古月战甲3
      extra-requires:
      - money,500000
    古月护腿1:
      id: '312'
      amount: '1'
      name: '&b古月护腿&f[&b精致&f]'
      lore:
      - '&0armor026'
      - '&003armor010'
      - '&c生命值: +756'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '312;1;&b古月护腿&f[损坏];&0armor026;&003armor010;&f生命值: +183;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e古月谷3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制古月护腿
      extra-requires:
      - money,250000
    古月护腿2:
      id: '312'
      amount: '1'
      name: '&b古月护腿&f[&6传说&f]'
      lore:
      - '&0armor026'
      - '&003armor010'
      - '&c生命值: +1900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '312;1;&b古月护腿&f[损坏];&0armor026;&003armor010;&f生命值: +183;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e古月谷3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 古月护腿3
      extra-requires:
      - money,500000
    古月鞋1:
      id: '313'
      amount: '1'
      name: '&b古月战靴&f[&b精致&f]'
      lore:
      - '&0armor026'
      - '&004armor010'
      - '&c生命值: +756'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&b古月战靴&f[损坏];&0armor026;&004armor010;&f生命值: +183;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e古月谷4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制古月鞋
      extra-requires:
      - money,250000
    古月鞋2:
      id: '313'
      amount: '1'
      name: '&b古月战靴&f[&6传说&f]'
      lore:
      - '&0armor026'
      - '&004armor010'
      - '&c生命值: +1900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&b古月战靴&f[损坏];&0armor026;&004armor010;&f生命值: +183;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e古月谷4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 古月战靴3
      extra-requires:
      - money,500000
    风幻头1:
      id: '310'
      amount: '1'
      name: '&5风幻帽&f[&b精致&f]'
      lore:
      - '&0armor038'
      - '&001armor012'
      - '&c生命值: +1087'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '310;1;&5风幻帽&f[损坏];&0armor038;&001armor012;&f生命值: +201;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        800 铜钱;&a装备出处: &e风幻谷1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;9;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制风幻头
      extra-requires:
      - money,400000
    风幻头2:
      id: '310'
      amount: '1'
      name: '&5风幻帽&f[&6传说&f]'
      lore:
      - '&0armor038'
      - '&001armor012'
      - '&c生命值: +2400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '310;1;&5风幻帽&f[损坏];&0armor038;&001armor012;&f生命值: +201;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        800 铜钱;&a装备出处: &e风幻谷1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 风幻头盔3
      extra-requires:
      - money,800000
    风幻胸1:
      id: '311'
      amount: '1'
      name: '&5风幻战甲&f[&b精致&f]'
      lore:
      - '&0armor038'
      - '&002armor012'
      - '&c生命值: +1087'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&5风幻战甲&f[损坏];&0armor038;&002armor012;&f生命值: +201;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e风幻谷2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;9;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制风幻胸
      extra-requires:
      - money,400000
    风幻胸2:
      id: '311'
      amount: '1'
      name: '&5风幻战甲&f[&6传说&f]'
      lore:
      - '&0armor038'
      - '&002armor012'
      - '&c生命值: +2400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&5风幻战甲&f[损坏];&0armor038;&002armor012;&f生命值: +201;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e风幻谷2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 风幻战甲3
      extra-requires:
      - money,800000
    风幻腿1:
      id: '312'
      amount: '1'
      name: '&5风幻护腿&f[&b精致&f]'
      lore:
      - '&0armor038'
      - '&003armor012'
      - '&c生命值: +1087'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '312;1;&5风幻护腿&f[损坏];&0armor038;&003armor012;&f生命值: +201;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e风幻谷3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;9;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制风幻腿
      extra-requires:
      - money,400000
    风幻腿2:
      id: '312'
      amount: '1'
      name: '&5风幻护腿&f[&6传说&f]'
      lore:
      - '&0armor038'
      - '&003armor012'
      - '&c生命值: +2400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '312;1;&5风幻护腿&f[损坏];&0armor038;&003armor012;&f生命值: +201;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e风幻谷3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 风幻护腿3
      extra-requires:
      - money,800000
    风幻鞋1:
      id: '313'
      amount: '1'
      name: '&5风幻战靴&f[&b精致&f]'
      lore:
      - '&0armor038'
      - '&004armor012'
      - '&c生命值: +1087'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o千幻遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&5风幻战靴&f[损坏];&0armor038;&004armor012;&f生命值: +201;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e风幻谷4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;9;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制风幻鞋
      extra-requires:
      - money,400000
    风幻鞋2:
      id: '313'
      amount: '1'
      name: '&5风幻战靴&f[&6传说&f]'
      lore:
      - '&0armor038'
      - '&004armor012'
      - '&c生命值: +2400'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&4&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&4&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&5风幻战靴&f[损坏];&0armor038;&004armor012;&f生命值: +201;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e风幻谷4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 风幻战靴3
      extra-requires:
      - money,800000
    神域头1:
      id: '310'
      amount: '1'
      name: '&6神域帽&f[&b精致&f]'
      lore:
      - '&0armor077'
      - '&001armor011'
      - '&c生命值: +1545'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o神域遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '310;1;&6神域帽&f[损坏];&0armor077;&001armor011;&f生命值: +235;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        800 铜钱;&a装备出处: &e神剑遗迹1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域头
      extra-requires:
      - money,530000
    神域头2:
      id: '310'
      amount: '1'
      name: '&6神域帽&f[&6传说&f]'
      lore:
      - '&0armor077'
      - '&001armor011'
      - '&c生命值: +2900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '310;1;&6神域帽&f[损坏];&0armor077;&001armor011;&f生命值: +235;&0;&3可炼化;&3炼化后成为称号;&a店铺收购价
        800 铜钱;&a装备出处: &e神剑遗迹1层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 神域头盔3
      extra-requires:
      - money,1200000
    神域胸1:
      id: '311'
      amount: '1'
      name: '&6神域战甲&f[&b精致&f]'
      lore:
      - '&0armor077'
      - '&002armor011'
      - '&c生命值: +1545'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o神域遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&6神域战甲&f[损坏];&0armor077;&002armor011;&f生命值: +235;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e神剑遗迹2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域胸
      extra-requires:
      - money,530000
    神域胸2:
      id: '311'
      amount: '1'
      name: '&6神域战甲&f[&6传说&f]'
      lore:
      - '&0armor077'
      - '&002armor011'
      - '&c生命值: +2900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '311;1;&6神域战甲&f[损坏];&0armor077;&002armor011;&f生命值: +235;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e神剑遗迹2层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 神域战甲3
      extra-requires:
      - money,1200000
    神域腿1:
      id: '312'
      amount: '1'
      name: '&6神域护腿&f[&b精致&f]'
      lore:
      - '&0armor077'
      - '&003armor011'
      - '&c生命值: +1545'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o神域遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '312;1;&6神域护腿&f[损坏];&0armor077;&003armor011;&f生命值: +235;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e神剑遗迹3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域腿
      extra-requires:
      - money,530000
    神域腿2:
      id: '312'
      amount: '1'
      name: '&6神域护腿&f[&6传说&f]'
      lore:
      - '&0armor077'
      - '&003armor011'
      - '&c生命值: +2900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '312;1;&6神域护腿&f[损坏];&0armor077;&003armor011;&f生命值: +235;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e神剑遗迹3层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 神域护腿3
      extra-requires:
      - money,1200000
    神域鞋1:
      id: '313'
      amount: '1'
      name: '&6神域战靴&f[&b精致&f]'
      lore:
      - '&0armor077'
      - '&004armor011'
      - '&c生命值: +1545'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o神域遗物'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&6神域战靴&f[损坏];&0armor077;&004armor011;&f生命值: +235;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e神剑遗迹4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons2
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域鞋
      extra-requires:
      - money,530000
    神域鞋2:
      id: '313'
      amount: '1'
      name: '&6神域战靴&f[&6传说&f]'
      lore:
      - '&0armor077'
      - '&004armor011'
      - '&c生命值: +2900'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      unbreakable: 'true'
      requires:
      - '313;1;&6神域战靴&f[损坏];&0armor077;&004armor011;&f生命值: +235;&0;&3可炼化;&a店铺收购价 800
        铜钱;&a装备出处: &e神剑遗迹4层;&a;&6&o已经损坏严重;UNBREAKABLE:true'
      - 171:13;12;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons2
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 神域战靴3
      extra-requires:
      - money,1200000
    月离雕纹1:
      id: '291:26'
      amount: '1'
      name: '&9&4月黎&c雕纹&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 55'
      - ''
      - '&0dd010'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹'
      - '&0'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+2-7'
      - '&b真气护体: &7+3'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&7月黎雕纹&f[被封印];&0dd010;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons7
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制月黎雕纹
      extra-requires:
      - money,50000
    月离雕纹2:
      id: '291:26'
      amount: '1'
      name: '&9&4月黎&c雕纹&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 55'
      - ''
      - '&0dd010'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹'
      - '&0'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+2-15'
      - '&b真气护体: &7+7'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&7月黎雕纹&f[被封印];&0dd010;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;10;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons7
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 月黎雕纹3
      extra-requires:
      - money,80000
    仙风雕纹1:
      id: '291:26'
      amount: '1'
      name: '&9&4仙风&c雕纹&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 71'
      - ''
      - '&0dd011'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹'
      - '&0'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+3-9'
      - '&b真气护体: &7+4'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&7仙风雕纹&f[被封印];&0dd011;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;8;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons7
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制仙风雕纹
      extra-requires:
      - money,80000
    仙风雕纹2:
      id: '291:26'
      amount: '1'
      name: '&9&4仙风&c雕纹&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 71'
      - ''
      - '&0dd011'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹'
      - '&0'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+10-25'
      - '&b真气护体: &7+10'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&7仙风雕纹&f[被封印];&0dd011;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons7
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 仙风雕纹3
      extra-requires:
      - money,120000
    神域雕纹1:
      id: '291:26'
      amount: '1'
      name: '&9&4神域&c雕纹&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 81'
      - ''
      - '&0dd009'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹'
      - '&0'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+5-12'
      - '&b真气护体: &7+4'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&7神域雕纹&f[被封印];&0dd009;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons7
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域雕纹
      extra-requires:
      - money,150000
    神域雕纹2:
      id: '291:26'
      amount: '1'
      name: '&9&4神域&c雕纹&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 81'
      - ''
      - '&0dd009'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹'
      - '&0'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+10-35'
      - '&b真气护体: &7+20'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&7神域雕纹&f[被封印];&0dd009;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 171:13;10;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons7
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域雕纹3
      extra-requires:
      - money,600000
    神域雕纹3:
      id: '291:26'
      amount: '1'
      name: '&9&e神域雕纹改&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 81'
      - ''
      - '&0dd009'
      - '&3纹理清晰,法力澎湃'
      - '&7免伤雕纹'
      - '&0'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+21-52'
      - '&b真气护体: &7+35'
      - '&6暴击几率: &7+3%'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说改§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:26;1;&9&4神域&c雕纹&f[&6传说&f];&9仙气弥漫;&c需要等级: 81;;&0dd009;&3纹理清晰,法力澎湃;&7免伤雕纹;&0;&a店铺收购价
        300 铜钱;;&c伤害穿透: &7+10-35;&b真气护体: &7+20;UNBREAKABLE:true'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons7
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域雕纹4
      extra-requires:
      - money,1200000
    月黎护臂1:
      id: '291:24'
      amount: '1'
      name: '&9&6月黎护臂&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 67'
      - ''
      - '&0tt029'
      - '&5'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+8-18'
      - '&b真气护体: &7+2'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c月黎护臂;&0tt029;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处: &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons4
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制月黎护臂
      extra-requires:
      - money,50000
    月黎护臂2:
      id: '291:24'
      amount: '1'
      name: '&9&6月黎护臂&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 67'
      - ''
      - '&0tt029'
      - '&5'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+13-32'
      - '&b真气护体: &7+3'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c月黎护臂;&0tt029;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处: &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons4
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 月黎护臂3
      extra-requires:
      - money,80000
    仙风护臂1:
      id: '291:24'
      amount: '1'
      name: '&9&6仙风护臂&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 77'
      - ''
      - '&0tt039'
      - '&5'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+9-23'
      - '&b真气护体: &7+2'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c仙风护臂;&0tt039;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处: &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;8;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons4
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制仙风护臂
      extra-requires:
      - money,80000
    仙风护臂2:
      id: '291:24'
      amount: '1'
      name: '&9&6仙风护臂&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 77'
      - ''
      - '&0tt039'
      - '&5'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+15-42'
      - '&b真气护体: &7+3'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c仙风护臂;&0tt039;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处: &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;10;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons4
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 仙风护臂3
      extra-requires:
      - money,120000
    神域护臂1:
      id: '291:24'
      amount: '1'
      name: '&9&6神域护臂&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 87'
      - ''
      - '&0tt003'
      - '&5'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+9-23'
      - '&b真气护体: &7+2'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c神域护臂;&0tt003;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处: &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons4
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域护臂
      extra-requires:
      - money,150000
    神域护臂2:
      id: '291:24'
      amount: '1'
      name: '&9&6神域护臂&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 87'
      - ''
      - '&0tt003'
      - '&5'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+15-42'
      - '&b真气护体: &7+3'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c神域护臂;&0tt003;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处: &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;10;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons4
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域护臂3
      extra-requires:
      - money,600000
    神域护臂3:
      id: '291:24'
      amount: '1'
      name: '&9&6神域护臂改&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 87'
      - ''
      - '&0tt003'
      - '&5'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+20-152'
      - '&6暴击几率: &7+6%'
      - '&b真气护体: &7+10'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说改§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:24;1;&9&6神域护臂&f[&6传说&f];&9仙气弥漫;&c需要等级: 87;;&0tt003;&5;&a店铺收购价 300 铜钱;;&c伤害穿透:
        &7+15-42;&b真气护体: &7+3;UNBREAKABLE:true'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons4
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域护臂4
      extra-requires:
      - money,1200000
    月黎项链1:
      id: '291:25'
      amount: '1'
      name: '&9&4月黎&3项链&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 62'
      - ''
      - '&0xx021'
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+4-12'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c月黎&3项链;&0xx021;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;1;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons6
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制月黎项链
      extra-requires:
      - money,50000
    月黎项链2:
      id: '291:25'
      amount: '1'
      name: '&9&c月黎&3项链&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 62'
      - ''
      - '&0xx021'
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+7-28'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c月黎&3项链;&0xx021;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;1;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons6
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 月黎项链3
      extra-requires:
      - money,80000
    仙风项链1:
      id: '291:25'
      amount: '1'
      name: '&9&4仙风&3项链&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 72'
      - ''
      - '&0xx022'
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+4-16'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c仙风&3项链;&0xx022;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;3;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;1;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons6
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制仙风项链
      extra-requires:
      - money,80000
    仙风项链2:
      id: '291:25'
      amount: '1'
      name: '&9&c仙风&3项链&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 72'
      - ''
      - '&0xx022'
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+7-38'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c仙风&3项链;&0xx022;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;3;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;3;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons6
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 仙风项链3
      extra-requires:
      - money,120000
    神域项链1:
      id: '291:25'
      amount: '1'
      name: '&9&4神域&3项链&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 82'
      - ''
      - '&0xx004'
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+5-21'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c神域&3项链;&0xx004;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;6;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;6;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons6
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域项链
      extra-requires:
      - money,150000
    神域项链2:
      id: '291:25'
      amount: '1'
      name: '&9&c神域&3项链&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 82'
      - ''
      - '&0xx004'
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+10-51'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&6损坏的&c神域&3项链;&0xx004;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;6;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;6;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;6;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons6
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域项链3
      extra-requires:
      - money,600000
    神域项链3:
      id: '291:25'
      amount: '1'
      name: '&9&6神域项链改&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 82'
      - ''
      - '&0xx004'
      - '&e悠悠光泽,灵气逼人'
      - '&3散发着迷人的光泽'
      - '&a店铺收购价 300 铜钱'
      - ''
      - '&c伤害穿透: &7+20-151'
      - '&6暴击几率: &7+5%'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说改§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:25;1;&9&c神域&3项链&f[&6传说&f];&9仙气弥漫;&c需要等级: 82;;&0xx004;&e悠悠光泽,灵气逼人;&3散发着迷人的光泽;&a店铺收购价
        300 铜钱;;&c伤害穿透: &7+10-51;UNBREAKABLE:true'
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons6
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域项链4
      extra-requires:
      - money,1200000
    月黎戒指1:
      id: '291:23'
      amount: '1'
      name: '&9月黎戒指&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 65'
      - ''
      - '&0jj055'
      - '&d月光之下,散发夺目光芒'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &7+3-12'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d月黎戒指&f[损坏];&0jj055;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons5
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制月黎戒指
      extra-requires:
      - money,50000
    月黎戒指2:
      id: '291:23'
      amount: '1'
      name: '&9月黎戒指&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 65'
      - ''
      - '&0jj055'
      - '&d月光之下,散发夺目光芒'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &7+5-30'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d月黎戒指&f[损坏];&0jj055;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e古月森林或隐族遗迹;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons5
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 月黎戒指3
      extra-requires:
      - money,80000
    仙风戒指1:
      id: '291:23'
      amount: '1'
      name: '&9仙风戒指&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 75'
      - ''
      - '&0jj054'
      - '&d风幻真人遗物'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &7+4-15'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d仙风戒指&f[损坏];&0jj054;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons5
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制仙风戒指
      extra-requires:
      - money,80000
    仙风戒指2:
      id: '291:23'
      amount: '1'
      name: '&9仙风戒指&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 75'
      - ''
      - '&0jj054'
      - '&d风幻真人遗物'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &7+6-40'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d仙风戒指&f[损坏];&0jj054;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e风幻谷;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons5
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 仙风戒指3
      extra-requires:
      - money,120000
    神域戒指1:
      id: '291:23'
      amount: '1'
      name: '&9神域戒指&f[&b精致&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 85'
      - ''
      - '&0jj002'
      - '&d女娲遗物'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &7+5-20'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d神域戒指&f[损坏];&0jj002;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons5
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制神域戒指
      extra-requires:
      - money,150000
    神域戒指2:
      id: '291:23'
      amount: '1'
      name: '&9神域戒指&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 85'
      - ''
      - '&0jj002'
      - '&d女娲遗物'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &7+10-50'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291;1;&d神域戒指&f[损坏];&0jj002;&e&o逝去仙辈的遗物;&3&o可炼制;&0;&a店铺收购价 300 铜钱;&a装备出处:
        &e神剑遗址;&a;&6&o损坏的无法使用;UNBREAKABLE:true'
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons5
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域戒指3
      extra-requires:
      - money,600000
    神域戒指3:
      id: '291:23'
      amount: '1'
      name: '&9&6神域戒指改&f[&6传说&f]'
      lore:
      - '&9仙气弥漫'
      - '&c需要等级: 85'
      - ''
      - '&0jj002'
      - '&d女娲遗物'
      - '&a店铺收购价 1200 铜钱'
      - ''
      - '&c伤害穿透: &7+20-150'
      - '&6暴击几率: &7+5%'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说改§f]'
      hide-required-items-flags: 'true'
      unbreakable: 'true'
      requires:
      - '291:23;1;&9神域戒指&f[&6传说&f];&9仙气弥漫;&c需要等级: 85;;&0jj002;&d女娲遗物;&a店铺收购价 1200
        铜钱;;&c伤害穿透: &7+10-50;UNBREAKABLE:true'
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons5
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: rpginv item %player% 神域戒指4
      extra-requires:
      - money,1200000
    60级杖1:
      id: '294'
      amount: '1'
      name: '&b焚灵杖&f[&b精致&f]'
      lore:
      - '&0rod001'
      - '&c需要等级: 60'
      - '&f法术强度: +129'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&1&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&1&5&e'
      - '&b仙源充能-1阶'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '294;1;&b焚灵杖[破损];&0rod001;&e&o寒月真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e寒风森林;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制60级杖
      extra-requires:
      - money,50000
    60级杖2:
      id: '294'
      amount: '1'
      name: '&b焚灵杖&f[&6传说&f]'
      lore:
      - '&0rod001'
      - '&c需要等级: 60'
      - '&f法术强度: +183'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&1&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '294;1;&b焚灵杖[破损];&0rod001;&e&o寒月真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e寒风森林;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;1;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 焚灵杖3
      extra-requires:
      - money,80000
    70级杖1:
      id: '284'
      amount: '1'
      name: '&b幽火杖&f[&b精致&f]'
      lore:
      - '&0rod020'
      - '&c需要等级: 70'
      - '&f法术强度: +137'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&3&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&3&2&e'
      - '&b仙源充能-1阶'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b幽火杖[破损];&0rod020;&e&o寒月真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e寒风森林;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制70级杖
      extra-requires:
      - money,100000
    70级杖2:
      id: '284'
      amount: '1'
      name: '&b幽火杖&f[&6传说&f]'
      lore:
      - '&0rod020'
      - '&c需要等级: 70'
      - '&f法术强度: +232'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b幽火杖[破损];&0rod020;&e&o寒月真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e寒风森林;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 幽火杖3
      extra-requires:
      - money,100000
    80级杖1:
      id: '284'
      amount: '1'
      name: '&b青玉杖&f[&b精致&f]'
      lore:
      - '&0rod021'
      - '&c需要等级: 80'
      - '&f法术强度: +189'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&5&7&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&5&7&e'
      - '&b仙源充能-1阶'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b青玉杖[破损];&0rod021;&e&o青玉真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e隐族出没点;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制80级杖
      extra-requires:
      - money,120000
    80级杖2:
      id: '284'
      amount: '1'
      name: '&b青玉杖&f[&6传说&f]'
      lore:
      - '&0rod021'
      - '&c需要等级: 80'
      - '&f法术强度: +256'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b青玉杖[破损];&0rod021;&e&o青玉真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e隐族出没点;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 青玉杖3
      extra-requires:
      - money,150000
    90级杖1:
      id: '284'
      amount: '1'
      name: '&b玉熙杖&f[&b精致&f]'
      lore:
      - '&0rod022'
      - '&c需要等级: 90'
      - '&f法术强度: +212'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&3&1&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&3&1&2&e'
      - '&b仙源充能-1阶'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b玉熙杖[破损];&0rod022;&e&o玉熙真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e隐族出没点;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;12;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制90级杖
      extra-requires:
      - money,150000
    90级杖2:
      id: '284'
      amount: '1'
      name: '&b玉熙杖&f[&6传说&f]'
      lore:
      - '&0rod022'
      - '&c需要等级: 90'
      - '&f法术强度: +312'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '284;1;&b玉熙杖[破损];&0rod022;&e&o玉熙真人收藏的物品;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e隐族出没点;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;15;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 玉熙杖3
      extra-requires:
      - money,200000
    60级剑1:
      id: '276:3'
      amount: '1'
      name: '&7&l月黎刺&f[&b精致&f]'
      lore:
      - '&0sword200'
      - '&c需要等级: 60'
      - '&f物理攻击: +57'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&1&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&1&5&e'
      - '&d✡ &3被动技能: &7[&b冰霜&7]'
      - '&7 - 偶尔减速2秒'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276:3;1;&8月黎&7斧[破损];&0sword200;&e&o寒气逼人;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e寒风森林;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制60级剑
      extra-requires:
      - money,45000
    60级剑2:
      id: '276:3'
      amount: '1'
      name: '&7&l月黎刺&f[&6传说&f]'
      lore:
      - '&0sword200'
      - '&c需要等级: 60'
      - '&f物理攻击: +115'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&1&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&1&5&e'
      - '&d✡ &3被动技能: &7[&b冰霜&7]'
      - '&7 - 偶尔减速2秒'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276:3;1;&8月黎&7斧[破损];&0sword200;&e&o寒气逼人;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e寒风森林;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;3;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 月黎剑3
      extra-requires:
      - money,50000
    70级剑1:
      id: '276:5'
      amount: '1'
      name: '&7&l金环剑&f[&b精致&f]'
      lore:
      - '&0sword200'
      - '&c需要等级: 70'
      - '&f物理攻击: +73'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&3&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&3&2&e'
      - '&d✡ &3被动技能: &7[&b真气&7]'
      - '&7 - 攻击时偶尔打出一道真气'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276:5;1;&8金环&7剑[破损];&0sword200;&e&o火灵聚集而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢2层&c离火魂;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制70级剑
      extra-requires:
      - money,70000
    70级剑2:
      id: '276:5'
      amount: '1'
      name: '&7&l金环剑&f[&6传说&f]'
      lore:
      - '&0sword200'
      - '&c需要等级: 70'
      - '&f物理攻击: +132'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&3&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&3&2&e'
      - '&d✡ &3被动技能: &7[&b真气&7]'
      - '&7 - 攻击时偶尔打出一道真气'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276:5;1;&8金环&7剑[破损];&0sword200;&e&o火灵聚集而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e万神冢2层&c离火魂;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;7;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;7;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 金环剑3
      extra-requires:
      - money,100000
    80级剑1:
      id: '276'
      amount: '1'
      name: '&7&l魔骨斧&f[&b精致&f]'
      lore:
      - '&0sword053'
      - '&c需要等级: 80'
      - '&f物理攻击: +96'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&5&7&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&5&7&e'
      - '&d✡ &3被动技能: &7[&b余威&7]'
      - '&7 - 偶尔附加微量群伤'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276;1;&8魔骨&7斧[破损];&0sword053;&e&o魔骨打造而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e隐族出没点;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 171:13;5;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制80级剑
      extra-requires:
      - money,80000
    80级剑2:
      id: '276'
      amount: '1'
      name: '&7&l魔骨斧&f[&6传说&f]'
      lore:
      - '&0sword053'
      - '&c需要等级: 80'
      - '&f物理攻击: +157'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&5&7&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&5&7&e'
      - '&d✡ &3被动技能: &7[&b余威&7]'
      - '&7 - 偶尔附加微量群伤'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276;1;&8魔骨&7斧[破损];&0sword053;&e&o魔骨打造而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e隐族出没点;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;12;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;1;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 魔骨剑3
      extra-requires:
      - money,100000
    90级剑1:
      id: '276'
      amount: '1'
      name: '&7&l仙冥刺&f[&b精致&f]'
      lore:
      - '&0sword042'
      - '&c需要等级: 90'
      - '&f物理攻击: +112'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&8&4&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&8&4&e'
      - '&d✡ &3被动技能: &7[&b尖刺&7]'
      - '&7 - 偶尔附加真实伤害'
      - '&6'
      - '&8&m                                    &a'
      - '&e✦ &b炼制有一定机率出现 §f[§d史诗§f]'
      - '&e✦ &b炼制有一定机率出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276;1;&8仙冥&7刺[破损];&0sword042;&e&o仙冥刺打造而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e神剑遗址;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;15;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: weapons_armor
      success-rate: 95
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /mobdrop 炼制90级剑
      extra-requires:
      - money,100000
    90级剑2:
      id: '276'
      amount: '1'
      name: '&7&l仙冥刺&f[&6传说&f]'
      lore:
      - '&0sword042'
      - '&c需要等级: 90'
      - '&f物理攻击: +184'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&8&4&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&8&4&e'
      - '&d✡ &3被动技能: &7[&b尖刺&7]'
      - '&7 - 偶尔附加真实伤害'
      - '&8&m                                    &a'
      - '&e✦ &b炼制必定出现 §f[§6传说§f]'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276;1;&8仙冥&7刺[破损];&0sword042;&e&o仙冥刺打造而成;&e&o不过好像已经损坏严重;&3&o可炼制;&0;&a店铺收购价
        300 铜钱;&a装备出处: &e神剑遗址;&a;&6&o损坏严重;UNBREAKABLE:true'
      - 414;15;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;15;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;64;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: mm items give %player% 仙冥刺剑3
      extra-requires:
      - money,200000
    50剑:
      id: '276'
      amount: '1'
      name: '&d秋水剑&7[&d史诗&7]'
      lore:
      - '&0sword021'
      - '&f物理攻击: +184'
      - '&f法术强度: +12'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&8&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&8&2&e'
      - '&d✡ &3被动技能: &7[&b灵气&7]'
      - '&7 - 攻击时偶尔附加伤害'
      - '&1&8&2&e&l'
      - '&5分解可得到 女娲石 x3'
      - '&e&o秋月真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 50剑
      extra-requires:
      - money,50000
    100剑:
      id: '276'
      amount: '1'
      name: '&e&l离火剑&7[&6传说&7]'
      lore:
      - '&0sword037'
      - '&f物理攻击: +368'
      - '&f法术强度: +24'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&1&2&7&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&1&2&7&e'
      - '&d✡ &3被动技能: &7[&b尖刺&7]'
      - '&7 - 攻击时偶尔附加少量真实伤害'
      - '&1&1&2&7&e&l'
      - '&5分解可得到 女娲石 x6'
      - '&e&o火浴真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;7;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 100剑
      extra-requires:
      - money,50000
    200剑:
      id: '276'
      amount: '1'
      name: '&e&l天月环&7[&6传说&7]'
      lore:
      - '&0sword046'
      - '&f物理攻击: +736'
      - '&f法术强度: +48'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&2&5&4&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&2&5&4&e'
      - '&d✡ &3被动技能: &7[&b冰晶&7]'
      - '&7 - 攻击时偶尔冰住敌人0.5秒'
      - '&1&2&5&4&e&l'
      - '&5分解可得到 女娲石 x12'
      - '&e&o月语真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;14;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 200剑
      extra-requires:
      - money,50000
    300剑:
      id: '276'
      amount: '1'
      name: '&e&l碧血剑&7[&6传说&7]'
      lore:
      - '&0sword012'
      - '&f物理攻击: +1104'
      - '&f法术强度: +72'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&3&8&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&3&8&1&e'
      - '&d✡ &3被动技能: &7[&b妖气&7]'
      - '&7 - 攻击时偶尔打出一道妖气'
      - '&1&3&8&1&e&l'
      - '&5分解可得到 女娲石 x18'
      - '&e&o血池真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;23;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 300剑
      extra-requires:
      - money,50000
    500剑:
      id: '276'
      amount: '1'
      name: '&e&l龙吟&7[&6传说&7]'
      lore:
      - '&0sword013'
      - '&f物理攻击: +1840'
      - '&f法术强度: +135'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&7&2&3&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&7&2&3&e'
      - '&d✡ &3被动技能: &7[&b冰霜&7]'
      - '&7 - 攻击时偶尔减速2秒'
      - '&1&7&2&3&e&l'
      - '&5分解可得到 女娲石 x30'
      - '&e&o真龙池遗宝'
      unbreakable: 'true'
      requires:
      - 414;35;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 500剑
      extra-requires:
      - money,50000
    50杖:
      id: '284'
      amount: '1'
      name: '&d幻眼&7[&d史诗&7]'
      lore:
      - '&0rod025'
      - '&f物理攻击: +12'
      - '&f法术强度: +312'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&8&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&8&2&e'
      - '&3'
      - '&b仙源充能-1阶'
      - '&2&1&6&8&e&l'
      - '&5分解可得到 女娲石 x3'
      - '&e&o千幻真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;3;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 50杖
      extra-requires:
      - money,50000
    100杖:
      id: '284'
      amount: '1'
      name: '&e&l枫月&7[&6传说&7]'
      lore:
      - '&0rod023'
      - '&f物理攻击: +23'
      - '&f法术强度: +625'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&1&2&7&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&1&2&7&e'
      - '&3'
      - '&b仙源充能-1阶'
      - '&2&2&6&8&e&l'
      - '&5分解可得到 女娲石 x6'
      - '&e&o枫月真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;7;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 100杖
      extra-requires:
      - money,50000
    200杖:
      id: '284'
      amount: '1'
      name: '&e&l如意灯&7[&6传说&7]'
      lore:
      - '&0rod008'
      - '&f物理攻击: +46'
      - '&f法术强度: +1251'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&2&5&4&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&2&5&4&e'
      - '&3'
      - '&b仙源充能-1阶'
      - '&2&5&3&6&e&l'
      - '&5分解可得到 女娲石 x12'
      - '&e&o如意真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;14;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 200杖
      extra-requires:
      - money,50000
    300杖:
      id: '284'
      amount: '1'
      name: '&e&l幻念&7[&6传说&7]'
      lore:
      - '&0rod014'
      - '&f物理攻击: +69'
      - '&f法术强度: +1876'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&3&8&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&3&8&1&e'
      - '&3'
      - '&b仙源充能-1阶'
      - '&2&8&1&2&e&l'
      - '&5分解可得到 女娲石 x18'
      - '&e&o意念真人遗宝'
      unbreakable: 'true'
      requires:
      - 414;23;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 300杖
      extra-requires:
      - money,50000
    500杖:
      id: '284'
      amount: '1'
      name: '&e&l星辰莲印-1&7[&6传说&7]'
      lore:
      - '&0rod017'
      - '&f物理攻击: +116'
      - '&f法术强度: +3128'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&7&2&3&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&7&2&3&e'
      - '&3'
      - '&b仙源充能-1阶'
      - '&2&1&3&5&2&e&l'
      - '&5分解可得到 女娲石 x30'
      - '&e&o星辰宫遗宝'
      unbreakable: 'true'
      requires:
      - 414;35;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: weapons_armor
      success-rate: 100
      success-rate-failed-message: '&c哎呀,糟糕...竟然炼制失败了...'
      command: pcmd %player% /weapon 500杖
      extra-requires:
      - money,50000
    附魔卷:
      id: '351:4'
      amount: '1'
      name: '&d女娲青金石'
      lore:
      - '&6附魔专用青金石'
      - '&6可用于附魔台附魔'
      - '&7- 附魔1阶需要5000铜钱'
      - '&7- 附魔2阶需要10000铜钱'
      - '&7- 附魔3阶需要20000铜钱'
      - '&b◈ &3由于女娲之力受到破坏'
      - '&b◈ &3以下品种附魔不会出现'
      - '&7- 荆棘'
      - '&7- 经验修补'
      - '&7- 保护II以上'
      - '&7- 抢夺'
      - '&b清除附魔请在炼器鼎'
      unbreakable: 'false'
      requires:
      - 351:4;3
      - 414;1;&b完整的皮&7[&f坚硬的皮&7];&0iccoo136;&4人皮还是动物皮??;&4看起来非常恐怖...;&7;&a店铺收购价 275
        铜钱;&f也许炼制会用到一些
      - 414;20;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: qita
    天工卷轴:
      id: '414'
      amount: '1'
      name: '&b天工卷轴'
      lore:
      - '&0ico092'
      - '&6清附附魔专用'
      - '&7清附附魔需要额外5w铜钱'
      - '&b◈ &3可清除武器装备附魔'
      - '&b◈ &3清除宠物时将爆炸'
      - '&7'
      - '&7消耗品,清除一次后消失'
      - '&b清除附魔请在炼器鼎'
      unbreakable: 'false'
      requires:
      - 414;1;&7*&e宝石拆除工具&7*;&0iccoo154;&4拆除一个宝石;&4&l总是拆除最上面的一个;&7;&a店铺收购价 18 铜钱
      - 414;5;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - 414;5;&7皮毛&7[&f坚硬的皮&7];&0iccoo194;&4人皮还是动物皮??;&4看起来非常恐怖...;&7;&a店铺收购价 35 铜钱;&f也许炼制会用到一些
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: qita
    毒药:
      id: '414'
      amount: '1'
      name: '&e★&c&d鹤顶红&e★'
      lore:
      - '&0iccoo018'
      - '&6emmmm.....'
      - '&7自杀必备良药啊!!'
      - '&3'
      - '&a店铺收购价 500 铜钱'
      - '&7服用自杀'
      unbreakable: 'true'
      requires:
      - 375;3
      - 40;1
      - 260;3
      - 414;5;&7乙木粉末&f[合成材料];&0iccoo197;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;8;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: qita
    红药01:
      id: '434'
      amount: '10'
      name: '&d天空城灵药'
      lore:
      - '&0ico059'
      - '&c生命回复: 500'
      - '&7天空城特制回复红药'
      - '&7- 每秒回复20,持续25秒'
      - '&7'
      - '&7非常难炼制的珍贵药'
      unbreakable: 'false'
      requires:
      - '414;100;&6金创药&7[&f大&7];&0ico015;&4生命回复: 100;&7;&a店铺收购价 10 铜钱;&7能恢复大量生命值'
      - 414;5;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;10;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: qita
    蓝药01:
      id: '434'
      amount: '10'
      name: '&d天空城蓝药'
      lore:
      - '&0ico058'
      - '&b法力回复: 500'
      - '&7天空城特制回复蓝药'
      - '&7'
      - '&7非常难炼制的珍贵药'
      unbreakable: 'false'
      requires:
      - '434;100;&b仙风散&7[&f大&7];&0ico055;&b法力回复: 100;&7;&a店铺收购价 10 铜钱;&7能恢复大量法力值'
      - 414;6;&7灵石粉末&f[合成材料];&0iccoo004;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 18 铜钱;&7炼化装备需要用到
      - '414;10;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: qita
    女娲石:
      id: '414'
      amount: '1'
      name: '&e★&d&l女娲石&e★&7[&c珍宝&7]'
      lore:
      - '&0icco041'
      - '&b'
      - '&e其石本质是五色石'
      - '&e属珍稀石品,存世稀少'
      - '&b'
      - '&a店铺收购价 2100000 铜钱'
      - '&7可炼化顶级装备'
      unbreakable: 'false'
      requires:
      - 414;10;&6女娲石碎片;&0ico143;&b炼造女娲石使用;UNBREAKABLE:true
      - '414;60;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;2;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      category: qita
    逍遥头:
      id: '280:2'
      amount: '1'
      name: '&d逍遥&b头饰&f[&6传说&f]'
      lore:
      - '&0helmet036'
      - '&c生命值: +3925'
      - '&f法术强度: +132'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&3&9&2&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&3&9&2&5&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o逍遥派掌门遗物'
      - '&3'
      - '&5无法分解'
      - '&a店铺不收购价,买不起'
      - '&c限定头饰'
      unbreakable: 'true'
      requires:
      - 414;4;&6神域结晶&f[&4绝世&f];&0icco071;&7神域传说级护甲分解得到;&7用于炼化高级装备;UNBREAKABLE:true
      - '414;60;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:4;1;&3丝绸&7[&63品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 64800 铜钱;&f也许炼制会用到一些
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: ddsdfsa
    逍遥胸:
      id: '311'
      amount: '1'
      name: '&d逍遥&6战甲&f[&4绝世&f]'
      lore:
      - '&0armor015'
      - '&002armor005'
      - '&c生命值: +3925'
      - '&f法术强度: +132'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&3&9&2&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&3&9&2&5&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o逍遥派掌门遗物'
      - '&3'
      - '&5无法分解'
      - '&a店铺不收购价,买不起'
      - '&c限定头饰'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - 414;4;&6神域结晶&f[&4绝世&f];&0icco071;&7神域传说级护甲分解得到;&7用于炼化高级装备;UNBREAKABLE:true
      - '414;60;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;5;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:4;1;&3丝绸&7[&63品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 64800 铜钱;&f也许炼制会用到一些
      - 414;2;&e★&d&l女娲石&e★&7[&c珍宝&7];&0icco041;&b;&e其石本质是五色石;&e属珍稀石品,存世稀少;&b;&a店铺收购价
        2100000 铜钱;&7可炼化顶级装备
      category: ddsdfsa
    逍遥腿:
      id: '312'
      amount: '1'
      name: '&d逍遥&6护腿&f[&4绝世&f]'
      lore:
      - '&0armor015'
      - '&003armor005'
      - '&c生命值: +3925'
      - '&f法术强度: +132'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&3&9&2&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&3&9&2&5&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o逍遥派掌门遗物'
      - '&3'
      - '&5无法分解'
      - '&a店铺不收购价,买不起'
      - '&c限定头饰'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - 414;60;&6逍遥碎片;&0ico082;&b炼造逍遥装备使用;UNBREAKABLE:true
      - '414;60;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      - 414;10;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;10;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;10;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      category: ddsdfsa
    逍遥鞋:
      id: '313'
      amount: '1'
      name: '&d逍遥&6战靴&f[&4绝世&f]'
      lore:
      - '&0armor015'
      - '&004armor005'
      - '&c生命值: +3925'
      - '&f法术强度: +132'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&3&9&2&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&3&9&2&5&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o逍遥派掌门遗物'
      - '&3'
      - '&5无法分解'
      - '&a店铺不收购价,买不起'
      - '&c限定头饰'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - 309;1
      - 414;1;&6真银武器锻造石;&0ico088;&b炼造高级武器使用;UNBREAKABLE:true
      - 449;1
      - '414;60;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: ddsdfsa
    真银斧:
      id: '276'
      amount: '1'
      name: '&b玄铁斧&b[&4真银级&b]'
      lore:
      - '&0sword025'
      - '&f物理攻击: +115'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&1&5&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&1&5&e'
      - '&d✡ &3被动技能: &7[&e烈火斩&7]'
      - '&7 - 攻击时偶尔附加伤害'
      - '&1&1&1&5&e&l'
      - '&7'
      - '&a店铺收购价 278 铜钱'
      - '&e元霸的武器'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276;1;&b玄铁斧;&0sword025;&6物理攻击: +27;&7;&8&m          &7镶嵌槽孔&8&m          &f;&b◈
        &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&8&m                             &f;&a◉
        &f[&a绿水晶&f];&1&1&1&a;&e◉ &f[&e黄水晶&f];&1&1&1&e;&d✡ &3被动技能: &7[&e烈火斩&7];&7 -
        攻击时偶尔附加伤害;&0&1&0&1;&7;&a店铺收购价 278 铜钱;&e元霸的武器;UNBREAKABLE:true'
      - 340;1;&6玄铁斧锻造图;&0ico082;&b炼器鼎锻造使用;&b幻境20-50级区域掉落;UNBREAKABLE:true
      - 414;1;&6真银武器锻造石;&0ico088;&b炼造高级武器使用;UNBREAKABLE:true
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l乙木锭&f[合成材料];&0iccoo116;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: wuqi
    真银熊猫头:
      id: '174'
      amount: '1'
      name: '&b熊猫人头盔&b[&4真银级&b]'
      lore:
      - '&0sword006'
      - '&c生命值: +3150'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&2&9&0&0&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&2&9&0&0&e'
      - '&d◉ &f[&d粉水晶&f]'
      - '&1&1&1&d'
      - '&6&o天界遗物,可强化'
      - '&c&3&1&5&0&e&l'
      - '&7看起来像是熊猫人的物品'
      - '&a店铺收购价 720 铜钱'
      - '&e杀死恶人的证据'
      unbreakable: 'true'
      requires:
      - '174;1;&b熊猫人头盔;&0sword006;&c生命值: +183;&8&m          &7镶嵌槽孔&8&m          &f;&b◈
        &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&8&m                             &f;&a◉
        &f[&a绿水晶&f];&1&1&1&a;&e◉ &f[&e黄水晶&f];&1&1&1&e;&d◉ &f[&d粉水晶&f];&1&1&1&d;&0&1&0&1;&7;&7看起来像是熊猫人的物品;&a店铺收购价
        720 铜钱;&e杀死恶人的证据;UNBREAKABLE:true'
      - 414;1;&d真-熊猫人头盔锻造卷轴;&0ico092;&b炼造卷轴;UNBREAKABLE:true
      - 414;5;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;5;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 171:13;7;&2丝绸&7[&b2品&7];&0;&4非常漂亮的丝绸;&4用来做衣服再好不过了;&7;&a店铺收购价 1080 铜钱;&f也许炼制会用到一些
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: ddsdfsa
    真铁枪:
      id: '276'
      amount: '1'
      name: '&b瞭望塔守卫之枪&b[&4真银级&b]'
      lore:
      - '&0sword006'
      - '&6物理攻击: +12'
      - '&f法术强度: +232'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&a&1&3&2&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&e&1&3&2&e'
      - '&d✡ &3被动技能: &7[无]'
      - '&2&2&3&2&e&l'
      - '&7当你看到这把枪的时候'
      - '&7已经是无数个守卫的倒下'
      - '&7这是一件多么邪恶的事情'
      - '&7'
      - '&a店铺收购价 135 铜钱'
      - '&e杀死牛家村守卫的证据'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276;1;&b瞭望塔守卫之枪;&0sword006;&6物理攻击: +12;&b法术强度: +47;&8&m          &7镶嵌槽孔&8&m          &f;&b◈
        &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&8&m                             &f;&a◉
        &f[&a绿水晶&f];&1&1&1&a;&e◉ &f[&e黄水晶&f];&1&1&1&e;&d✡ &3被动技能: &7[无];&0&1&0&1;&7当你看到这把枪的时候;&7已经是无数个守卫的倒下;&7这是一件多么邪恶的事情;&7;&a店铺收购价
        135 铜钱;&e杀死牛家村守卫的证据;UNBREAKABLE:true'
      - 340;1;&6真银铁枪锻造图;&0ico082;&b炼器鼎锻造使用;&b幻境20-50级区域掉落;UNBREAKABLE:true
      - 414;1;&6真银武器锻造石;&0ico088;&b炼造高级武器使用;UNBREAKABLE:true
      - 414;2;&7&l玄铁锭&f[合成材料];&0iccoo146;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;2;&7&l雷霜锭&f[合成材料];&0iccoo084;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - '414;16;&c&l❤&d&l怜悯之心&c&l❤;&0icco139;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&9分类: 材料;&9出处:
        针灸术连击技产出;天涯何处觅佳音;唯有守护与相伴;&a店铺收购价 2 铜钱;&6&l&m一一一&e&l&m一一一一&6&l&m一一一;&b天墉城(炼制)重要材料'
      category: wuqi
    中品桃木剑:
      id: '276:20'
      amount: '1'
      name: '&f灵木剑&f[&b中品灵器&f]'
      lore:
      - '&0sword019'
      - '&f物理攻击: +24'
      - '&f法术强度: +53'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d✡ &3法宝技能: &7[无]'
      - '&0&1&0&1'
      - '&6&o可装备于法宝槽'
      - '&a店铺收购价 1050 铜钱'
      - '&a装备出处: &e下品灵器炼制'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276:20;1;&6桃木剑&f[&b下品灵器&f];&0sword019;&f物理攻击: +12;&f法术强度: +35;&8&m          &7镶嵌槽孔&8&m          &f;&b◈
        &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&8&m                             &f;&a◉
        &f[&a绿水晶&f];&1&1&1&a;&e◉ &f[&e黄水晶&f];&1&1&1&e;&d✡ &3法宝技能: &7[无];&0&1&0&1;&6&o可装备于法宝槽;&a店铺收购价
        1050 铜钱;&a装备出处: &e牛家村农场&c英雄模式;UNBREAKABLE:true'
      - 414;2;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&6庚精;&0ico078;&b炼造法宝使用;UNBREAKABLE:true
      category: wuqi
    上品桃木剑:
      id: '276:20'
      amount: '1'
      name: '&f灵木剑&f[&b上品灵器&f]'
      lore:
      - '&0sword019'
      - '&f物理攻击: +36'
      - '&f法术强度: +78'
      - '&8&m          &7镶嵌槽孔&8&m          &f'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&b◈ &7宝石槽[空] &b◈'
      - '&8&m                             &f'
      - '&a◉ &f[&a绿水晶&f]'
      - '&1&1&1&a'
      - '&e◉ &f[&e黄水晶&f]'
      - '&1&1&1&e'
      - '&d✡ &3法宝技能: &7[无]'
      - '&0&1&0&1'
      - '&6&o可装备于法宝槽'
      - '&a店铺收购价 1050 铜钱'
      - '&a装备出处: &e中品灵器炼制'
      hide-flags:
      - HIDE_ATTRIBUTES
      unbreakable: 'true'
      requires:
      - '276:20;1;&f灵木剑&f[&b上品灵器&f];&0sword019;&f物理攻击: +36;&f法术强度: +78;&8&m          &7镶嵌槽孔&8&m          &f;&b◈
        &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&b◈ &7宝石槽[空] &b◈;&8&m                             &f;&a◉
        &f[&a绿水晶&f];&1&1&1&a;&e◉ &f[&e黄水晶&f];&1&1&1&e;&d✡ &3法宝技能: &7[无];&0&1&0&1;&6&o可装备于法宝槽;&a店铺收购价
        1050 铜钱;&a装备出处: &e中品灵器炼制;UNBREAKABLE:true'
      - 414;3;&7&l离火锭&f[合成材料];&0iccoo208;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&7&l灵石锭&f[合成材料];&0iccoo149;&4装备分解得到;&7;&7能卖给武器店;&a店铺收购价 1080 铜钱;&7炼化装备需要用到
      - 414;1;&6庚精;&0ico078;&b炼造法宝使用;UNBREAKABLE:true
      category: wuqi

