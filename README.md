# 琼窗电台 · qcmh-tools

[qcmh.us.ci](https://qcmh.us.ci) 的源代码：对讲机固件刷机站，跑在一台 AWS Free Plan 的 t3.micro 上（悉尼区），nginx + Let's Encrypt HTTPS。

> 2026-12-15 起由原来的「琼窗工具箱」改版为对讲机固件站（工具站旧版在 git 历史里）。

## 内容

- 按品牌/型号分类：泉盛（UV-K1、UV-K5/K6 老版 DP32G030、新版 V3 PY32F071、TK11）、宝锋（UV-5R、UV-82、BF-888S、DM-1701）、AnyTone、欧讯、OpenGD77 机型
- 每个型号页：硬件版本确认、固件下载（官方与开源项目直达链接）、刷机步骤
- 泉盛 K 系列网页刷机（嵌入社区开源 uvtools / uvtools2，Web Serial，需电脑 Chrome/Edge）
- 开机图/中文字体、信道写入（UV Studio、CHIRP）入口

## 文件

- `index.html` — 全部前端（单文件，含样式与脚本，机型数据在脚本 DATA 里）
- `api/server.py` — 旧工具站 API（抖音解析/IP），现站未使用，保留备查

## 部署

```bash
cp index.html /var/www/html/index.html
```

由 Muse 托管维护，每次更新同步推送到本仓库。

## 更新日志

每个版本的更新内容见 [CHANGELOG.md](CHANGELOG.md)（网站内侧边栏「更新日志」同步展示）。
