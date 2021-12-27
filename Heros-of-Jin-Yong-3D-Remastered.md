# Heros of Jin Yong 3D Remastered

![主宣传图-616-353](https://user-images.githubusercontent.com/7448857/145429032-4cb357f9-077d-4450-acb2-bea62e9910d6.jpg)


[![license](https://img.shields.io/badge/license-%E9%87%91%E7%BE%A43D%E9%87%8D%E5%88%B6%E7%89%88%E7%A4%BE%E5%8C%BA%E5%8D%8F%E8%AE%AE-blue)](https://github.com/jynew/jynew/blob/main/LICENSE)
[![release](https://img.shields.io/badge/release-v0.1%20inner-brightgreen)](https://github.com/jynew/jynew/releases)
[![Unity Version](https://img.shields.io/badge/unity-2020.3.23.f1c1-blue)](https://unity.cn/releases/lts/2020) 
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue.svg)](https://github.com/jynew/jynew/pulls) 
![commit](https://img.shields.io/github/last-commit/jynew/jynew)<br>
![Contributors](https://img.shields.io/github/contributors-anon/jynew/jynew) 
![fork](https://img.shields.io/github/forks/jynew/jynew?style=social)
![star](https://img.shields.io/github/stars/jynew/jynew?style=social)


[包体下载](https://github.com/jynew/jynew/wiki/%E6%B8%B8%E6%88%8F%E4%B8%8B%E8%BD%BD) | [B站主页](https://space.bilibili.com/1092529660) | [联系我们](mailto://jy_remastered@163.com) | [项目Wiki](https://github.com/jynew/jynew/wiki) | [捐助项目](https://github.com/jynew/jynew/wiki/%E6%8D%90%E5%8A%A9%E9%A1%B9%E7%9B%AE) | [耻辱榜](https://github.com/jynew/jynew/wiki/%E8%80%BB%E8%BE%B1%E6%A6%9C)

[Builds](https://github.com/jynew/jynew/wiki/%E6%B8%B8%E6%88%8F%E4%B8%8B%E8%BD%BD) | [Videos](https://space.bilibili.com/1092529660) | [Contact me](mailto://jy_remastered@163.com) | [Wiki](https://github.com/jynew/jynew/wiki) | [Donate](https://github.com/jynew/jynew/wiki/%E6%8D%90%E5%8A%A9%E9%A1%B9%E7%9B%AE) | [Shame List](https://github.com/jynew/jynew/wiki/%E8%80%BB%E8%BE%B1%E6%A6%9C)



Heros of Jin Yong 3D Remastered is an open world RPG game with turn-based battle system. It is a non-profit game project which remastered the classic game [Legends of Kim-Yong](https://zh.wikipedia.org/wiki/%E9%87%91%E5%BA%B8%E7%BE%A4%E4%BF%A0%E5%82%B3). This project supplies a framework for MODs and secondary development. You can play it on PC, Mac, mobile platform(or other supported platform).

 
> We promise: this project is a non-profit project. We only accept voluntary contributions from enthusiasts. The code, assets, and package are for learning purposes only, please do not use them for any commercial purpose. All commercial uses are not allowed nor authorized by this project. If there is any violation of your rights, please feel free to contact us.

## Project Objectives

* To remastered and pay tribute to the DOS version of the classic game "Legends of Kim-Yong" using the Unity engine.
* To support mods or secondary development for the remaster of Legends of Kim-Yong.
* To provide a open community, and those who are interested in this project can contribute and make it better.
* To provide a full version of single-player game structure, those who are interested in learning how to develop games could use it for reference.


## Screenshots

![1 (1)](https://user-images.githubusercontent.com/7448857/144630410-bc1676eb-b548-41ea-ae54-90c72e9d066d.png)
![2 (1)](https://user-images.githubusercontent.com/7448857/144630415-c2c3b37e-6008-49d9-a690-fc25d995f21c.png)
![3 (1)](https://user-images.githubusercontent.com/7448857/144630418-38aa752d-332a-4e2e-a297-959b921c9316.png)
![4 (1)](https://user-images.githubusercontent.com/7448857/144630403-e35a6772-2442-465c-8a23-c1f5ae0037bc.png)
![5 (1)](https://user-images.githubusercontent.com/7448857/144630913-bb59a38f-4cb2-4312-b5e4-6051d38c3a84.png)
![6 (1)](https://user-images.githubusercontent.com/7448857/144630919-b21370e1-0783-417e-99c3-763e9563d06a.png)

## Roadmap

- [ ] Assets management
  - [x] Update all original character’s painting with new style
  - [x] Remix all original BGM
  - [x] Create 3D model for each character
  - [x] Create 3D model for each martial arts moves  
  - [x] Create all scenes, including RPG and combat scenes
  - [ ] Update all icons for items with our new style
  - [ ] Reproduce the animation for the opening scene
  - [x] Paint the final scene drawing
  - [x] Martial arts effects animation modification
- [x] Stylish shading effect implementation
- [x] Basic system implementation , including map, items, character and combat, etc. 
- [x] Support script instruction system, support visual script editor system
- [x] Completed remastered of the original game 
- [x] Export asset bundle in multi format 
- [x] Completely free and open-source
- [ ] Optimize the game operation performance and code quality(consider adopt URP)
- [ ] Provide MOD development environment and example
- [ ] Provide multiplayer combat mode,  online game examples and demo

## Details of implement
* The core process is driven by script. It supports Lua and visual editing modes, which is very convenient for programming extension instructions
* Logical configuration data is stored using ScriptableObject and provides an ODIN-based visual editing environment. It’s a WYSIWYG model, which means every change of configuration data can be reflected in the game without restarting the game
* For Chess mode, this framework provides a simple greedy algorithm based AI , and it is easy to expand
*Each map is a scene, and maps can be concatenated
*Game archiving using EasySave3 plugin
* UI scheme uses Unity's native UGUI
* Use default rendering pipeline, cartoon rendering style (considering the upgrading to URP , not yet complete)
*The Motion Management section makes extensive use of the Animation plug-in as well as the unity native AnimatorController scheme
*Use Addressable for asset bundle and loading
*UniTask-based asynchronous programming schemes are widely used in this project for logical concatenation and to prevent large callback nesting
*We used third-party libraries on asset stores for the martial arts effects, so if you want to use them, buy them!



## Documents Guide/Tutorial

* [How to build up your local development environment](https://github.com/jynew/jynew/wiki/1.1%E5%87%86%E5%A4%87%E5%BC%80%E5%A7%8B)
* [Tutorial](https://github.com/jynew/jynew/wiki)(Details in developing this project, including how to configure and star the game, lua file modification and programming, etc)
* [Tutorial video](https://github.com/jynew/jynew/wiki/%E9%87%91%E5%BA%B8%E7%BE%A4%E4%BE%A0%E4%BC%A03d%E9%87%8D%E5%88%B6%E7%89%88%E8%A7%86%E9%A2%91%E6%93%8D%E4%BD%9C%E6%95%99%E7%A8%8B) (learning how to build the scenes in the game, add and configure the moves for each character)
* You're more than welcomed to contribute to this project, [Contribution guideline](https://github.com/jynew/jynew/blob/main/CONTRIBUTING.md)for you reference 
* All the assets of this project is in this link.[jynew/jynew_art](https://github.com/jynew/jynew_art)， Please note that all the files in this link can not be used or re-mastered for any commercial purpose.

## Authorization Statement

* The assets in the projects are partially made by ourselves, the rest are obtained on the Internet. 
* The project follows MIT protocol, but [Heros of Jin Yong 3D Remastered Community Assets Protocol](https://github.com/jynew/jynew/tree/main/COMMUNITY_LICENSE_FOR_JYX2) described several cases where the MIT protocol would be over ruined, please read it carefully. 
* If you want to use the external plug-in source code, assets and link libraries contained in the project in other scenarios, be sure to confirm that they comply with their own authorization specifications
* Products, enterprises and individuals that do not comply with the licensing agreement will be published on [Disgrace List](https://github.com/jynew/jynew/wiki/%E8%80%BB%E8%BE%B1%E6%A6%9C)

## Project Structure

![image](https://user-images.githubusercontent.com/7448857/118384406-5b3bc680-b638-11eb-9186-8888b90bcc35.png)


## Include-Plugins

[xlua](https://github.com/Tencent/xLua), [xNode](https://github.com/Siccity/xNode), [UniTask](https://github.com/Cysharp/UniTask), [EasySave3](https://docs.moodkie.com/product/easy-save-3/)

## Reference Project

[kyscpp](https://github.com/scarsty/kys-cpp)

## Additional

This tool is for study only, if you would like to use it, please buy it in the link below :<br>
[Odin Inspector](https://assetstore.unity.com/packages/tools/utilities/odin-inspector-and-serializer-89041)

## Community

* Developer QQ Group 749167552 （Password is the name of this github project）
* Player QQ Group 480072818

