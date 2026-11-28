# 部署说明（5 分钟）

## 1. 建仓库
- 新建一个 **public** 仓库，名字必须**和你的用户名一模一样**：仓库名 `ZoeyTwo`。
- GitHub 会自动提示 "You found a secret! ... is a ✨special✨ repository" —— 看到这句就对了。
- 勾选 "Add a README file" 创建。

> 也可以把本目录直接推上去：
> ```bash
> cd github-profile
> git init -b main
> git remote add origin git@github.com:ZoeyTwo/ZoeyTwo.git
> git add .
> git commit -m "init profile"
> git push -u origin main
> ```

## 2. 已填好的内容
README 里已经是你的信息，无需再改：

- 用户名 `ZoeyTwo`、仓库 `ZoeyTwo/ZoeyTwo`、贪吃蛇路径
- 邮箱 `1180300204@alu.hit.edu.cn`
- B 站 `https://space.bilibili.com/352315732`
- 方向：HarmonyOS 底层 C++ / ArkTS 闭源项目；学习中：NLP / DL

只按需微调 About Me 的措辞，或增删技术徽章即可。

## 3. 开 Actions 权限（贪吃蛇必须）
- 仓库 → Settings → Actions → General → Workflow permissions → 选 **Read and write permissions** → Save。
- 仓库 → Actions → 选中 "generate snake" → Run workflow。
- 跑完后会自动生成 `output` 分支，README 里的蛇图就有了。之后每 12 小时自动更新。

## 4. 效果自检
访问 `https://github.com/你的用户名`，逐项确认：

| 模块 | 出问题时的原因 |
|---|---|
| 波浪头图 / 页脚 | capsule-render 偶尔打不开，刷新即可 |
| 打字机 | readme-typing-svg 域名已迁到 `.demolab.com`，老链接 `herokuapp.com` 会失效 |
| 徽章墙 | shields.io 偶发 429，稍等重试 |
| stats / top-langs | 用户名打错，或首次访问冷启动慢（等 10 秒） |
| streak | 仓库必须 public，私有贡献默认不计 |
| 奖杯 | 同上，且需要至少一次 commit |
| 活动曲线 | 同上 |
| 贪吃蛇 | 没开 Actions 写权限，或 workflow 没跑完 |

## 5. 可选增强
- **3D 贡献图**：fork `yoshi389111/github-profile-3d-contrib`，跑完 action 后把生成的 png 引进来。
- **WakaTime 编码时长**：装 WakaTime 插件 → 用 `athul/waka-readme` action 自动写入。
- **Star History**：`https://api.star-history.com/svg?repos=你的仓库&type=Date`。
- **Metrics 全景图**：`lowlighter/metrics` action，一张图包含语言、star、issue、社区等全部数据。

## 注意
- 所有统计卡依赖第三方免费服务（Vercel 免费额度、GitHub raw），偶尔会挂，属于正常现象，不影响主页本身。
- 私有仓库的 commit 默认不计入统计，需要 stats 卡带 `count_private=true` 且在授权范围内。
