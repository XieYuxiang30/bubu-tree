# BubuTree — 3D 一二布布熊装置艺术页

> 一棵挂着 64 只「一二和布布」小熊的 3D 装置艺术页。打开就是极光穹顶、镜面湖与星光夜庭；点一下「开始蹦迪」，小熊会跟着音乐一起跳舞。

![BubuTree 在线效果](docs/preview.png)

[在线演示](https://xieyuxiang30.github.io/bubu-tree/) · [GitHub 仓库](https://github.com/XieYuxiang30/bubu-tree)

## 在线打开

直接访问 **https://xieyuxiang30.github.io/bubu-tree/**，无需安装、无需登录、无需密码，点开即玩。

## 本项目做了什么

基于 [xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree) 二次创作：

- 把原来的 64 只麻薯青蛙替换为 **64 只 3D 一二布布熊**，随机分布在树上：
  - **一二**：白色圆脸、黑色圆耳、粉色腮红、黑色点眼睛、`w` 形小嘴和黑领结。
  - **布布**：棕色圆脸、浅棕耳内、橙色腮红、黑色点眼睛和 `w` 形小嘴。
- 用 Three.js 基础几何体程序化建模（球体头/身体/耳朵/手脚、点眼睛、腮红、嘴、领结、尾巴），加描边、灯光与材质，渲染成 9 角度转台贴图。
- 保留原项目的 360° 朝向、眨眼、眼神跟随、Q 弹挤压、釉色换装以及打篮球 / 列队 / 律动 / 自由四种模式。
- 按参考图重做正面、背面、侧面；头和身体均为圆形，保留角色原貌并增加立体明暗。
- 将 three.js、canvas-confetti、MediaPipe Hands 及其模型文件放入 `vendor/`，页面离线也能加载；手势控制仍需要 localhost 或 HTTPS 与摄像头授权。

## 玩法

1. 打开页面，左下角出现控制窗口，点「开始蹦迪」。
2. 用任意软件播放音乐，小熊会跟着节拍跳。
3. 拖动画面转视角，滚轮缩放；点小熊肚子会陷下去，按住可以拎起来。
4. 左侧色板实时换装；勾「自动切换」会轮流播放四种模式。
5. 随时按 `Esc` 或点「恢复桌面」立即恢复原样。

## 本地运行

```bash
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

Windows 上也可以双击桌面 `MochiTree` 快捷方式打开。

## 技术

- three.js r128 · Canvas 2D 转台图集 · 自定义 GLSL · Web Audio · MediaPipe Hands
- 角色模型按 [img2threejs](https://github.com/img2threejs/img2threejs) 的程序化建模思路，用代码构建并渲染 9 个角度

## 目录

- `index.html` — 单文件页面与全部逻辑
- `vendor/` — 本地化的第三方库与模型资源
- `docs/cover.jpg` — 原项目封面图
- `docs/preview.png` — 当前版本在线截图

## 致谢与许可

原项目 © 2026 Jennifer Fang，MIT License，感谢 [xjsbx8/mochi-tree](https://github.com/xjsbx8/mochi-tree)。  
「一二和布布」角色 IP 归北京微次元文化创意有限公司及原作者黄小 B 所有；本页面为非商业二创练习，不作商业用途。  
本项目修改部分同样遵循 MIT License（见 [LICENSE](LICENSE)）。
