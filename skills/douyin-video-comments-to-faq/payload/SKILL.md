---
name: douyin-video-comments-to-faq
description: "抖音评论回复借助 AI 按成片评论里的问题和卖家已写答案，做成FAQ静帧。这个成片评论转FAQ图和评论FAQ工作室把抖音评论写成问答卡，再排成4到8张FAQ图，也适合评论回复图。"
---

# 抖音评论回复·成片评论转FAQ图

把抖音成片评论，做成每条选定问题一张 FAQ 静帧。交付 4 到 8 张。

## 适用范围与相邻路线

卖家要用已写下的事实做 FAQ 静帧、回答公开抖音评论时，使用本 Skill。

分组的受众原话转到 `comment-voc-miner`。置顶截图卡转到
`comment-pin-card`。异议转演示口播转到
`douyin-comment-to-demo-clip`。

本包只读抖音评论并做 FAQ 静帧，不在抖音上发回复。当前连接没有抖音评论操作时，只用已经粘贴的原话。

## 收集问题

硬输入是：

- 宿主能打开的公开抖音成片链接，或已经复制的评论问题；
- 卖家已经写好的页面或商品事实（每张卡可以印出的答案）；
- 这包要几张，或允许使用默认 4 张。

复用已知 SKU 名称、品牌配色和投放位置。
只补问缺失的硬输入。4 到 8 以外的数量也能做：确认该规模和实时费用。

不要编造评论、用户名、点赞数、价格或答案。可选的品牌图只作版式参考，不是缺失答案的来源。拿到文件不等于同意。

查看卖家提供的每张静帧。记录 MIME 类型、宽、高、画幅、字节大小和是否有 alpha 通道。本地文件检查后，只通过随包客户端上传
（`scripts/mcp_client.py` / `beatra.assets.upload`）。保留返回的产物编号。绝不要把本地路径传给
`beatra.images.generate`、`beatra.images.transform` 或
`beatra.images.edit`。

## 先做免费槽表

任何付费查找或出图前，先写带标签的问题到 FAQ 清单。卖家没有另报 4 到 8 之间的数量时，默认四个槽位。每个槽位记下评论原话、由已确认事实写出的印刷答案、版式（问题、答案、可选页脚）、画布，以及是否用品牌图带版式。

这份清单就是卖家已经粘贴内容上的免费可见结果。规划不是批准。

安全默认：

- 每个槽位一次 `beatra.images.generate`；
- `model: "auto"`，除非卖家选了实时 SKU；
- 每个槽位 `count` 为 1；
- 正方形 2K，除非卖家点名了别的投放比例。

## 查找评论单独一张卡

作品链接并不等于批准查找。卖家要当前连接去读一条公开抖音成片时，按
查询评论（references/comment-lookup.md） 先搜索、再检视，然后出示六字段查找卡并等待：

1. 做什么 — 为点名的成片读一页公开抖音评论
   （`beatra.social.execute`，使用刚检视到的 `operation_key`）。
2. 积分 — `beatra.social.tools.get` 刚刚返回的实时价格。
   引用这个实时数字，不要用记住的数。
3. 几笔 — 一次预付查找。分享链接先要一次解析查找；评论页是第二笔。下一页评论是另一笔费用。
4. 身份 — 每一次 execute 一个新的不透明 `client_request_id`。
5. 若停在这里 — 已粘贴问题的计划仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

不要向卖家展示 `schema_hash`。已确认的查找并不批准出图。查找到终态后，报告载荷、任务编号、终态和
`billing.net_charged_credits`。查找没有模型、画幅或时长可报。

## 确认出图，再确认可选变换或局部修改

查找和出图是分开的付费阶段。每个阶段各自一张六字段卡，每个槽位各自一个不透明 `client_request_id`。

出图前，调用 `beatra.models.list`，能力为 `text_to_image`：

```json
{"capability": "text_to_image"}
```

出示出图卡并等待：

1. 做什么 — 每个点名槽位一张 FAQ 静帧
   （`beatra.images.generate`）。
2. 积分 — 刚读到的 `text_to_image` 价格乘以槽位数。不要复用记忆中的数字。
3. 几笔 — 每个槽位一次付费出图。不要把几条问题合成一次 `count`。
4. 身份 — 每个槽位一个新的不透明 `client_request_id`。
5. 若停在这里 — 带标签的槽表仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

每个出图槽位只通过随包 `scripts/mcp_client.py` 提交一次。用
`beatra.tasks.get` 轮询。读取实际图像 MIME、画幅和大小，以及 `billing.net_charged_credits`。

卖家要已接受的卡片贴近一张品牌静帧时，读取当前的 `image_to_image` 卡片，并在 `beatra.images.transform` 之前等在单独的变换卡上：

```json
{"capability": "image_to_image"}
```

只用 `beatra.images.edit` 在卖家接受一张卡并要求局部修正之后，把那张已接受图作为
`images[0]`。先读取当前的 `image_edit` 卡片：

```json
{"capability": "image_edit"}
```

已确认出图并不批准变换或局部修改。

## 审图、交付与恢复

核对每张静帧是否印出了选定问题，以及是否只印已确认答案。只报告宿主实际看得到的文字。把生成的小字当作审图项，不要当成认证页面声明。每个付费任务到终态后，交付实际字节以及存在的 MIME、画幅和大小，还有 `billing.net_charged_credits`。不要承诺预付估价就是最终扣费。

拿到 `task_id` 后轮询该任务。创建响应丢失时，先用 `beatra.tasks.list` 搜索，再用
`beatra.tasks.get` 核对，然后再重放。只有参数逐字节相同才能复用原标识。问题、答案、静帧、模型或画布变了就是新卡和新标识。只有卖家要求时才取消。

## 执行

每个远程 Beatra 操作都只通过本包随附的
`scripts/mcp_client.py` 调用。把 MCP 工具名放在 `call` 后面，并向标准输入发送一个 JSON 对象。

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "text_to_image"}
```

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "image_to_image"}
```

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "image_edit"}
```

```text
printf '%s' '{"query":"comments","platform":"douyin","capability_family":"comments"}' | python3 scripts/mcp_client.py call beatra.social.tools.search
```

```text
printf '%s' '{"prompt":"Create the approved FAQ still for the named comment question. Print only the confirmed answer.","model":"auto","count":1,"canvas":{"type":"preset","tier":"2K","aspect":"1:1"},"client_request_id":"opaque-faq-01"}' | python3 scripts/mcp_client.py call beatra.images.generate
```

不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级。

## 账户余额

用户问还剩多少积分，或某次实时估价够不够时，调用 `beatra.wallet.get`。问已经扣了多少
时，调用 `beatra.wallet.ledger`。两者都是只读的。不要臆造查余额或充值的工具。也不要把
`wallet.get` 变成每次付费提交前的必需步骤。

模型卡返回里带 `top_up` 块时，按卡片给出的档位和顺序原样转述。不要给档位排高低，不要
贬低其中任何一档，也不要替用户挑。选哪一档是用户自己的事，钱包页会把整份清单摆在他
面前。任何时候都不要凭记忆报档位。

## 按任务查阅的参考

- 槽表、查找、载荷和恢复，读
  抖音评论FAQ工作流（references/workflow.md） 和
  查询评论（references/comment-lookup.md）。
- 授权和非计费注册步骤，读
  安装与认证（references/installation-and-auth.md）
  和 安装注册（references/installation-registration.md）。
- 共用的任务、计费和连接细节，读 任务与结果（references/tasks-and-results.md）、计费、错误与恢复（references/billing-errors-and-recovery.md） 和 随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除时读 卸载与断开（references/uninstall-and-disconnect.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
