<p align="center">
  <img src="https://assets.onlybuiltcounts.cn/jc/github/paiban/paiban-mark-c9381beb27b8.svg" width="84" alt="拍办"><br>
  <strong>拍办 · Paiban</strong>
</p>

<p align="center"><strong>团队 AI 助手代答问题、协调任务，重要决定由本人拍板。</strong></p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="https://assets.onlybuiltcounts.cn/jc/github/paiban/paiban-494d6c5d1da2.mp4">观看 13 秒演示</a> ·
  <a href="docs/路演案例/2026-09-06-001-三账号现场演示-操作手册.md">演示手册</a>
</p>

<p align="center">
  <a href="https://assets.onlybuiltcounts.cn/jc/github/paiban/paiban-494d6c5d1da2.mp4"><img src="https://assets.onlybuiltcounts.cn/jc/github/paiban/paiban-preview-9cd85973d664.webp" width="100%" alt="拍办只读示例，从工作台打开待办、查看三份方案和决策记录"></a>
</p>

## 核心功能

- **找同事** · 对方的 AI 助手依据授权资料代答并附上出处；点击「找本人」，对方可在原对话中继续沟通。
- **分配任务** · AI 汇总进展并建议负责人，由本人确认承接；完成后可生成[任务总结](https://assets.onlybuiltcounts.cn/jc/github/paiban/summary-b1bfed8a90cc.webp)。
- **异步开会** · 收集成员意见，由发起人确定参会者与最终决策（暂不支持音视频通话）。
- **创新探索** · 邀请 1–3 位同事独立提交方案，全员提交后统一公开比较。[查看决策界面](https://assets.onlybuiltcounts.cn/jc/github/paiban/decision-b28b6b34e119.webp)
- **团队工作池** · 手动选择需要共享的成果；聊天附件和个人资料默认保留在原工作区。

## 快速开始

只想看效果的话，直接点上方 **13 秒演示**即可。想在自己电脑上跑起来体验，本地演示需要 **Node.js 22+** 和 **Python 3.9+**（只有需要实时 AI 问答时，才需在 `.env` 里配置仅后端使用的 `ACCORD_LLM_API_KEY`）：

```bash
git clone https://github.com/yht-4403/paiban.git
cd paiban
npm ci --ignore-scripts
python3 -m venv .venv
.venv/bin/python -m pip install -r apps/api/requirements.txt
cp -n .env.example .env
```

在仓库根目录分别启动后端和前端：

```bash
# 终端 1
.venv/bin/python tools/run-api.py

# 终端 2
npm run dev
```

打开 <http://127.0.0.1:5186>，选择「体验者一」。首次使用时点击「演练」，等共享资料就绪后退出引导，再打开右侧的「创新探索」待办即可查看演示中的只读方案。

## 当前限制

- 演示组与体验组各有 3 个固定身份，资料相互隔离；固定身份仅供本地演示，尚未接入生产身份认证。
- 异步开会暂不支持音视频通话。

## 文档与许可

[开发指南](DEVELOPMENT.md) · [工作台](https://assets.onlybuiltcounts.cn/jc/github/paiban/workspace-96daa866e875.webp) · [任务分配](https://assets.onlybuiltcounts.cn/jc/github/paiban/assignment-967de32a6c17.webp) · [路演 PDF](docs/参赛材料/2026-09-05-001-拍办路演-盛弘.pdf) · [路演 PPT](docs/参赛材料/2026-09-05-001-拍办路演-盛弘.pptx)

仓库根目录尚未声明开源许可证。第三方代码的来源与许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
