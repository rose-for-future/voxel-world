# 体素世界 Voxel World

一个类 Minecraft 的网页小游戏，单文件、零构建、零后端。

**在线试玩**：https://rose-for-future.github.io/voxel-world/

## 操作

| 按键 | 动作 |
| --- | --- |
| 点击画面 | 进入游戏（指针锁定） |
| W / A / S / D | 移动 |
| 空格 | 跳跃 |
| 鼠标左键 | 挖方块 |
| 鼠标右键 | 放置方块 |
| 1 - 5 | 切换方块类型（草 / 泥土 / 石头 / 木头 / 树叶） |
| ESC | 释放鼠标 |

## 技术

- Three.js (CDN) + 原生 JavaScript，全部逻辑在一个 HTML 文件里
- 程序化生成地形（伪噪声起伏 + 随机树木）与方块纹理（Canvas 像素噪点）
- 按方块类型分组的 `InstancedMesh`，只渲染暴露面方块，编辑后增量重建
- 逐轴 AABB 碰撞 + 重力跳跃，Raycaster 实现挖/放与方块高亮

本地运行：直接用浏览器打开 `index.html` 即可。
