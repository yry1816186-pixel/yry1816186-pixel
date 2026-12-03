# 关于我

做 AI 应用系统。这一年主要在解决一个具体问题：模型什么时候在编，怎么让它自己承认不知道。

## 在做的三件事

### 寻裳 AiNeed

AI 私人形象定制：基于用户画像（体型/肤色/风格/场合）做穿搭推荐，用 GLM 多模态生成虚拟试衣效果图。
NestJS + React Native 的 monorepo，后端（认证/商品/订单/AI 造型会话）、移动端主流程、
Python AI 服务层都在仓库里，328 次提交。目前暂停，暂停原因写在仓库 README 的现状段里。

[仓库](https://github.com/yry1816186-pixel/AiNeed) · TypeScript / Python · NestJS + RN monorepo

### FAR-Lab

给做研究的人用的工作台。输入一个问题，它去 OpenAlex / arXiv / CrossRef / EuropePMC 取真实文献，
生成若干条互相竞争、可被证伪的假设，最后产出一个能独立复现的研究包。

设计上守一条线：模型只负责提语义，ID、校验、裁决、溯源交给确定性代码。
实验跑不了的时候，它登记一份预注册协议然后等人，不会假装跑过。

[仓库](https://github.com/yry1816186-pixel/FAR-Lab) · TypeScript / Python · 12 阶段流水线 · 288 个测试文件 · CI 全绿

### job-hater

应届生找工作这件事，AI 最容易帮倒忙——编经历、编匹配度、替你投简历。
这个工具反着来：经历必须能溯源到你确认过的原文，匹配结论要给依据和不确定性，
「已投递」只在你亲手确认后生效。数据全部存在本机，没有账号、没有遥测。

[仓库](https://github.com/yry1816186-pixel/job-hater) · Python · CLI / Web / MCP / 浏览器扩展四端 · CI 全绿

## 一点判断

这几个项目的共同点：都在给 AI 划边界，而不是给 AI 加能力。
能自动化的交出去，责任和执行留给人。

## 其他

- **robot-forge-dsh** — 把「我想要一个机器人」变成可买、可造、可验证的完整项目，模型说「做完了」要过六道机器门。绑定 DeepSeek Harness 平台。
- **DaShan** — 早期硬件尝试（ESP32 桌宠），已归档。保留是因为硬件确实打通过了。

想聊 AI 产品，开 issue 就行。
