<div align="center">

<img src="assets/hero.svg" width="100%" alt="夏天（Tony Xia）— 软件架构师。一张动态控制平面横幅：数据流经网关、领域、数据与 AI 四层。" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1300&color=36BCF7&center=true&vCenter=true&width=700&lines=%E8%BD%AF%E4%BB%B6%E6%9E%B6%E6%9E%84%E5%B8%88%20%C2%B7%20%E7%B3%BB%E7%BB%9F%E4%B8%8E%E9%A2%86%E5%9F%9F%E8%AE%BE%E8%AE%A1;%E5%88%86%E5%B8%83%E5%BC%8F%E7%B3%BB%E7%BB%9F%20%C2%B7%20%E4%BA%91%E5%8E%9F%E7%94%9F%E5%B9%B3%E5%8F%B0;%E7%A7%81%E6%9C%89%20AI%20%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD%20%C2%B7%20%E4%BF%9D%E6%8C%81%E5%A5%BD%E5%A5%87" alt="软件架构师 · 系统与领域设计；分布式系统 · 云原生平台；私有 AI 基础设施 · 保持好奇" />

**软件架构师——边界清晰、系统可靠、基础设施安静省心。**

[🇬🇧 English](README.md) · [我的项目](https://github.com/summer-88?tab=repositories) · [技术博客](https://blog.aigy.fun) · [来聊聊](mailto:xiatian199409@gmail.com)

![主页访客](https://komarev.com/ghpvc/?username=summer-88&label=VISITORS&style=for-the-badge&color=0e75b6)

</div>

---

## 你好，我是夏天 👋

**软件架构师。** 设计后端系统，以及托着它们运行的平台——服务边界清晰、数据流可靠、基础设施安静省心。我喜欢简单的架构图、明确的契约，以及“好解释、难出错”的系统。

### 我擅长什么

| 方向 | 具体是这些 |
|:---|:---|
| **系统与领域设计** | DDD · 限界上下文 · 服务契约 · 清晰的职责边界 |
| **分布式系统** | 事件驱动 · 幂等 · 一致性 · 韧性 |
| **云原生平台** | Kubernetes · GitOps · CI/CD · DevSecOps · 可观测性 |
| **私有 AI 基础设施** | GPU 算力池 · 推理服务 · AI Gateway · RAG · Agent |

往下翻，有画成系统图的技术栈、一个能点的控制台，和几句观点。更长的文字在 [blog.aigy.fun](https://blog.aigy.fun)。

## 我的技术栈，画成一张系统图

<p align="center">
  <img src="assets/architecture.svg" width="100%" alt="技术栈地图：接入与治理、领域服务、数据与一致性、平台与交付、私有 AI 平台五层，由一条动态数据流串联。" />
</p>

<p align="center"><sub>同一套技能，按我理解系统的方式摆出来：从入口到数据，到底下的平台，再到上面的 AI 层。</sub></p>

## 工具箱

<p align="center">
  <img src="https://img.shields.io/badge/后端_·_分布式系统-0e75b6?style=for-the-badge" alt="后端与分布式系统" />
  <img src="https://img.shields.io/badge/Kubernetes_平台工程-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes 平台工程" />
  <img src="https://img.shields.io/badge/私有_AI_基础设施-6D28D9?style=for-the-badge" alt="私有 AI 基础设施" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,kubernetes,docker,aws,terraform,argocd,jenkins,githubactions,prometheus,grafana,redis,kafka,postgres,mysql,python&perline=8" alt="Java、Spring、Kubernetes、Docker、AWS、Terraform、Argo CD、Jenkins、GitHub Actions、Prometheus、Grafana、Redis、Kafka、PostgreSQL、MySQL、Python" />
</p>

<p align="center"><sub>还有不少时间花在 vLLM · Higress · Tekton · Kargo · Argo Rollouts · Harbor · Trivy · Cosign · Vault · Loki · OpenTelemetry · KEDA 上</sub></p>

## 🖥️ 架构师控制台

<sub>没有一行 JavaScript 受到伤害：点一下命令就能“运行”，靠的是 GitHub 原生的 <code>&lt;details&gt;</code>。</sub>

<details>
<summary><code>tony@control-plane:~$ whoami --verbose</code></summary>

```text
夏天（Tony Xia）— 软件架构师

设计后端系统，以及托着它们运行的平台：
清晰的服务边界、可靠的数据流、
Kubernetes 平台，以及私有 AI 基础设施。

最擅长：系统设计、领域建模、分布式一致性、
云原生交付，以及把 LLM 基础设施做得靠谱。
```

</details>

<details>
<summary><code>tony@control-plane:~$ cat principles.md</code></summary>

- **先找边界，再画方框。** 先把领域搞清楚，部署图是结果，不是起点。
- **一致性是一种功能。** 关键链路上：默认幂等、全程留痕、回放随时能触发。
- **让“正确的路”变成“最省事的路”。** 黄金路径和护栏，比讲最佳实践的胶片管用。
- **生产求稳，实验室求新。** 核心保持无聊，边缘大胆试错。
- **离代码近一点。** 从没见过 Pull Request 的架构，只是虚构故事。

</details>

<details>
<summary><code>tony@control-plane:~$ man tony</code></summary>

```text
夏天(1)                       架构师手册                        夏天(1)

名称
    tony — 软件架构师

用法
    tony --design <问题> [--boundaries] [--consistency]
                         [--platform] [--ai] [--coffee]

说明
    设计后端系统，以及托着它们运行的平台：
    清晰的服务边界、可靠的数据流、安静省心的基础设施，还有真正有用的 AI。

选项
    --boundaries     找出系统该在哪里拆——以及哪里不该拆
    --consistency    设计扛得住的消息、幂等与审计留痕
    --platform       在 Kubernetes 上铺路：GitOps、CI/CD、可观测性
    --ai             把 LLM 当基础设施：GPU 算力池、网关、RAG、Agent
    --coffee         以上全部的前提

示例
    tony --design "新服务" --boundaries --consistency
    tony --ai --platform --coffee
```

</details>

`tony@control-plane:~$ exit` — 感谢翻到这里。想聊架构？[给我发邮件](mailto:xiatian199409@gmail.com)。

## 🔥 一些（暂时）不改的观点

- **最好的分布式事务，是你压根没让它发生的那种。**
- **只要业务足够关键，“最终一致”也得有据可查。**
- **AI 治不好烂边界，只会让烂边界更响。**
- **一个你看得懂的单体，胜过十二个你不敢部署的微服务。**
- **可观测性不是一块大屏，是凌晨三点能回答“为什么”。**
- **无聊的技术是一种特性，一个按下去真能用的回滚按钮也是。**

哪条不同意？挺好——值得聊一聊。[说说你的理由](mailto:xiatian199409@gmail.com)。

## 在这些地方找到我

[![邮件](https://img.shields.io/badge/邮箱-欢迎联系-0e75b6?style=for-the-badge&logo=gmail&logoColor=white)](mailto:xiatian199409@gmail.com)
[![博客](https://img.shields.io/badge/博客-一线随笔-222222?style=for-the-badge&logo=rss&logoColor=white)](https://blog.aigy.fun)
[![项目](https://img.shields.io/badge/GitHub-看看我的项目-181717?style=for-the-badge&logo=github)](https://github.com/summer-88?tab=repositories)
<a href="https://www.buymeacoffee.com/xiatian"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="40" alt="请我喝咖啡" /></a>

## 🐍 吃掉我贡献格的蛇

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/summer-88/summer-88/refs/heads/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/summer-88/summer-88/refs/heads/output/github-snake.svg" />
    <img width="100%" src="https://raw.githubusercontent.com/summer-88/summer-88/refs/heads/output/github-snake.svg" alt="正在吃掉夏天 GitHub 贡献格的贪吃蛇动画" />
  </picture>
</p>

<p align="center"><sub>每晚由 GitHub Actions 自动重画。它是唯一被允许吃掉我提交记录的东西。</sub></p>

<details>
<summary>📊 好奇的话，这里有 GitHub 数据</summary>

<br />

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=summer-88&theme=tokyonight" alt="GitHub 档案总览" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=summer-88&theme=tokyonight&utcOffset=8" alt="一天中的高效时段" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=summer-88&theme=tokyonight" alt="各语言仓库占比" />
</p>

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=summer-88&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub 统计" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=summer-88&layout=compact&theme=tokyonight&hide_border=true" alt="常用语言" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=summer-88&theme=tokyonight&hide_border=true" alt="GitHub 连续贡献" />
</p>

</details>

## 🥠 幸运饼干

<p align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="随机的开发者名言" />
</p>

<p align="center"><sub>名言是随机的，这张卡片也是——等几分钟再刷新看看。</sub></p>

<div align="center"><sub>一点好奇心、一杯咖啡，以及数量有点可疑的架构图。☕</sub></div>
