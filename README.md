# 35117

软件工程本科在读（2029 届）。方向：**AI 应用 / 评测向工程** —— 把模型行为变成能交付、能测量、上线不出事的系统。

## 代表工作

- **[llamacpp-ollama-stack](https://github.com/35117/llamacpp-ollama-stack)**（Python）— 用 llama.cpp + llama-swap 复刻 Ollama 体验：Ollama/OpenAI 兼容桥、人格系统、8GB 显存驻留管理。
- **[BiliMusic-Desktop PR #143](https://github.com/licpp/BiliMusic-Desktop/pull/143)** — 收藏时可当场新建歌单；`+275/−39`、5 个文件，2026-12-11 merged。重试路径复用已创建的歌单，避免失败重试再建同名歌单。
- **[SnowShot #1376](https://github.com/mg-chao/snow-shot/issues/1376)** — 在上游 issue 下补充可复现样本与根因分析（150% 缩放下 1 像素舍入）；上游同日发布修复 `eb6530a6`（1.1.2-beta）。

## 评测方法（本地评测台实测）

- 先问指标在什么情况下会撒谎，再问它现在是多少。
- 云端 judge 与人工分档一致性 κ≈0.09（门槛 0.6）、趋势相关 r 0.55–0.70 时，judge 只作参考、不进总分。
- Hit@3 报 100% 时同时报 Top-1 与「查询是否参与过调参」：排序错和测试集泄漏不看总数看不出来。

## 链接

- 个人站点：https://home.tykx35117.xyz/
