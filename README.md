# dont-touch-redline 别碰红线

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/zzb666888/dont-touch-redline?style=social)](https://github.com/zzb666888/dont-touch-redline/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/zzb666888/dont-touch-redline)](https://github.com/zzb666888/dont-touch-redline/issues)

单文件 HTML5 小游戏，零依赖、零构建，打开 `index.html` 即可玩，也可直接部署到任意静态托管或小游戏平台。

## 玩法
- 针（小球）自动向前飞，红线屏障带有一个缺口
- 点击 / 触摸控制时机，让针完整穿过缺口得分；碰到红线即结束
- 穿过越多速度越快，难度递增
- 最高分与局数保存在浏览器 localStorage，可暂停、可静音
- 音效用 WebAudio 合成，无外部音频文件；画面为 Canvas 绘制，无图片资源

## 用法
```bash
# 直接用浏览器打开
index.html
# 或起一个静态服务器
python -m http.server 8000
# 然后访问 http://localhost:8000/
```
竖屏 540×960 逻辑分辨率，自适应缩放，适配手机与桌面浏览器。

## 许可证
MIT，见 LICENSE。


## 反馈与贡献
- 试用中遇到问题：欢迎提 Issue，请附输入示例、期望结果和实际结果（注意打码客户/项目信息）。
- 想要新功能：提 Issue 说明使用场景；有代码改进欢迎 PR。
- 如果这个工具帮到了你，欢迎 Star 让更多同行看到。
