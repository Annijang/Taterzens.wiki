# 职业相关指令

## 为NPC分配职业
```
/npc edit professions add <职业id>
```
职业ID在给予NPC职业时会自动生成，默认情况下都没有对应职业的生物模型，但这个操作也许在未来可能会实现。 :)

## 查看职业列表
```
/npc edit professions list
```
使用该指令可以将所有的职业都以列表的形式在聊天栏中显示，你可以点击聊天栏中的<span style="color:red">X</span>来删除该NPC的职业。

## 删除职业
综上所述，你可以点击聊天栏中的职业列表右侧的<span style="color:red">X</span>来删除该职业，也可以使用以下指令：
```
/npc edit professions remove <职业id>
```

# 铁匠

该模组为游戏内添加了一个铁匠职业来修复玩家的工具，铁匠可以修复武器装备的耐久，也可以设置每次消修复需要消耗多少金额或者每次修复的耐久等。

[![CurseForge](https://cf.way2muchnoise.eu/versions/For%20MC_550916_all.svg?style=flat-square)](https://www.curseforge.com/minecraft/mc-mods/blacksmiths)
[![Stars](https://img.shields.io/github/stars/samolego/Blacksmiths?style=flat-square)](https://github.com/samolego/Blacksmiths)

https://www.bilibili.com/video/BV1xh4y13718/

## 使用方式

请确保你将`blacksmiths:blacksmith`铁匠职业[分配](assigning_professions.md#giving-taterzen-a-profession)给了NPC，然后只需要右键铁匠即可打开铁匠的GUI界面。

https://www.bilibili.com/video/BV1Qo4y1A72x/

## 定价

如果你正好安装了[Grand Economy](https://www.curseforge.com/minecraft/mc-mods/grand-economy)模组，那么你可以使用该模组来设置每次修复需要的价格，否则你可以设置成物品和它的“worth”。

https://www.bilibili.com/video/BV1Do4y1A7p3/

## NPC耐久修复设置

你想让玩家拥有不同的修复耐久数量的NPC吗？那么请使用以下指令：

```
/profession blacksmith <规则>
```

你可以使用以下规则：

* `costPerDurabilityPoint` - 设置修复1点耐久消耗的金额数量
* `durabilityPerSecond` - 每秒可以修复多少耐久，数字可以小于1.
* `workInUnloadedChunks` - NPC是否可以在未加载的区块里工作。

## 等等...未加载的区块？

是的，你没有看错，由于每个服务器的延迟都不一样，而本模组使用了特殊的技术允许NPC在未加载的区块里持续修复工具，只要服务器一直开启的话那么工具可以始终进行修复

# 地毯商人职业

注意：该功能仅支持Fabric加载器。

注意：你需要安装[CarpetMod](https://github.com/gnembon/fabric-carpet/releases/latest)模组才能使用该功能。

## 安装脚本职业

1. 下载所需要的职业脚本，然后将它们安装在`minecraft-folder/world/scripts`。
2. 启动服务器或者单人游戏。
3. 确保脚本已经加载（`/script load <脚本名称>`）。（加载脚本请使用指令：`/carpet setDefault scriptsAutoload true`）
4. 给予NPC`taterzens:scarpet_profession`（`/npc edit professions add taterzens:scarpet_profession`）。

## 新建商人

下载[商人脚本](https://github.com/samolego/TaterzenScarpetProfessions/blob/master/scripts/merchant.sc)后根据上面的安装步骤使用它。

https://www.bilibili.com/video/BV1fo4y177RU/

*现在可以与该NPC交易：*

* `16个橡木原木` -> `3个绿宝石`
* `32个石头` -> `2个金锭`

## 修改脚本

你想在上面的实力中添加自己的交易吗？只需要在[global_item_map](https://github.com/samolego/TaterzenScarpetProfessions/blob/e4d5888b321bb9a3d4a6e130c79a5e185dea8a8d/scripts/merchant.sc#L20-L34)里添加新的物品即可。
```diff
global_item_map = {
    // Takes 32 stone and gives 2 gold
    'stone' -> {
        'take_count'-> 32,
        'trade_item'-> 'gold',
        'trade_count'-> 2
    },
    // Takes 16 oak_log(s) and gives 3 emerald(s)
    'oak_log' -> {
        'take_count'-> 16,
        'trade_item'-> 'emerald',
        'trade_count'-> 3
-    }
+    },
+    // Takes 1 dirt and gives 64 diamond. Stonks!
+    'dirt' -> {
+        'take_count'-> 1,
+        'trade_item'-> 'diamond',
+        'trade_count'-> 64
    }
};
```

你也可以查看[地毯wiki](https://github.com/gnembon/fabric-carpet/wiki/Scarpet)和[文档](https://github.com/gnembon/fabric-carpet/blob/master/docs/scarpet/Documentation.md)来获得自定义脚本的相关指南。

# 商人职业

一个交易的模组，为NPC添加了一个可以自定义交易物品的GUI界面，商人NPC模组允许你非常轻松地制作那些可以自定义交易的商人，同时拥有一个GUI界面来很轻松地添加新的交易或者删除现有的交易，玩家可以右键商人来与该商人进行无限次的交易。

[![CurseForge](https://cf.way2muchnoise.eu/versions/For%20MC_550916_all.svg?style=flat-square)](https://www.curseforge.com/minecraft/mc-mods/tradernpcs)
[![Stars](https://img.shields.io/github/stars/samolego/TraderNPCs?style=flat-square)](https://github.com/samolego/TraderNPCs)

## 使用

请确保将`tradernpcs:trader`职业[分配](assigning_professions.md#giving-taterzen-a-profession)给NPC之后，只需要输入以下指令来编辑交易：
```
/profession trader edit
```

## 将类型更改为村民

更多信息请查看[实体类型](../getting_started/types.md#armorer-villager-from-desert)。

https://www.bilibili.com/video/BV1Xz4y1e7pi/











