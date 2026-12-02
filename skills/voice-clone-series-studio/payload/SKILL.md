---
name: voice-clone-series-studio
description: "先做一次声音克隆，再用同一把声音持续做出连载、更新和课程旁白。这个AI声音克隆和连载配音工作室用清晰单人样本做出可复用的个人或品牌声音，支持克隆我的声音和音色克隆后把每一期文稿做成同一自定义音色的旁白，适合播客配音、课程连载配音、系列旁白、创作者系列和品牌通知，不用每期重新选声。"
---

# 声音克隆·连载配音工作室

创建一个经授权的可复用音色（或锁定已有音色），安全维护其资料与生命周期，并在每一期连载中以统一响度持续合成为同一主讲声音。音色克隆只是起点，连载台账才是核心成果。

## 适用范围与邻近路由

当用户希望把自己的声音或经授权的品牌声音持续用于播客、课程、创作者系列或定期通知时使用本 Skill，并通过 `scripts/mcp_client.py tools` 核对当前可用工具。

无后续连载计划的单次声音克隆分流至 `voice-cloning-studio`；整本有声书或单人长篇书稿分流至 `ai-audiobook-narration`；无需克隆的课程讲义合集分流至 `course-narration-studio`；多角色配音对话、音色转换、语音转写、音效生成或音轨分轨分流至 `beatra-ai-voice-studio`；口播数字人视频分流至 `founder-ip-avatar-studio` 或 `talking-avatar-video`。

## 必需输入与克制默认值

必需输入包括：

- 一段清晰的单人语音样本，或已处于就绪状态的 `voice_id`；
- 用户直白确认该样本为本人声音或已获说话人明确授权克隆（拥有文件或链接不代表授权，且授权确认必须早于任何本地文件上传）；
- 第一期或下一期文稿，或允许先整理口播版本并在付费合成前展示确认。

实时查看 `voice_clone` 限制条件（调用 `beatra.models.list`）。使用克制默认值（`model: "auto"`、`format: "mp3"`、`speed: 1.0`、`volume: 1.0`、`pitch: 0`），保留原文简繁体字形与方言用词，绝不人工剔除 `/` 停顿标记或生造方括号发声标签。跨期沿用已保存的 `display_name`、`language`、连载名称与专有名词读音表。

克隆完成后的短句试读始终是独立的付费合成任务，需单独确认制作卡并生成新的 `client_request_id`，绝不包含在克隆批准内。

## 标准制作路径

1. **锁定或建立连载主讲音色**：
   - 若连载已固定 `voice_id`，每次都核实当前 `status` 与 `compatible_models`（通过 `beatra.voices.list` 的 `category`、`language`、`gender`、`age_group`、`use_case`、`emotion`、`supports_context`、`supports_direction`、`supports_performance_tags`、`supports_dialogue`、`supports_speech_to_speech` 11 维筛选），在进入分集制作前优先通过返回的 `preview_url` 或免费 `beatra.voices.preview`（`{"voice_id": "..."}`）试听。
   - 切勿在 `voice` 参数中填写显示名称。若需淘汰旧连载音色，严格执行**强制确认 3（`beatra.voices.delete`）**：先确认明确删除意图，先传 `voice_id` 请求提醒文本与 `confirmation_token`，原样转述警告后，仅在用户再次明确确认后才带令牌永久删除。
2. **杂音样本人声分离与克隆模型选择**（新建连载克隆时）：
   - 先取得说话人明确授权，再执行 `python3 scripts/mcp_client.py upload ./voice-sample.wav --mime-type audio/wav` 上传本地样本。
   - 若录音含有环境噪点或背景音乐，在克隆前提供付费预处理：`beatra.audio.process`（`operation: "isolate_voice"`，使用 `source` 字段，支持 4.6 秒–5 分钟、<= 100 MB），按 `beatra.models.list`（`{"capability": "audio_voice_isolation"}`）实时卡片展示独立六要素制作确认卡并获批后再调用 `isolate_voice`。
   - 按语音与音频指南（references/speech-and-audio.md） §5 选择克隆模型，不提及上游厂商名称或内部模型 ID。
   - 生成克隆用 `client_request_id` 或调用 `beatra.voices.clone` 前，必须展示带有克隆实时价格的六要素制作确认卡（路线与模型、精确范围、实时单价与计费基准、时长或数量、付费方式与调用次数，以及此刻中止可保留的免费成果并写明首笔付费前扣费为 0），完成**强制确认 1**。绝不写死积分数字，也不反问确认余额足够。只有用户要求在付费前先听到该声音，或付费克隆被拒绝而拒绝信息提供了免费克隆试听时，才提供免费克隆试听。
3. **启用克隆声音并锁定连载默认配置**：
   - 用户批准制作确认卡后，调用 `beatra.voices.clone` 仅提交一次（`consent_attested: true`），遇到拒绝时按计费、错误与恢复（references/billing-errors-and-recovery.md）处理，并轮询 `beatra.tasks.get`。若直接为 `status == "ready"` 则继续下一步。
   - 当克隆结果或音色列表中的音色状态为 `pending_activation`（**强制确认 2**）时，须在使用该音色前，按语音与音频指南（references/speech-and-audio.md） §5 的步骤 E 处理。
   - 音色就绪后，调用不计费的 `beatra.voices.update`（传入 `voice_id`、`display_name`、`persona`、`use_case`、`make_default: true`）锁定连载主讲音色，省去后续反复选声。
4. **分集文稿编排与免费上限校验**：
   - 当分集旁白需要更精细的停顿、呼吸或节奏指示时，先批准付费智能语音导演（`beatra.speech.prepare_script`，按 `{"capability": "speech_script"}` 核价）。检查 `directed` 与 `scripts[]`，若遇到 `synthesis: null` 则按 `warnings` 修正后再把 `scripts[i].synthesis` 原封不动配新 `client_request_id` 送入合成。48 小时内重调 `prepare_script` 且文本、指令、语种与上下文完全相同而仅改动 `voice`/`model` 时可免二次计费重编译（仍需满足初次预估余额及最多 2 个并发任务上限；切勿一般性地把 `prepare_script` 说成免费）。
   - 调用查看 `text_to_speech` 实时价格（通过 `beatra.models.list`，按 `beatra_weighted_characters` 汉字计 2、其余计 1），并在每期各段落合成前必跑免费 `beatra.speech.validate`（校验 `estimated_duration_seconds` 与参数兼容性）。
5. **分集合成、响度收尾与按期交付**：
   - 展示当期六要素制作确认卡并获明确批准。
   - 每段仅调用一次 `beatra.speech.synthesize`（需要字幕时传 `subtitle_enable: true` 免费获取同步 `SRT`/`VTT`；绝不能传 `subtitles`），仅轮询各自的 `task_id`。
   - 若连载要求播客或课程保持一致输出响度（例如 `-14 LUFS`），查询 `{"capability": "audio_process"}`、批准独立收尾确认卡后，以每次 1 条的串行节奏运行 `beatra.audio.process`（`operation: "normalize_loudness"`，使用 `source` 字段，<= 60 分钟 / <= 300 MB / 输出 >= 1 秒、每日 50 次）。绝不把响度收尾称作免费或专业母带处理服务。
   - 按期数顺序仅交付实际返回的音频、可选字幕与真实 `billing.net_charged_credits`，所有任务 ID 记入本地连载台账，下一期继续复用已锁定的 `voice_id`。

每次 Beatra 操作都必须使用随包 `scripts/mcp_client.py`。不要配置、调用或使用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级回退。

## 必须显式确认的关键节点

`voices.clone` 的授权确认与六要素确认卡、`voices.activate` 的实时启用价格、两步 `voices.delete` 令牌、智能语音导演 `prepare_script` 卡、杂音样本 `isolate_voice` 卡、每期合成段落清单以及 `normalize_loudness` 收尾卡都必须明确确认。样本、音色、文稿、模型或目标响度只要有改动，就是新的付费任务，须重新立卡并使用全新 `client_request_id`。

## 恢复机制与账户余额

绝不把 `beatra.wallet.get` 设成每次付费前的必经卡点，也不要让用户确认自己积分够不够。仅在用户主动询问余额或当前预估是否够用时调用只读 `beatra.wallet.get`，询问扣费记录时调用只读 `beatra.wallet.ledger`。从 `models.list` 返回的卡片含 `top_up` 时须按原顺序逐条转述档位，不排序也不代选。

遇到 `insufficient_balance` 时，逐字原样保留 Beatra 官方说明与完整 `topup_url`，暂停等待用户确认充值完成后，用完全相同的载荷与原 `client_request_id` 原样重放。如果拒绝信息指明了另一条可行的路径，也一并向用户说明，并按计费、错误与恢复（references/billing-errors-and-recovery.md）处理。丢失响应时通过 `beatra.tasks.list` 分页遍历 `next_cursor` 并用 `beatra.tasks.get` 核实；任何改过内容的重做都必须换新 `client_request_id`。

## 按任务查阅参考文档

- 跨工具上限、克隆模型选择、智能语音导演与强制确认细节：查阅 Speech and audio guide（references/speech-and-audio.md）。
- 连载台账字段以及 `isolate_voice`、`voices.clone`、`voices.activate`、`prepare_script`、`validate`、`synthesize` 与 `normalize_loudness` 载荷模板：查阅 Series voice workflow（references/workflow.md）。
- 仅在授权需要处理时查阅：Installation and authentication（references/installation-and-auth.md）。
- 首次使用登记查阅：Installation registration（references/installation-registration.md）。
- 任务与计费明细查阅：Tasks and results（references/tasks-and-results.md） 与 Billing, errors, and recovery（references/billing-errors-and-recovery.md）。
- 内置客户端排障查阅：随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全参阅：更新与安全（references/updates-and-security.md）。
- 仅在用户要求卸载时查阅：Uninstall and disconnect（references/uninstall-and-disconnect.md）。

每一项 Beatra 操作都统一通过随包 `scripts/mcp_client.py` 触发与执行。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
