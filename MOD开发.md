
目前游戏已经有完整的MOD开发框架，开发和调试步骤如下：

## 项目MOD结构概览

你可以使用游戏的基本框架来开发独立的MOD，金庸群侠传本身也是作为一个“MOD”存在，所有的游戏Mod均位于`Assets/Mods`目录下，游戏默认提供一个`SAMPLE`目录，作为新建MOD的参考工程。

你可以直接复制这个目录，来新建一个MOD

一个标准的MOD目录，包含如下目录：

* `SAMPLE.asset` 游戏MOD基础配置文件，包括MOD名称、版本、作者等
* `Configs` 游戏配置表，主要保存各项游戏的数据，包括人物、武功、道具等
* `Lua` 游戏脚本，主要是用来保存游戏事件
* `Maps` 游戏地图，包含战斗地图`BattleMaps`和游戏地图`GameMaps`
* `Models` 角色模型相关配置
* `Skills` 技能展现相关配置
* `BuildSource` 对应资源覆盖相关的目录

## 如何切换游戏运行的MOD？

`Assets/GlobalAssetConfig` -> `游戏MOD` 点击切换
![47E8T ($D}%LMHE9)11PS{6](https://user-images.githubusercontent.com/7448857/178147468-9ab1c147-a6b8-4395-a2e6-81288b291b45.jpg)
![{3P `U3W5P)LS4}SG2IDB@I](https://user-images.githubusercontent.com/7448857/178147471-d4a27bde-9065-4c99-aac6-5c543653bd55.jpg)


## SAMPLE MOD
游戏提供了一个简单的样例工程SAMPLE，切换运行后可以看到

![image](https://user-images.githubusercontent.com/7448857/178147533-b389cd05-f5f6-4376-854d-6795b38fbd3d.png)

## 如何新建一个MOD？

1. 拷贝SAMPLE目录（或JYX2目录）到Assets/Mods下，比如名为SAMPLE2
2. 修改SAMPLE2根目录下的{MOD名}.asset文件，建议修改为SAMPLE2.asset（与目录名相同）
3. 修改文件的MOD ID（如SAMPLE2）、MOD名称（如“苍龙逐日加强版”）、游戏MOD的根目录（必须修改为本目录路径，如Assets/Mods/SAMPLE2），点击“生成索引”
4. 在Addressable Group(Window/Asset Management/Addressables/Groups)面板新建一个Group，建议命名为SAMPLE2，将SAMPLE2目录拖拽到SAMPLE2 Group下

![image](https://user-images.githubusercontent.com/7448857/179347188-6e919802-0c00-4ff4-9061-257b298f9d2e.png)



## 如何在MOD中替换图片？（或其他资产）

以道具图标为例，将图片导入到MOD/{your mod name}/BuildSource/Items 目录，对应保存好ID名称（png格式）

调整道具图片属性：
1. 修改道具格式为Sprite(2D and UI)
2. 修改Addressable为Assets/BuildSource/Items/{xxx}.png

![image](https://user-images.githubusercontent.com/7448857/179346598-35a60c90-298b-4da4-a917-8ab78d0647dd.png)

3. 打开Addressable Groups面板(Window/Asset Management/Addressables/Groups)，将资源拖拽到对应MOD名字的Group下

![image](https://user-images.githubusercontent.com/7448857/179346664-5ba32552-e502-41bf-b9f6-cae57b10a85b.png)


## 其他更多问题

* [我如何编辑游戏中的Lua脚本？](https://github.com/jynew/jynew/wiki/Lua%E8%84%9A%E6%9C%AC)
* [如何将脚本挂接到场景中？](https://github.com/jynew/jynew/wiki/%E4%BA%8B%E4%BB%B6%E8%A7%A6%E5%8F%91%E5%99%A8)
* [游戏的详细运行机制是怎样？](https://github.com/jynew/jynew/wiki/1.5%E6%90%AD%E5%BB%BA%E6%B8%B8%E6%88%8F%E4%B8%96%E7%95%8C%E5%B7%AE%E5%BC%82%E8%A7%A3%E5%86%B3%E5%8A%9E%E6%B3%95)
