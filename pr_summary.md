# 工作成果总结

> 统计周期：2026-04-11 ~ 2027-01-01 | 共 694 个 PR（已合并 596 · 关闭未合并 26 · 待合并 70）
> 最后更新：2027-01-01
> 作者：@ihoooohi · 仓库：Vispie-AI/VisPie_backend

---

## 一、Bug 修复（fix:）

### [#20926](https://github.com/Vispie-AI/VisPie_backend/pull/20926) fix(taplot-admin): close four gaps in the quota pool's Agent view
- **日期**：2027-01-01 | **状态**：✅ 已合并
- **问题**：号池监控「Agent」标签存在四处缺陷：标签页URL无法直接分享、分组逻辑误判轻度用户、账本缺天不提示易误读、键盘无法触发悬停提示。
- **修复**：同步内外层URL使标签可直接链接，修正分组阈值（≥1次成功算用过），缺失账本天数在图上明示，为行元素补全键盘焦点tooltip。
- **成果**：只读监控页可靠性提升，分组准确无Agent换组，无障碍访问通过键盘可正常触发提示。
### [#20875](https://github.com/Vispie-AI/VisPie_backend/pull/20875) fix(admin): keep the CI cost page's GCP caption clear of the bars
- **日期**：2026-12-31 | **状态**：✅ 已合并
- **问题**：CI 成本页面的 GCP 说明文字与柱状图重叠，影响可读性。
- **修复**：调整说明标签的位置，确保其不与图表柱子交叉遮挡。
- **成果**：GCP 费用图表文字说明清晰可见，界面展示更整洁。

### [#20718](https://github.com/Vispie-AI/VisPie_backend/pull/20718) fix(taplot-admin): GCP 费用 V2 keeps no half-filled bill and says when a grant expired
- **日期**：2026-12-31 | **状态**：✅ 已合并
- **问题**：GCP 费用 V2 标签页在授权过期时不提示，且可能展示不完整的账单数据。
- **修复**：增加授权到期提醒，并过滤掉未完全填充的账单记录，避免展示半截数据。
- **成果**：GCP 费用 V2 数据展示更可靠，授权状态透明，用户体验提升。

### [#20647](https://github.com/Vispie-AI/VisPie_backend/pull/20647) fix(taplot-pool): store idle Space snapshots in the disk's region
- **日期**：2026-12-30 | **状态**：✅ 已合并
- **问题**：闲置 Space 快照存储时未按磁盘所在区域存放，导致跨区快照产生额外费用及延迟。
- **修复**：修改快照存储逻辑，确保快照保存在与磁盘相同的区域。
- **成果**：快照存储成本降低，跨区延迟消除，资源管理更合规。

### [#19751](https://github.com/Vispie-AI/VisPie_backend/pull/19751) fix(admin): reconcile novel–drama matches across adaptation, similarity and breakdown filters
- **日期**：2026-12-28 | **状态**：✅ 已合并
- **问题**：内容研究页切换改编/相似剧情时统计口径不一致，拆解状态下筛选条件意外重置。
- **修复**：统一两类关系去重逻辑，切换拆解时保留关系和搜索，各统计指标独立分组。
- **成果**：可准确对比改编和相似剧情的书/剧/关系对数量，翻页与视图切换不影响总计。
### [#19611](https://github.com/Vispie-AI/VisPie_backend/pull/19611) fix(admin): D1 & funnel shows Meta's iOS and Android spend by platform
- **日期**：2026-12-26 | **状态**：🔀 待合并
- **问题**：后台「D1 & funnel」页选安卓或 iOS 时，仍将两个平台的 Meta 花费总数都计入该平台，导致数据错误。
- **修复**：为各平台过滤 Meta 广告数据，选安卓或 iOS 时只显示对应平台的花费、点击、安装及安装成本。
- **成果**：后台获客页数据按平台准确拆分，各平台数据独立展示，选全部时保持原有逻辑不变。

### [#19514](https://github.com/Vispie-AI/VisPie_backend/pull/19514) fix(breakdown): keep known pairs outside top-k in recall candidates
- **日期**：2026-12-25 | **状态**：✅ 已合并
- **问题**：已知改编对若排名超出 top-k 范围，会被排除在候选集外，导致下游相似度计算遗漏这些重要配对。
- **修复**：修改 recall() 逻辑，始终将 key in known 的配对保留在 candidates.jsonl 中，不受 top-k 限制。
- **成果**：已知改编对不再因排名靠后而被漏掉，下游相似度评分覆盖更完整。

### [#19451](https://github.com/Vispie-AI/VisPie_backend/pull/19451) fix(taplot-quota): keep summaries 5 minutes apart so none is dropped
- **日期**：2026-12-25 | **状态**：🔀 待合并
- **问题**：号池报警"原因"字段有时丢失，根因是两份总结在5分钟内连续写入，Google策略只转发第一条，第二条直接被丢弃。
- **修复**：确保两份总结之间至少间隔5分钟，未到时间的先暂存下次再发；并将新策略编号登记进清单。
- **成果**：报警"原因"字段不再丢失，第9分钟最关键总结的优先级得到保证，报警内容更准确完整。
### [#19150](https://github.com/Vispie-AI/VisPie_backend/pull/19150) fix(admin): the quota pool page says when Claude is somewhat slower than usual
- **日期**：2026-12-24 | **状态**：✅ 已合并
- **问题**：号池监控页「快慢」结论阈值过高（慢40%以上才提示），实际慢37%时却显示"和平时一样快"。
- **修复**：将判断分三级——15%内为"差不多"，15%–40%为"慢一点"，40%以上为"变慢了"。
- **成果**：页面能准确反映实际速度变化，P90慢37%时也能正确提示"比平时慢一点"。

### [#19126](https://github.com/Vispie-AI/VisPie_backend/pull/19126) fix(admin): open the quota pool page without waiting for its sources, drop the old machine
- **日期**：2026-12-24 | **状态**：✅ 已合并
- **问题**：号池监控页首次打开需等所有数据来源响应，因次要接口超时最慢达15秒才能显示。
- **修复**：后台定时预读数据并缓存；次要数据1秒未返回则先显示页面约3秒后自动补充；移除旧机器taplot-batch。
- **成果**：页面打开无需等待，提升用户体验，同时去除已停用旧机器的监控数据。

### [#19066](https://github.com/Vispie-AI/VisPie_backend/pull/19066) fix(admin): quota pool page no longer calls all-failed steady or a quiet hour stale
- **日期**：2026-12-24 | **状态**：✅ 已合并
- **问题**：号池监控页结论不准：全部借号失败时仍显示"很稳"，空闲20分钟就误报数据停滞。
- **修复**：重算借号健康度，0次成功时明确报障；区分"没人借号"和"采集停了"两种空闲状态。
- **成果**：修复3条Amy指出的误判，监控结论更准确，不再误导运营。

### [#19025](https://github.com/Vispie-AI/VisPie_backend/pull/19025) fix(agent-gateway): move the usage collector to taplot-quota and keep its state
- **日期**：2026-12-24 | **状态**：✅ 已合并
- **问题**：号池2026-12-23从taplot-batch迁移到taplot-quota后，用量采集程序未随迁，看板从16:02起停止更新。
- **修复**：更新采集程序启动参数指向新机器路径，后台新增认证taplot-quota机器，并编写install.sh实现安全迁移。
- **成果**：采集程序成功部署到新机器，数据看板恢复正常更新，历史累计数据完整保留。
### [#19017](https://github.com/Vispie-AI/VisPie_backend/pull/19017) fix(quota-pool): undo brings back sign-ins that were renewed half way
- **日期**：2026-12-23 | **状态**：🔀 待合并
- **问题**：号池搬家脚本在目标机器中途续登后，撤销和继续两条路都走不通，只能手工挪文件。
- **修复**：撤销时自动将已续期登录加密送回原机器，遇到冲突暂停让人决定留哪份。
- **成果**：搬家中断场景可安全恢复，无需重新登录，任何数据都不丢失。

### [#19012](https://github.com/Vispie-AI/VisPie_backend/pull/19012) fix(personal-accounts): never bill a turn past a colleague's dead sign-in
- **日期**：2026-12-23 | **状态**：🔀 待合并
- **问题**：同事登录失效时仍走公司付费兜底，违反 11-14 决策，旧测试也与代码矛盾。
- **修复**：会话中碰到任何失效登录均不走付费路径，直接提示重新登录；等待限流仍保留。
- **成果**：避免因失效登录产生意外计费，决策文档与代码行为重新一致。

### [#17984](https://github.com/Vispie-AI/VisPie_backend/pull/17984) fix(vmos): 从作品片头实测出画时间，排除截图和剧情选择等待
- **日期**：2026-12-17 | **状态**：✅ 已合并
- **问题**：云手机巡检续播时，误将选项等待时间计入首帧加载耗时，导致出现29.6秒的虚假慢加载告警。
- **修复**：从作品片头实播开始计时，将截图检测与视频首帧出画分开处理，缺少可靠计时时保留未测得状态。
- **成果**：首播和选项等待分开计时，16项测试全部通过，彻底消除因续播造成的误告警。

### [#17967](https://github.com/Vispie-AI/VisPie_backend/pull/17967) fix(taplot): enable VMOS prechecks for a single verified runner
- **日期**：2026-12-17 | **状态**：✅ 已合并
- **问题**：后台VMOS节点已部署，但负责取任务的云手机实例访问时返回403，导致预检结果无法回写。
- **修复**：只识别一台经Google验证的专属运行实例，每次取一项任务，手机测试后结果回写原提交，人工跳过后晚到结果自动拒绝。
- **成果**：指定实例可正常轮询预检队列并回写结果，共享服务账号不入审核白名单，权限边界明确。
### [#17748](https://github.com/Vispie-AI/VisPie_backend/pull/17748) fix(admin-deploy): 允许 Zuocan AI 合并 Amy 审核通过的提交后自动发布
- **日期**：2026-12-16 | **状态**：🔀 待合并
- **问题**：Zuocan AI 合并 Amy 批准 PR 后自动发布被拒，因合并者不在名单。
- **修复**：将 `zuocan-ai-git[bot]` 加入 Taplot Admin 发布名单。
- **成果**：Zuocan AI 合并后可触发自动发布，其余路径不受影响。

### [#17598](https://github.com/Vispie-AI/VisPie_backend/pull/17598) fix(taplot-admin): save model ratings without reloading the comparison page
- **日期**：2026-12-15 | **状态**：✅ 已合并
- **问题**：评分提交后页面发生 303 跳转，导致视频播放器重建、比较模式和音频被重置、其他脚本草稿丢失。
- **修复**：将评分表单改为同源 fetch 异步提交，保留 CSRF 校验和重定向兜底，仅刷新进度和已提交数据，不重建播放器。
- **成果**：评分后播放位置、比较模式、音量和草稿均完整保留，97 个 QA/管理员表单测试本地全部通过。

### [#17438](https://github.com/Vispie-AI/VisPie_backend/pull/17438) fix(taplot): start Auto at 720p and prefer 1080p on known fast connections
- **日期**：2026-12-14 | **状态**：✅ 已合并
- **问题**：Taplot 互动剧自动画质首帧始终以 480p 开始，即使网速足够也无法在首帧选择更高分辨率。
- **修复**：普通网络下将 Auto 初始目标提升至 720p，已知快速连接设备在有对应片源且上限允许时优先 1080p。
- **成果**：Dead Girlfriend 等标准互动剧首帧可正确以 720p 或 1080p 播放，弱网和省流模式仍走 480p。

### [#17406](https://github.com/Vispie-AI/VisPie_backend/pull/17406) fix(taplot-admin): display AI QA screening results directly without folding
- **日期**：2026-12-13 | **状态**：✅ 已合并
- **问题**：盲评详情页的 AI 初筛结果条与视频下方质检卡片藏在折叠块内，评审者须手动展开才能查看筛查结论。
- **修复**：将 AI 初筛条与逐槽质检徽章改为直接可见，并更新回归断言确保无需展开即可检测到这些元素。
- **成果**：盲评页初筛信息开箱即见，`go test -race` 全量通过。

### [#17399](https://github.com/Vispie-AI/VisPie_backend/pull/17399) fix(taplot-admin): inject qaModelEvalScript & CSP hash on /qa/model-eval list page
- **日期**：2026-12-13 | **状态**：✅ 已合并
- **问题**：`qaModelEvalScript` 与 CSP 哈希仅注入评测详情页，列表页缺失导致"展开模型"按钮、即时搜索框和快捷评测按钮全部失效。
- **修复**：在列表页处理器同样注入脚本与 CSP 哈希，并添加回归断言验证列表页包含正确的 `Content-Security-Policy` 头。
- **成果**：列表页全部交互功能恢复正常，回归测试通过。

### [#17395](https://github.com/Vispie-AI/VisPie_backend/pull/17395) fix(taplot-admin): show blind Version A/B in auto-screening table and per-slot L0/L1 badges under videos
- **日期**：2026-12-13 | **状态**：✅ 已合并
- **问题**：盲评运行页自动初筛表格仅显示"匿名模型 #1/#2"，未标明槽位（版本 A/B），评审者无法准确定位问题视频。
- **修复**：单脚本盲评按加密洗牌顺序显示"版本 A/B"，每个视频卡下方新增 L0/L1 徽章与失败原因，揭盲后附带"模型名（版本 A）"。
- **成果**：评审者可一眼定位问题槽位，测试断言确认无真实模型名泄漏，全量通过。
### [#17183](https://github.com/Vispie-AI/VisPie_backend/pull/17183) fix(superagent): stop retrying lark-send-gate permanent blocks (exit 6) and avoid placeholder acks in shared-amy
- **日期**：2026-12-10 | **状态**：✅ 已合并
- **问题**：feishu-channel.ts 未识别 lark-send-gate 返回 exit 6（永久拒绝），导致 Outbox 每 5 分钟死循环重试 142+ 次，Amy 健康状态持续报错近 12 小时。
- **修复**：识别 exit 6 为永久拒绝并立即停止重试，同时过滤 shared-amy 中的占位确认语，避免被闸门误拦截。
- **成果**：消除持续重试风暴，Amy SuperAgent Outbox 健康状态恢复正常运行。
### [#17040](https://github.com/Vispie-AI/VisPie_backend/pull/17040) fix(taplot-release): drop DeepSeek API from release notice headlines and store review summaries
- **日期**：2026-12-10 | **状态**：🔀 待合并
- **问题**：Taplot 发版通知卡片标题与商店过审总结硬编码调用 DeepSeek API，存在密钥管理风险。
- **修复**：移除 DeepSeek 硬编码，改为可选订阅号池网关，未配置时自动降级使用 PR 内置文案。
- **成果**：彻底解耦 DeepSeek 依赖，发版通知系统更灵活且安全。

### [#17027](https://github.com/Vispie-AI/VisPie_backend/pull/17027) fix(dsh,amy-dsh): move session titles, chat routing defaults, and amy-staging off DeepSeek API
- **日期**：2026-12-09 | **状态**：✅ 已合并
- **问题**：会话标题生成、聊天路由默认配置及 amy-staging 仍在调用按量 DeepSeek API，消耗公司余额。
- **修复**：将三处 DeepSeek 高频调用切换至 Claude 订阅号池，并移除 quota-pool 中的 DeepSeek 白名单例外。
- **成果**：内部高频调用完成迁移，公司 DeepSeek 余额留给外部必要场景使用。
### [#16635](https://github.com/Vispie-AI/VisPie_backend/pull/16635) fix(taplot-player): works with their own begin() resume at the second too
- **日期**：2026-12-08 | **状态**：✅ 已合并
- **问题**：145 部直播作品中有 22 部使用自定义 `begin()`，导致续播时断点读取逻辑从未执行，仍从场景 0 重启。
- **修复**：将断点秒数读取移至 Continue 按钮的处理函数（每部作品均有此按钮），并在 `newGame()` 中清除记录以确保新游戏从 0 开始。
- **成果**：所有自定义 `begin()` 的作品现可正确从中断秒数续播，测试套件 42/42 通过。
### [#16613](https://github.com/Vispie-AI/VisPie_backend/pull/16613) fix(taplot-player): Continue resumes the scene at the second it was left
- **日期**：2026-12-07 | **状态**：🔀 待合并
- **问题**：续看短剧时场景从 0 秒重播，不保存中断秒数。
- **修复**：每 2 秒写入播放位置记录，Continue 时 seek 到上次秒数。
- **成果**：续看精准恢复中断进度，观看连贯性提升。
### [#16471](https://github.com/Vispie-AI/VisPie_backend/pull/16471) fix(taplot-player): scrubber length & drag fix
- **日期**：2026-12-06 | **状态**：🔀 待合并
- **问题**：返回后进度条缩短，播放中无法手指拖动。
- **修复**：修正返回后保持完整长度并支持拖动手势。
- **成果**：进度条恢复正常，用户可流畅拖动播放位置。

### [#16330](https://github.com/Vispie-AI/VisPie_backend/pull/16330) fix(game-teardown-eval): omit gcloud cat -r when GCS object fits within max bytes
- **日期**：2026-12-03 | **状态**：✅ 已合并
- **问题**：`gcloud cat -r` 在文件小于范围上限时报错退出，纯 GCS 游戏蓝图与档案读取失败，评分误判为 39.7% C。
- **修复**：文件小于上限时省略 `-r` 参数，超出时将边界截断至 `max_bytes-1`。
- **成果**：四款纯 GCS 游戏全部恢复至 100.0% A 级评分，新增回归单元测试。
### [#15763](https://github.com/Vispie-AI/VisPie_backend/pull/15763) fix(taplot): compute signed-out Continue playing progress for interactive packages
- **日期**：2026-11-30 | **状态**：🔀 待合并
- **问题**：未登录用户首页互动包"继续播放"进度条始终为空。
- **修复**：添加本地场景追踪并统一进度计算逻辑。
- **成果**：未登录用户可正确看到互动包播放进度。

### [#14974](https://github.com/Vispie-AI/VisPie_backend/pull/14974) fix(amy): preserve Lark quoted card content and identity
- **日期**：2026-11-26 | **状态**：✅ 已合并
- **问题**：回复 Lark Card 2.0 折叠面板时 Amy 丢失引用内容。
- **修复**：读取折叠 Markdown 并优先卡片正文，传父级 ID 给 DSH。
- **成果**：新增回归测试覆盖，Amy 343 + DSH 213 个测试全通过。

### [#13894](https://github.com/Vispie-AI/VisPie_backend/pull/13894) fix(playtest): retry on another iPhone when Safari is unreachable on this one
- **日期**：2026-11-19 | **状态**：✅ 已合并
- **问题**：Device Farm 两台特定 iPhone 15 的 Safari 无法连接 Web Inspector，每批最多 8 部剧被记为未完成。
- **修复**：遇到 Safari 不可达时自动结束当前会话并切换到另一台设备重跑，最多连续换机两次。
- **成果**：排除问题设备的干扰，summary.json 新增 safari_unreachable_phones 字段便于追踪。
### [#12879](https://github.com/Vispie-AI/VisPie_backend/pull/12879) fix(amy): bound memory while recovering Lark request history
- **日期**：2026-11-13 | **状态**：✅ 已合并
- **问题**：Amy 恢复 Lark 请求历史时存在内存无界增长问题。
- **修复**：对恢复 Lark 请求历史时的内存使用设置上界限制。
- **成果**：内存泄漏风险消除，Amy 长期运行稳定性提升。

### [#12245](https://github.com/Vispie-AI/VisPie_backend/pull/12245) fix(infra-amy): isolate cleaner failures and restore truthful GC monitoring
- **日期**：2026-11-08 | **状态**：✅ 已合并
- **问题**：Infra Amy 清理器失败时 GC 监控数据不准确。
- **修复**：隔离清理器失败路径，恢复真实 GC 监控上报。
- **成果**：GC 监控指标恢复准确，故障定位能力增强。
### [#12104](https://github.com/Vispie-AI/VisPie_backend/pull/12104) fix(infra-amy): expose session scheduling tools
- **日期**：2026-11-06 | **状态**：✅ 已合并
- **问题**：Infra Amy 的 full 预设缺少调度工具，R-007 会话无法创建一次性定时任务。
- **修复**：在 full 预设中挂载已安装的 DSH 调度工具，并通过 profile 测试验证覆盖。
- **成果**：Infra Amy 恢复调度能力，profile 测试 12 项全部通过，已合并。

### [#11941](https://github.com/Vispie-AI/VisPie_backend/pull/11941) fix(infra-amy): read merged Lark forwards and refresh progress cards
- **日期**：2026-11-05 | **状态**：✅ 已合并
- **问题**：Lark 合并转发消息的读取逻辑过滤了转发父消息，子消息附件丢失资源归属，进度卡去重键忽略已用时间导致卡片无法刷新。
- **修复**：修正合并转发读取和附件归属逻辑，使进度卡每10秒刷新已用时间，终态更新反复失败时回退为幂等回复。
- **成果**：合并转发及其图片/视频/文档附件可被正确识别处理，进度卡在请求期间实时更新，311项传输测试和4项媒体能力测试全部通过。

### [#11719](https://github.com/Vispie-AI/VisPie_backend/pull/11719) fix(grafana): keep quota failure time and cause visible
- **日期**：2026-11-04 | **状态**：🔀 待合并
- **问题**：Grafana 配额事件表字段顺序将重置/账户字段排在故障时间和原因之前，半宽布局导致重要列被隐藏。
- **修复**：将配额趋势图和事件表拆分为各自的全宽行，并应用时间/原因/剩余/重置优先的显式字段排序。
- **成果**：故障时间和原因成为首列，配额信息一目了然，表格和趋势图各占全宽展示，呈现更清晰。

### [#11715](https://github.com/Vispie-AI/VisPie_backend/pull/11715) fix(infra-amy): preserve incumbent Door imports and qualify quota delivery
- **日期**：2026-11-04 | **状态**：✅ 已合并
- **问题**：配额 Door 叠加层将现有 lark_bot.py 替换为依赖固定基础镜像中缺少组件的新模块，导致 Uvicorn 启动失败。
- **修复**：仅将四处配额传输变更应用到固定的现有 bridge 文件，保留其原有导入结构和行为。
- **成果**：ASGI 完整导入成功，22 项请求归属/进度测试和真实交付循环/卡片/回执配额 fixture 全部通过。
### [#11666](https://github.com/Vispie-AI/VisPie_backend/pull/11666) fix(infra-amy): annotate the second verified historical quota failure
- **日期**：2026-11-03 | **状态**：🔀 待合并
- **问题**：Infra Amy历史上第二个`internal_failure`收据缺少具体的Codex用量限额失败标注。
- **修复**：用精确的trace `56675fca...` 和时间戳 `2026-11-03T16:49:07Z` 将该历史收据补标为Codex用量耗尽错误。
- **成果**：历史故障原因清晰可追溯，失败记录的准确性进一步提升。

### [#11651](https://github.com/Vispie-AI/VisPie_backend/pull/11651) fix(infra-amy): show concrete failure causes in Lark and Grafana
- **日期**：2026-11-03 | **状态**：✅ 已合并
- **问题**：Infra Amy将Codex用量限额失败上报为通用错误，Lark和Grafana无法显示具体故障原因。
- **修复**：保留`model_usage_limit`等终端错误分类贯穿harness、卡片投递和请求收据，确保故障原因精确透传。
- **成果**：Codex用量耗尽及安全拒绝等故障在Lark和Grafana中均可显示具体原因，含精确时间戳的历史事件注释。

### [#11543](https://github.com/Vispie-AI/VisPie_backend/pull/11543) fix(taplot-admin): find staff workspaces in credit top-up search
- **日期**：2026-11-02 | **状态**：✅ 已合并
- **问题**：Credit充值搜索无法找到员工个人工作区，因为其没有客户信用钱包。
- **修复**：选择器新增员工工作区选项，并打开所有者的个人配额行进行充值。
- **成果**：员工信用充值搜索恢复正常，客户钱包充值流程不受影响。

### [#11533](https://github.com/Vispie-AI/VisPie_backend/pull/11533) fix(infra-amy): recover Codex availability failures once on Sonnet
- **日期**：2026-11-02 | **状态**：✅ 已合并
- **问题**：Codex连接超时、HTTP 429及5xx错误会直接中止Infra Amy，无法返回答案。
- **修复**：在输出前添加一次Sonnet 5.5路由备用请求，保留原始输入、工具及取消信号。
- **成果**：Codex可用性故障可恢复一次，598个测试全部通过，安全拒绝等场景仍为终止态。

### [#11483](https://github.com/Vispie-AI/VisPie_backend/pull/11483) fix(grafana): show cleanup amounts per hour
- **日期**：2026-11-02 | **状态**：✅ 已合并
- **问题**：清理趋势曲线在重叠一小时窗口中重复计算删除量，数据虚高。
- **修复**：将曲线替换为按小时独立柱状图，每小时桶仅统计该时段的删除量。
- **成果**：六个非零小时的删除总量与累计卡片完全吻合，28个监控测试全部通过。

### [#11481](https://github.com/Vispie-AI/VisPie_backend/pull/11481) fix(grafana): show cumulative Infra Amy cleanup curve
- **日期**：2026-11-02 | **状态**：✅ 已合并
- **问题**：清理趋势面板在重叠一小时窗口内重复计算每次删除，导致数据翻倍。
- **修复**：面板37改为读取与累计总卡片相同的持久累计表达式，展示为阶梯曲线。
- **成果**：最新数据点与累计卡片一致，21个监控测试全部通过，其他面板无变动。

### [#11479](https://github.com/Vispie-AI/VisPie_backend/pull/11479) fix(infra-amy): show model safety refusals on Lark cards
- **日期**：2026-11-02 | **状态**：✅ 已合并
- **问题**：模型因安全策略拒绝请求时，Infra Amy仅显示通用错误卡片，缺乏明确说明。
- **修复**：新增🛡️模型安全拦截卡片类型，明确提示该轮次因网络安全防护被拦截且未完成。
- **成果**：194个harness测试和278个Python测试全部通过，安全拦截场景可正确显示专属卡片。
### [#10587](https://github.com/Vispie-AI/VisPie_backend/pull/10587) fix(infra-amy): measure the worker PVC without ConfigMap volumes
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：Infra Amy worker 的 PVC 容量度量被 ConfigMap 卷污染，导致存储用量统计不准确。
- **修复**：剥离 ConfigMap 卷后单独采集 worker PVC 指标，确保度量仅反映真实存储占用。
- **成果**：Grafana 中 worker PVC 用量数据准确，运维可靠性提升。

### [#10581](https://github.com/Vispie-AI/VisPie_backend/pull/10581) fix(george): preserve group root sessions and isolate task context
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：George 组根会话在任务切换时被意外清除，造成上下文隔离失效。
- **修复**：修复会话保留逻辑，确保组根会话持久化并对各任务上下文独立隔离。
- **成果**：George 多任务并发稳定性显著改善，上下文隔离符合预期。

### [#10574](https://github.com/Vispie-AI/VisPie_backend/pull/10574) fix(infra-amy): collect OOM after containerd exit race
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：containerd 退出竞态导致 OOM 事件采集丢失，影响内存异常诊断。
- **修复**：在 containerd 退出竞态后增加 OOM 采集补偿逻辑，确保事件不丢失。
- **成果**：OOM 事件完整记录，基础设施内存问题可被及时发现和追溯。

### [#10533](https://github.com/Vispie-AI/VisPie_backend/pull/10533) fix(monitoring): show Infra Amy request summary in Grafana
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：Infra Amy 请求汇总面板在 Grafana 中未正常展示，监控可见性不足。
- **修复**：修正面板配置，使 Infra Amy 请求汇总数据正确渲染在 Grafana 仪表板中。
- **成果**：运维团队可在 Grafana 直接查看 Infra Amy 请求概况，响应效率提升。

### [#10532](https://github.com/Vispie-AI/VisPie_backend/pull/10532) fix(monitoring): finish Infra Amy dashboard import and panel labels
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：Infra Amy 监控仪表板导入不完整，面板标签缺失影响可读性。
- **修复**：补全仪表板导入流程并完善各面板标签，确保监控视图信息完整。
- **成果**：Infra Amy 专属 Grafana 仪表板完整可用，监控覆盖率达到预期。

### [#10454](https://github.com/Vispie-AI/VisPie_backend/pull/10454) fix(dashboard): include the full Pacific day in date filters
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：数据看板日期过滤器未覆盖完整的太平洋时区全天，导致边界数据缺失。
- **修复**：调整日期过滤器时区边界，确保太平洋时区全天数据均被纳入统计。
- **成果**：数据看板日期维度完整性修复，统计结果与实际数据一致。

### [#10449](https://github.com/Vispie-AI/VisPie_backend/pull/10449) fix(dashboard): preserve missing TikTok plays and show confirmed zero correctly
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：TikTok 播放量缺失时被错误置零，导致确认零值与数据缺失无法区分。
- **修复**：区分缺失播放量和确认零值的展示逻辑，确保数据看板正确呈现两种状态。
- **成果**：TikTok 播放量数据质量提升，用户可准确识别数据缺失与真实零播放。

### [#10421](https://github.com/Vispie-AI/VisPie_backend/pull/10421) fix(dashboard): restore Instagram views omitted by account listings
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：账号列表接口遗漏了部分 Instagram 浏览量数据，导致数据看板展示不全。
- **修复**：修复账号列表查询逻辑，确保所有 Instagram 浏览量数据都被正确纳入统计。
- **成果**：Instagram 数据看板数据完整性恢复，业务数据分析准确性提升。

### [#10357](https://github.com/Vispie-AI/VisPie_backend/pull/10357) fix(amy): keep native gh calls on console transport
- **日期**：2026-10-20 | **状态**：✅ 已合并
- **问题**：Amy 原生 CI 审查任务中 `gh` 因缺少 GH_TOKEN 和 CA 证书以退出码 4 失败，GitHub 审查无法提交。
- **修复**：在 `/usr/local/bin/gh` 添加适配器，在 Amy Pod 环境中注入 console 标记和 CA bundle 后再调用原生 `gh`。
- **成果**：只读 PR 读取验证通过，40 项平台测试全部通过，CI 审查路径可正确接入 GitHub。

### [#10354](https://github.com/Vispie-AI/VisPie_backend/pull/10354) fix(amy): satisfy native review preset search schema
- **日期**：2026-10-20 | **状态**：✅ 已合并
- **问题**：DSH 0.2.1-alpha.1 要求预设含 `tool-fs-search.sampleOverCapGlobResults`，首次原生 `session/create` 因缺失而拒绝 `amy-prreview` 预设。
- **修复**：在预设中补充与普通 Amy 相同的 `false` 值，并在发布说明中明确区分预设实例化与 Web 启动阶段。
- **成果**：原生预设创建路径通过验证，40 项平台测试通过，审查监听器待后续启用。

### [#10268](https://github.com/Vispie-AI/VisPie_backend/pull/10268) fix: restore Instagram videos and responsive dashboard sorting
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：Instagram 采集因 `video_duration` 为空而丢弃所有视频，且仪表盘排序不响应分页。
- **修复**：兼容可空时长字段并在无帖子保存时标记失败；前端改为本地重排序并延迟视频加载。
- **成果**：生产验证共恢复 20 条 Instagram 视频，排序约 339ms，原有 19 个 TikTok 视频完整保留。

### [#10266](https://github.com/Vispie-AI/VisPie_backend/pull/10266) fix: show dashboard refresh results automatically
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：刷新后页面持续停留在"Refresh requested"状态，用户无法得知刷新结果。
- **修复**：前端轮询 #10265 新增的持久化状态接口，刷新完成后自动重载指标与视频列表。
- **成果**：实测一次真实刷新约 20 秒完成，页面自动显示 TikTok 和 Instagram 双平台成功结果。

### [#10265](https://github.com/Vispie-AI/VisPie_backend/pull/10265) fix: persist manual dashboard refresh outcomes
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：手动刷新仅返回"已排队"确认，刷新结果不持久化，页面无法显示最终状态。
- **修复**：新增持久化运行 ID 与终态字段，提供带鉴权的 `/refresh-status` 端点追踪运行状态。
- **成果**：63 条测试通过，生产验证刷新结果正确持久化，前端可自动观测完成状态。

### [#10263](https://github.com/Vispie-AI/VisPie_backend/pull/10263) fix: verify submission sync deployment without rebuilding
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：发布验证因比较完整部署响应的服务器时间戳而失败，无法确认镜像是否正确采用。
- **修复**：改为仅比对有效调度设置，新增只读巡检模式支持按摘要验证已部署镜像。
- **成果**：45 条测试通过，调度元数据差异被正确接受，镜像巡检不触发任何写操作。

### [#10262](https://github.com/Vispie-AI/VisPie_backend/pull/10262) fix: preserve existing dashboard video scope during submission sync
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：提交同步首次引入 `posted_content_ids` 时，会将无限制 Creator 仪表盘降级为仅限发布内容。
- **修复**：增量与活动调和同步均跳过无限制仪表盘的全局/创作者白名单写入，仅更新身份信息。
- **成果**：43 条测试通过，包含范围保留与幂等性回归；生产修复已就绪。

### [#10181](https://github.com/Vispie-AI/VisPie_backend/pull/10181) fix(infra-amy): keep control-plane health independent of event replay
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：Amy 磁盘恢复后控制平面健康检查仍返回 502，因每次检查都重放业务事件数据。
- **修复**：健康检查直接返回进程状态，业务请求仍等待刷新完成，互不阻塞。
- **成果**：549 条单测通过，生产版本以 100% 流量上线，连续健康检查均返回 200。

### [#10177](https://github.com/Vispie-AI/VisPie_backend/pull/10177) fix(infra-amy): grow persistent storage to 250Gi after disk exhaustion
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：Amy 持久化磁盘 150Gi 用尽，仅剩 72KB，导致预设安装失败并触发 157 次重启。
- **修复**：将现有 PVC 请求从 150Gi 扩展至 250Gi，保留 PVC UID、磁盘数据和会话文件。
- **成果**：Kubernetes dry-run 验证通过，扩容后 Pod 就绪，Amy 成功恢复正常运行。

### [#10078](https://github.com/Vispie-AI/VisPie_backend/pull/10078) fix(r007): load repaired extraction workflow through the live skill entry
- **日期**：2026-10-17 | **状态**：✅ 已合并
- **问题**：#10076合并后Door验收发现`skill("reverse-app")`返回unknown，原因是技能描述中存在未转义的`:`导致DSH YAML解析器丢弃该技能。
- **修复**：改用YAML折叠标量格式，并在所有Hand构建路径中要求实际DSH技能提供者发现和加载验证。
- **成果**：修复后Fixture通过安装的yaml解析器和FileSystemSkillProvider正常加载，新增含冒号描述的回归测试。

### [#10076](https://github.com/Vispie-AI/VisPie_backend/pull/10076) fix(r007): switch default extraction runtime to verified repaired tools
- **日期**：2026-10-17 | **状态**：✅ 已合并
- **问题**：Episode导出流程仍默认使用修复前的旧工具，运行中的Infra Amy Hand持久化Profile未切换到已修复版本。
- **修复**：在Hand镜像中以窄覆盖层部署源码固定工作流，添加哈希校验收据并拒绝已知五个有损遗留命令名。
- **成果**：52项离线单元测试通过（含4项新运行时用例），Cloud Build验证镜像并运行完整测试套件。

### [#10051](https://github.com/Vispie-AI/VisPie_backend/pull/10051) fix(reverse-app): preserve Episode branches and character state
- **日期**：2026-10-16 | **状态**：✅ 已合并
- **问题**：Episode拆解脚本丢弃条件分支与角色状态，导致后续摘要将错误转储数据视为主线剧情，Markdown发布时原始角色标记丢失。
- **修复**：新增离线无损图导出器及显式角色/标记/积分状态重放，修复来源范围内的研究问题并保守处理分支阻断逻辑。
- **成果**：48项单元测试通过，历史导出器可字节对齐复现两部优先书目的存档首章输出，涵盖10本书/139章/168章完成记录。

### [#9953](https://github.com/Vispie-AI/VisPie_backend/pull/9953) fix(amy): safely reclaim completed PR review clones
- **日期**：2026-10-16 | **状态**：✅ 已合并
- **问题**：PR 审查克隆因 detached commit 缺失导致未能自动回收，长期占用磁盘空间。
- **修复**：新增每小时有界清理任务，验证 PR 已关闭且提交已发布后原子化安全回收克隆。
- **成果**：50 项 Python 测试全部通过，生产镜像 `8000371` 部署成功，自动调度器首次清理运行正常。
### [#9709](https://github.com/Vispie-AI/VisPie_backend/pull/9709) fix(amy-hub): activate video bundle in existing profiles
- **日期**：2026-10-14 | **状态**：✅ 已合并
- **问题**：已共享的网页档案中可能存在媒体依赖项但未选中对应的 bundle，导致 MP4 链接落在不支持预览的页面上。
- **修复**：安装程序现在仅将媒体 bundle 追加到持久化的有序 bundle 列表中，保留其他 manifest 字段、现有层和用户补丁，操作幂等。
- **成果**：34 项平台测试全部通过，原生合成中已正确包含媒体 bundle，修复效果经共享安装配置验证。

### [#9694](https://github.com/Vispie-AI/VisPie_backend/pull/9694) fix(amy-hub): play and download workspace videos in native DSH
- **日期**：2026-10-13 | **状态**：🔀 待合并
- **问题**：Amy生成的MP4链接打开文件面板时显示"不支持预览"且无下载控制。
- **修复**：新增独立DSH文档渲染器，使链接直接打开视频播放器并提供下载链接，利用现有授权工作区字节读取。
- **成果**：渲染器/生命周期测试、平台测试及基准报告测试全部通过，MP4播放与下载功能在实际DSH 0.2.1-alpha.1上验证成功。

### [#9690](https://github.com/Vispie-AI/VisPie_backend/pull/9690) fix(amy): automatically reclaim completed review copies
- **日期**：2026-10-13 | **状态**：✅ 已合并
- **问题**：Amy的共享EC2根磁盘被已完成的评审克隆占满（容器/tmp约38GB，恢复后/workspace/worktrees增至51GB）。
- **修复**：在Amy现有Hub心跳中添加有界收集器，自动清理已完成评审副本，并设置独占锁、五分钟宽限期等安全条件。
- **成果**：工作树占用从51GB降至42GB，根目录释放21GB空间，心跳自动清除了18个已完成副本，生产验证通过。
### [#9517](https://github.com/Vispie-AI/VisPie_backend/pull/9517) fix(infra-amy): trim Meta configuration from performance context
- **日期**：2026-10-12 | **状态**：✅ 已合并
- **问题**：Meta 性能查询将配置清单（63k 字符）全发给模型，上下文冗余严重。
- **修复**：新增 `--compact` 模式，省略广告配置，精简至 2,340 字符。
- **成果**：延迟从 51s 降至 35s，token 减半，部署 Cloud Run 验证通过。

### [#9462](https://github.com/Vispie-AI/VisPie_backend/pull/9462) fix(amy-hub): restore common message, review and workbook workflows
- **日期**：2026-10-11 | **状态**：✅ 已合并
- **问题**：Hub代码审查依赖旧EC2私钥，消息工具缺少线程和附件入口，Excel技能依赖未安装。
- **修复**：改用控制台已有的GitHub代签恢复审查，增加消息线程及受限附件下载，并补充Excel依赖。
- **成果**：8个消息/审查测试、32个控制台测试通过，代码审查同题耗时从93.47s优化至76.22s。

### [#9391](https://github.com/Vispie-AI/VisPie_backend/pull/9391) fix(ci): load the prepared Infra Amy profile once
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：镜像资格认证时重复加载 cordis.patch.yml 导致服务因 loader ID 冲突无法启动。
- **修复**：改为仅启动一次已准备好的 Infra Amy 配置，与本地启动脚本保持一致。
- **成果**：38 项部署合约测试通过，修复了资格认证流程的启动故障。

### [#9390](https://github.com/Vispie-AI/VisPie_backend/pull/9390) fix(posthog): preserve long journeys within the evidence response budget
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：真实验收会话返回 490 行第一方数据，但重复字段名导致 JSON 载荷超出 Door 证据响应限制。
- **修复**：改为返回列头与对应行数组，保留所有字段、会话关联及时间戳，同时维持隐私投影和截断语义不变。
- **成果**：498 项测试通过，实际端点读取返回全部 489 行，序列化 205657 字节，无截断。

### [#9385](https://github.com/Vispie-AI/VisPie_backend/pull/9385) fix(ci): qualify Door with the Infra Amy runtime profile
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：Door 浏览器资格认证流程启动了 George Settings 固件而非 Infra Amy 配置，导致测试误判候选镜像失败。
- **修复**：在资格认证时以运行时用户身份准备新配置文件，并使用 Infra Amy 打包配置启动镜像。
- **成果**：38 项部署合约测试通过，真实浏览器验证流程恢复正常。

### [#9384](https://github.com/Vispie-AI/VisPie_backend/pull/9384) fix(amy): allow Lark business writes with other service writes blocked
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：Amy 共享控制台全局写入门控同时阻止了 Lark 文档和 Base 写入，无法单独开放 Lark 业务写权限。
- **修复**：新增独立的 AMY_LARK_API_WRITE_GATE 环境变量，在不影响 GitHub、数据库等写操作的前提下单独控制 Lark 写入权限。
- **成果**：32 项平台测试通过，GitHub/数据库/GTM 写入保持禁用，Lark 文档和 Base 写入功能正常开放。

### [#9379](https://github.com/Vispie-AI/VisPie_backend/pull/9379) fix(amy): follow native Hub preset selection for memory
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：原生 Hub 会话即使用户切换为 Amy 预设后仍保留 standard 头，导致 memory_search 工具不可用且已完成签名会话无法归档。
- **修复**：内存模块现在监听原生预设切换事件，随预设变更动态安装或卸载工具，并拒绝处理早期或混合预设的会话。
- **成果**：17 项插件测试和 15 项内存服务测试通过，真实签名会话的自动归档和 memory_search 验证成功。
### [#9168](https://github.com/Vispie-AI/VisPie_backend/pull/9168) fix(replay): save package landing recordings before the first tap
- **日期**：2026-10-09 | **状态**：✅ 已合并
- **问题**：包录制立即启动，但被动落地快照可能残留在 SDK 缓冲区中，导致首次点击前的访问数据丢失。
- **修复**：利用 SDK 官方 URL 覆盖机制，在无需用户输入的情况下上传初始包快照，并将 posthog-js 固定至 1.438.3 版本。
- **成果**：21 项录制/路由测试全部通过，TypeScript/Vite 构建及前端预算检查通过，冒烟测试验证无输入时快照正常上传。
### [#9068](https://github.com/Vispie-AI/VisPie_backend/pull/9068) fix(infra-hub): isolate slow requests and recover failed session titles
- **日期**：2026-10-08 | **状态**：🔀 待合并
- **问题**：慢速会话创建或提示占用了共享Hub状态文件锁，阻塞其他员工的页面加载和消息发送。
- **修复**：状态转换缩短持锁时间，DSH调用在锁外执行，相同进行中请求共享结果，失败标题可在重启后修复。
- **成果**：14个Hub测试通过，覆盖并发阻塞、重复请求、失败重命名和中断恢复场景。
### [#8825](https://github.com/Vispie-AI/VisPie_backend/pull/8825) fix(infra-amy): wire deployed App credential into permission reads
- **日期**：2026-10-04 | **状态**：✅ 已合并
- **问题**：多平台 GitHub 连接器仅识别 remediator 覆盖变量，忽略已部署的 App 密钥 `INFRA_AMY_GITHUB_APP_PRIVATE_KEY`，导致权限读取全部失败。
- **修复**：在 Door 代理和只读资格脚本中将部署变量设为回退值，同时保留 remediator 覆盖逻辑，未改动任何凭证传输或权限分配。
- **成果**：集成测试验证运行时 PEM 可正常签发安装 JWT 并完成仓库权限读取，全部 Door 合约测试通过。
### [#8806](https://github.com/Vispie-AI/VisPie_backend/pull/8806) fix(infra-amy): understand model access requests without a fixed phrase
- **日期**：2026-10-02 | **状态**：✅ 已合并
- **问题**：Amy 对模型权限申请要求固定说法，导致英文名字或同义表达被拒绝。
- **修复**：改由 Infra Amy 自然理解各类申请措辞，Door 仍校验固定结构化范围与真实身份。
- **成果**：George 可用中英文自然语言申请模型权限，保留同一预算与撤销机制。

### [#8804](https://github.com/Vispie-AI/VisPie_backend/pull/8804) fix(infra-amy): use the approved one-shot model pilot budget
- **日期**：2026-10-02 | **状态**：✅ 已合并
- **问题**：George 申请模型权限时需再次发送原始 Lark 资金审批消息，流程繁琐。
- **修复**：新增 reviewed_funding 部署配置作为替代资金来源，与原始消息路径互斥。
- **成果**：运营商预批准后 George 无需额外消息即可触发一次性模型权限申请。
### [#8712](https://github.com/Vispie-AI/VisPie_backend/pull/8712) fix(infra-amy): separate live PVC expansion from immutable Sandbox template
- **日期**：2026-10-01 | **状态**：✅ 已合并
- **问题**：Kubernetes Sandbox API 拒绝修改不可变字段 volumeClaimTemplates，导致 150Gi 磁盘扩容无法直接应用于现有 Sandbox。
- **修复**：将扩容后的 data-infra-amy PVC 声明从 Sandbox 模板中独立抽取到 pvc.yaml，保留原 100Gi 引导模板不变。
- **成果**：现有 Sandbox 保持兼容，PVC 可独立管理，两项存储契约测试均通过。

### [#8709](https://github.com/Vispie-AI/VisPie_backend/pull/8709) fix(infra-amy): automatically release completed worktrees and protect active turns
- **日期**：2026-10-01 | **状态**：✅ 已合并
- **问题**：reaper 每 15 分钟运行一次，但 agent 忘记手动执行 complete 命令导致所有 checkout 始终保持活跃，无法自动回收。
- **修复**：实现基于 Session 目标的自动回收逻辑，通过内核租约保护活跃轮次，并将 PVC 持久存储从 100Gi 扩容至 150Gi。
- **成果**：三个已完成 checkout 自动完成状态转换，436 项测试全部通过，磁盘使用率降至 61%。

### [#8704](https://github.com/Vispie-AI/VisPie_backend/pull/8704) fix(infra-amy): restore Grok OAuth requests rejected with 426
- **日期**：2026-10-01 | **状态**：✅ 已合并
- **问题**：OAuth 适配器 0.8.5 上报 grok-shell/0.1.220 版本号，导致 Grok 会话因 HTTP 426 错误而无法建立。
- **修复**：在 Hand 清单和启动默认配置中将 GROK_BUILD_CLIENT_VERSION 固定覆盖为兼容版本 1.0.13。
- **成果**：合成测试返回 HTTP 200 并包含预期标记，七项运行时契约测试全部通过。
### [#8511](https://github.com/Vispie-AI/VisPie_backend/pull/8511) fix(reelcraft): Prod Auth 绑定独立 Supabase 项目
- **日期**：2026-09-28 | **状态**：✅ 已合并
- **问题**：ReelCraft Prod Auth 使用旧共享 cwx Supabase 项目，需迁移至独立项目以隔离生产环境。
- **修复**：将 Prod Auth 固定地址改为独立 qksbnkvuigikjcjjtdnl 项目，同步 reusable workflow 的 Prod allowlist 配置。
- **成果**：395 个测试全部通过，含 52 项新增 contract tests，新 Prod 项目验证通过，旧项目被正确拒绝。
### [#8402](https://github.com/Vispie-AI/VisPie_backend/pull/8402) fix(reelcraft): read the daily report's production half from Cloud SQL
- **日期**：2026-09-24 | **状态**：🔀 待合并
- **问题**：生产数据库迁移至 Cloud SQL 后，每日报告仍从旧 InsForge 数据库读取生产数据，导致静默数据错误。
- **修复**：将生产报告 DSN 切换至 Cloud SQL，修复 Auth 用户联表逻辑，并为所有报告连接启用只读会话。
- **成果**：日报生产段将从迁移后的 Cloud SQL 获取准确数据，避免静默数据崩溃问题。

### [#8344](https://github.com/Vispie-AI/VisPie_backend/pull/8344) fix(reelcraft): restore managed Prod release and maintenance paths
- **日期**：2026-09-24 | **状态**：✅ 已合并
- **问题**：数据库切换完成后，ReelCraft 生产环境的发布和维护流程被暂停，需要恢复。
- **修复**：将生产发布和维护路径绑定到 Cloud SQL m1 数据库及 Secret 第 2 版，并为相关工作流添加防护措施。
- **成果**：恢复生产环境受管发布和维护能力，通过 563 + 790 项测试验证无回归。
### [#8335](https://github.com/Vispie-AI/VisPie_backend/pull/8335) fix(reelcraft): capacity dashboard reads distribution log metrics with ALIGN_DELTA + REDUCE_MEAN
- **日期**：2026-09-23 | **状态**：✅ 已合并
- **问题**：容量仪表板用 ALIGN_MEAN 查询 DELTA DISTRIBUTION 指标，Cloud Monitoring 返回 HTTP 400，10 个面板目标无数据显示。
- **修复**：改用 ALIGN_DELTA + REDUCE_MEAN 组合，并添加测试约束分布式指标必须使用该聚合方式。
- **成果**：Grafana 每个分布式目标均返回正确数据帧，staging 验证 cap 值精确为 8。

### [#8310](https://github.com/Vispie-AI/VisPie_backend/pull/8310) fix: keep selected-shot import within frontend file budget
- **日期**：2026-09-23 | **状态**：✅ 已合并
- **问题**：选中镜头导入修复新增注释导致 NodeTimelineEditor 文件行数超出 885 行上限。
- **修复**：删除新增的解释性注释并保留原有条件格式，使修复代码符合行数限制。
- **成果**：前端预算检查通过，运行时行为不变，导入功能正常工作。

### [#8309](https://github.com/Vispie-AI/VisPie_backend/pull/8309) fix: import local video into the selected storyboard shot
- **日期**：2026-09-23 | **状态**：✅ 已合并
- **问题**：多镜头编辑器导入本地视频时仅以父卡片为目标，预览仍播放旧子镜头内容，阻塞对话验收。
- **修复**：当供给目标未包含选中镜头时，使用已加载的镜头链作为导入目标，空卡片和有效选择保留原有目标。
- **成果**：THE LAST EMBER 对话验收阻塞解除，117 个相关测试全部通过，TypeScript 类型检查通过。
### [#8289](https://github.com/Vispie-AI/VisPie_backend/pull/8289) fix(infra-amy): prevent persistent preset stages from blocking restart
- **日期**：2026-09-22 | **状态**：✅ 已合并
- **问题**：Hand PVC 中断预设准备后，容器复用同一 PID 时磁盘残留的 stage 文件导致反复启动失败。
- **修复**：为每次准备分配唯一独占 staging 目录，并将 EXIT 清理限定在子 shell 内以保留局部变量。
- **成果**：同 PID 碰撞不再阻塞重启，现有会话和凭证完整保留，容器公开就绪检查通过。

### [#8269](https://github.com/Vispie-AI/VisPie_backend/pull/8269) fix(reelcraft): preserve playable retry loops during publishing
- **日期**：2026-09-22 | **状态**：✅ 已合并
- **问题**：发布 Born to Kill 项目时，含决策节点的合法重试循环被误判为阻塞循环而拒绝发布。
- **修复**：在原生和遗留追踪中对齐播放器策略：含决策节点的重复片段为可玩循环，纯片段循环仍阻塞。
- **成果**：决策重试路径正常保留，项目成功通过预发布检查并提交审核，纯片段循环检测不受影响。

### [#8225](https://github.com/Vispie-AI/VisPie_backend/pull/8225) fix(reelcraft): stop joining InsForge Auth against the staging Cloud SQL database
- **日期**：2026-09-22 | **状态**：✅ 已合并
- **问题**：cases_sql 无条件 JOIN auth.users，而 Staging Cloud SQL 中不存在 auth schema，导致整个 Staging 区块读取失败。
- **修复**：移除 Staging 中对 auth.users 的 JOIN，改用查询内已有的 COALESCE 回退链以 owner_uuid 字符串代替。
- **成果**：Staging 数据正常读取，生产环境保持原有邮件解析逻辑不变。

### [#8215](https://github.com/Vispie-AI/VisPie_backend/pull/8215) fix(reelcraft): read the daily report's staging half from Cloud SQL, and say so when it cannot
- **日期**：2026-09-22 | **状态**：✅ 已合并
- **问题**：日报卡片通过同一 DATABASE_URL 读取两套环境，Staging 迁移至 Cloud SQL 后仍从旧库读取冻结数据而无告警。
- **修复**：为每个环境独立配置 DSN 且无回退，Staging 不可读时在卡片中显示明确错误而非静默忽略。
- **成果**：报告卡片准确反映各环境真实数据，Staging 异常时显示橙色提示标头而非误报健康。
### [#8205](https://github.com/Vispie-AI/VisPie_backend/pull/8205) fix(monitoring): make a failed channel lookup fail, instead of resolving to empty
- **日期**：2026-09-21 | **状态**：✅ 已合并
- **问题**：`resolve_channel` 函数因 `rm -f` 导致退出码始终为 0，找不到通知频道时返回空字符串但不报错，使后续 API 调用收到无效频道名。
- **修复**：在清理临时文件前捕获查找状态码并返回，同时在每个调用点增加显式空值检查，防止未来重构再次引入同类问题。
- **成果**：频道解析失败时正确以非零状态退出，告警策略创建流程不再因空频道名被静默接受而产生 API 错误。

### [#8203](https://github.com/Vispie-AI/VisPie_backend/pull/8203) fix(monitoring): resolve alert channels lazily, and route the staging Cloud SQL policies to Lark
- **日期**：2026-09-21 | **状态**：✅ 已合并
- **问题**：`apply.sh` 在循环前提前解析主通知频道，但该频道名在生产项目中已不存在，导致脚本直接退出、无法创建任何告警策略。
- **修复**：将通知频道改为在每次创建策略前按需解析，放宽验证器要求为"至少通知一个频道"，并更新 README 记录实际告警路由现状。
- **成果**：告警策略创建流程恢复正常，Staging Cloud SQL 策略成功路由到 Lark 频道，文档与线上状态保持一致。

### [#8202](https://github.com/Vispie-AI/VisPie_backend/pull/8202) fix(infra-amy): read Staging session evidence from Cloud SQL, and alert on that database
- **日期**：2026-09-21 | **状态**：✅ 已合并
- **问题**：Staging 业务数据库迁移至 Cloud SQL 后，infra-amy 会话证据代理仍读取 InsForge 上的冻结数据，且 ReelCraft 项目从未为 Cloud SQL 配置任何告警策略，数据库饱和时无任何报警。
- **修复**：更新 infra-amy 部署以挂载 Cloud SQL 实例并正确解析关键字值格式 DSN，新增 Staging 数据库连接数（>54）和 CPU（>80%）两项 GCP 告警策略。
- **成果**：会话证据代理恢复从正确数据库读取数据，ReelCraft Staging 数据库获得首个监控告警体系，不健康状态不再静默。

### [#8166](https://github.com/Vispie-AI/VisPie_backend/pull/8166) fix(staging): run readonly database preflight as socket owner
- **日期**：2026-09-21 | **状态**：✅ 已合并
- **问题**：硬化的 Staging 数据库预检容器以默认 UID 运行，无权访问模式为 0700 的私有代理目录，导致 Unix socket 连接时发生权限错误（errno 13）。
- **修复**：将预检容器改为以 runner 的 UID/GID 运行，与私有代理目录所有者身份匹配，保留网络隔离、只读文件系统及权限移除等安全配置。
- **成果**：预检容器通过 schema/ACL/SEO 合约验证，147 个相关测试通过，Staging 迁移任务得以继续执行。

### [#8165](https://github.com/Vispie-AI/VisPie_backend/pull/8165) fix(staging): keep read-only database preflight imports in tmpfs
- **日期**：2026-09-20 | **状态**：✅ 已合并
- **问题**：托管 Staging 数据库预检容器的配置导入会在只读根文件系统中尝试创建 `/app/generated` 等目录，触发 EROFS 错误导致预检失败。
- **修复**：将配置导入产生的临时目录固定到已有的 `/tmp` tmpfs 挂载点，保留只读文件系统、网络隔离及全部 SQL 身份/schema/ACL/SEO 检查。
- **成果**：预检容器恢复正常运行，147 个相关测试通过，Staging 迁移任务 35544600937 得以在安全预部署检查后继续推进。
### [#8024](https://github.com/Vispie-AI/VisPie_backend/pull/8024) [codex] fix Infra Amy image replies across native inputs and tool results
- **日期**：2026-09-17 | **状态**：✅ 已合并
- **问题**：Door 选择器仅识别根级 `read_image` 输出，嵌套原生结果中的图片因 `image_not_in_turn` 错误被拒绝上传至 Lark。
- **修复**：支持根/嵌套 `read_image` 输出关联、允许引用当前请求已接纳的图片，并增加有限次重试及上传成功键保留。
- **成果**：历史失败请求回放验证恢复为 2 张图片正常展示（164/164 测试 + 216/216 Door 测试全部通过）。

### [#7996](https://github.com/Vispie-AI/VisPie_backend/pull/7996) fix(amy): follow the requesting user's language on every turn
- **日期**：2026-09-17 | **状态**：✅ 已合并
- **问题**：遗留英文默认工作区指导使 Amy 在中文请求时返回英文回复。
- **修复**：在每轮 system prompt 末尾追加明确的回复语言策略，跟随请求用户语言并防止外部内容干扰语言选择。
- **成果**：Amy 中文请求均以中文回复，实时容器部署验证通过，五类语言场景测试全部 pass。

### [#7989](https://github.com/Vispie-AI/VisPie_backend/pull/7989) fix(infra-amy): keep Lark image replies compact
- **日期**：2026-09-17 | **状态**：✅ 已合并
- **问题**：`fit_horizontal` 模式使 Infra Amy Lark 卡片中的截图撑满全宽，形成多屏超长图片。
- **修复**：改用 `crop_center` 并限制缩略图为 240×180px，同时设置 `preview: true`，保留原始图片资源。
- **成果**：Lark 卡片图片回复改为紧凑缩略图，原始图片数据与下载链接保持不变（66 个测试全部通过）。

### [#7941](https://github.com/Vispie-AI/VisPie_backend/pull/7941) fix(reelcraft): let the daily preflight wait out a Preview cold start
- **日期**：2026-09-16 | **状态**：✅ 已合并
- **问题**：每日计划评估因 Preview 服务冷启动耗时约 25-30 秒，预检 HTTP 探针超时仅 20 秒无重试，导致评估在执行 54 秒后以 harness_error 失败。
- **修复**：实现 `_await_serving` 包装服务探针，在 150 秒内以 3 秒步长重试传输错误和特定 5xx 状态码，确定性错误（401/403/404）仍立即失败。
- **成果**：预检现可等待 Preview 冷启动完成，避免因零实例扩缩容导致的评估失败，相关测试全部通过。

### [#7916](https://github.com/Vispie-AI/VisPie_backend/pull/7916) [codex] Fix large Amy reminder cards and scheduled-only restart
- **日期**：2026-09-15 | **状态**：✅ 已合并
- **问题**：Amy每日需求提醒卡片包含243个标签对象，超过Lark 200元素限制（错误300305），导致全员发送失败。
- **修复**：统计所有标签数量，仅对超限的个人需求列表进行压缩，发送前对每张卡片和账号预校验，并识别已离职账号单独跳过。
- **成果**：50个确定性测试通过，14张重建卡片全部通过CardKit验证，08:40定时提醒恢复正常。

### [#7902](https://github.com/Vispie-AI/VisPie_backend/pull/7902) fix(reelcraft): resolve the evaluator PR from the commit, not its subject
- **日期**：2026-09-15 | **状态**：✅ 已合并
- **问题**：评估器通过解析合并提交的Subject后缀`(#NNNN)`获取PR号，自定义Subject的合并不含此后缀，导致PR号记录为null，追踪信息不完整。
- **修复**：改为调用GitHub API从提交直接查询所属PR号，无效或意外响应记录为空值而非猜测，两个入口均增加pull-requests读权限。
- **成果**：356个测试通过，评估器PR追踪记录完整，不再出现SHA-only的追踪缺口。

### [#7901](https://github.com/Vispie-AI/VisPie_backend/pull/7901) [codex] Fix Amy reminder partial delivery and receipt-bound recovery
- **日期**：2026-09-15 | **状态**：✅ 已合并
- **问题**：2026-09-15 08:40运行在发送6条提醒后中断，第7位收件人为已离职账号（Lark 230029），后续7位收件人完全未尝试发送。
- **修复**：仅保留已验证的数字CLI错误码，明确识别230029离职拒绝后继续批量，添加绑定已部署源码的同日云端恢复模式，不确定回执保持fail-closed。
- **成果**：44个单元测试通过，原有6条消息ID独立回读确认，历史不确定回执保持不变。

### [#7900](https://github.com/Vispie-AI/VisPie_backend/pull/7900) fix(reelcraft): wait out a live still wave that outlived the walk deadline
- **日期**：2026-09-15 | **状态**：✅ 已合并
- **问题**：Walker截止时间到期时两个脚本的图片仍在成功生成（#08月复仇：21:01到期，21:18完成；#09：23:00到期，23:03完成），完成的脚本被错误标红。
- **修复**：截止到期时检查session自有图片任务状态，若有剩余预算则等待图片波次完成后再判定，无活跃任务或无剩余预算时维持原有截止时间判定。
- **成果**：670个测试通过，两个脚本由错误红色正确变绿，批次运行不会因此超出时间窗口。

### [#7897](https://github.com/Vispie-AI/VisPie_backend/pull/7897) fix(infra-amy): give the drain steps more time than they are allowed to spend
- **日期**：2026-09-15 | **状态**：✅ 已合并
- **问题**：部署步骤超时（35分钟）与排空脚本预算（2100秒≈35分钟）完全相等，runner在脚本完成前终止retire步骤，致监听器未激活，生产环境Lark静默2小时32分。
- **修复**：两个retire步骤超时从35分钟提升至45分钟，为排空预算提供10分钟余量；脚本仍保留自有截止时间，修复不改变activate的singleton保证。
- **成果**：165个测试通过，新增回归测试确保每个drain步骤超时严格大于其排空预算。

### [#7896](https://github.com/Vispie-AI/VisPie_backend/pull/7896) fix(reelcraft): a harness deadline is that script's red, not the end of the night
- **日期**：2026-09-15 | **状态**：✅ 已合并
- **问题**：Walker的每轮截止时间（2700秒）到期后错误终止整晚运行，18个fixture仅完成2个，而产品实际已成功生成全部资产（26/26和20/20张图）。
- **修复**：区分harness截止时间模板，到期后通过数据库快照验证所有任务已结束则标记为该脚本红色并继续轮转，仍有活跃任务则保持检查点。
- **成果**：662个测试通过，协调接受已归档截止时间停止，延续运行不再被历史截止行阻断。
### [#7829](https://github.com/Vispie-AI/VisPie_backend/pull/7829) fix(reelcraft): a cut turn's done may be followed by transcript persistence
- **日期**：2026-09-13 | **状态**：✅ 已合并
- **问题**：预算被拒绝时，turn的done事件之后可能仍有transcript持久化事件（如artifact_created），导致协调验证判定"done未为最后事件"而失败。
- **修复**：修改verify_budget_reconciliation_settled，允许done后跟随非执行类持久化事件，但拒绝任何tool_start、额外done等执行事件。
- **成果**：session #9308e5d5协调验证通过，487个测试全部通过。

### [#7828](https://github.com/Vispie-AI/VisPie_backend/pull/7828) fix(reelcraft): settle a gateway budget refusal that cut the turn before any generation
- **日期**：2026-09-13 | **状态**：✅ 已合并
- **问题**：网关返回402预算耗尽错误在任何生成前截断turn，运行循环和协调验证均无法正确处理此类停止，导致检查点卡死。
- **修复**：新增verify_budget_refusal_settled通过快照结算chat步骤的budget_exhausted失败，并扩展协调验证以处理以tool_result信封结尾的截断turn。
- **成果**：预算耗尽场景可被正确识别和协调，486个测试全部通过。

### [#7827](https://github.com/Vispie-AI/VisPie_backend/pull/7827) fix(studio): let the first chained start-frame alias land on a planned slot
- **日期**：2026-09-13 | **状态**：✅ 已合并
- **问题**：#7777引入的逻辑导致首个链式起始帧别名无法落到尚无图像的已规划槽位，多镜次Beat的分镜板对UI和评估来说始终不完整。
- **修复**：修改_build_storyboard_candidate，允许链式结束帧结果初始化无图像且无显式aliased_from键的槽位，创作者固定操作权限不变。
- **成果**：脚本#06中6个帧槽位图像缺失问题修复，426个测试通过，1个跳过。

### [#7826](https://github.com/Vispie-AI/VisPie_backend/pull/7826) fix(reelcraft): re-prove recorded transport rows with the snapshot predicate
- **日期**：2026-09-13 | **状态**：✅ 已合并
- **问题**：#7820已协调的chat/poll行在后续延续运行中被verify_session_settled严格断言拒绝，导致无法继续执行后续脚本评估。
- **修复**：新增verify_prior_row_settled，对已记录的chat/poll行使用snapshot断言重新验证，其余行保留严格断言。
- **成果**：延续运行可正确跳过已协调的transport行并继续执行，483个测试通过。

### [#7820](https://github.com/Vispie-AI/VisPie_backend/pull/7820) fix(reelcraft): wait for the V3 completion card and reconcile transport stops
- **日期**：2026-09-13 | **状态**：✅ 已合并
- **问题**：评估器在资产波结束与storyboard审批卡出现之间的约300ms窗口期发送了通用推进指令，触发Codex agent超时致使检查点永久卡死。
- **修复**：在e2e_minimal_loop中增加await_v3_gate_card最长30秒轮询，并在daily_script_image_eval中新增精确hash协调以接受快照证明的transport停止。
- **成果**：storyboard规划步骤可通过精确点击路径触发，642个测试通过，1个跳过。

### [#7817](https://github.com/Vispie-AI/VisPie_backend/pull/7817) fix(studio): give every workspace cache writer a private .tmp sibling
- **日期**：2026-09-13 | **状态**：✅ 已合并
- **问题**：多个并发workspace写入者共用同一.tmp临时文件名，os.replace竞争条件引发ENOENT错误，导致并行资产任务失败。
- **修复**：为每个写入者生成含PID、线程ID和随机数的唯一私有.tmp文件名，replace失败后自动清理该私有临时文件。
- **成果**：消除workspace缓存写入竞争条件，255个测试全部通过。

### [#7814](https://github.com/Vispie-AI/VisPie_backend/pull/7814) fix(reelcraft): give the daily Preview its V3 canonical asset root
- **日期**：2026-09-13 | **状态**：✅ 已合并
- **问题**：daily Preview部署脚本缺少VTG_CANONICAL_ASSET_GCS_ROOT变量，导致自2026-09-12起每个V3会话在script_analysis阶段均报canonical_store_unsupported错误。
- **修复**：在deploy_daily_preview_app.sh中添加VTG_CANONICAL_ASSET_GCS_ROOT环境变量，并在daily_eval_preview_contract.py中增加预飞检查，拒绝缺失或错误的根路径。
- **成果**：V3解析功能恢复，582个测试通过，daily Preview重部署后评估批次可正常继续。

### [#7808](https://github.com/Vispie-AI/VisPie_backend/pull/7808) fix(reelcraft): make the daily V3 image evaluation report the real product state
- **日期**：2026-09-12 | **状态**：🔀 待合并
- **问题**：`image_only_safety` 硬停阻断多脚本轮转，后续评测持续被阻塞。
- **修复**：降为单脚本红行，修正帧别名逻辑，细化视频 payload 检测。
- **成果**：636 测试通过，评测轮转恢复，历史卡点可 reconcile 关闭。
### [#7793](https://github.com/Vispie-AI/VisPie_backend/pull/7793) fix(infra-amy): acknowledge automatic Bug reports with a terminal reaction
- **日期**：2026-09-11 | **状态**：🔀 待合并
- **问题**：2026-09-10 版本后，Infra Amy 自动处理 Bug 上报后不再添加任何表情回应，导致 Bug 群组无法判断报告是否已被处理。
- **修复**：新增 `_INVESTIGATED_EMOJI = "Get"` 作为自动 Bug 分析完成的终态表情，替换原来设置为 `None` 的逻辑。
- **成果**：自动 Bug 上报流程现在会在处理完成后添加"收到"表情，通知状态可见性恢复正常。

### [#7792](https://github.com/Vispie-AI/VisPie_backend/pull/7792) fix(amy-nanobot): raise per-turn time budget 25min → 55min
- **日期**：2026-09-11 | **状态**：🔀 待合并
- **问题**：Amy nanobot 每轮任务超时限制为 25 分钟，导致耗时较长的邮箱扫描任务在执行过程中被强制中断。
- **修复**：将三个关联超时配置统一调整：内部 `wait_for` 从 1500s 升至 3300s，Hatchet 任务 `execution_timeout` 从 30m 升至 60m。
- **成果**：所有 nanobot 镜像（Amy、Eva、11 个皮肤机器人）均获得 55 分钟执行预算，长任务不再被提前中断。

### [#7791](https://github.com/Vispie-AI/VisPie_backend/pull/7791) fix(reelcraft): expose shot identity keys in admin job input allowlist
- **日期**：2026-09-11 | **状态**：✅ 已合并
- **问题**：#7790 部署后，管理员 API 隐私字段白名单未包含镜头身份键，导致 DSH 证据工具仍将不同镜头的成功误判为失败镜头已恢复。
- **修复**：将 `target`、`node_id`、`clip_id`、`asset_id` 四个结构性 ID 字段添加至 `_JOB_INPUT_FIELDS` 白名单。
- **成果**：DSH 证据工具现可正确识别镜头级别的失败与恢复，shot-level 故障追踪功能完整生效。

### [#7790](https://github.com/Vispie-AI/VisPie_backend/pull/7790) fix(reelcraft): make failure recovery shot-level in daily report and DSH evidence
- **日期**：2026-09-11 | **状态**：✅ 已合并
- **问题**：每日报告和 DSH 证据工具以 `(session, step)` 为粒度追踪故障恢复，导致同场景中不同镜头的成功被误判为失败镜头的恢复。
- **修复**：将恢复键改为 `(session_id, step, shot_target, shot_id)` 严格匹配，SQL 通过正则提取镜头字段，DSH 工具新增 `same_step_other_shot_successes` 字段。
- **成果**：staging 场景 `be593c91` 复现验证通过，被误吞的失败事件现可正确上报，226 个测试全部通过。

### [#7768](https://github.com/Vispie-AI/VisPie_backend/pull/7768) fix(reelcraft): correct V3 E2E parse validation and failure reporting
- **日期**：2026-09-11 | **状态**：✅ 已合并
- **问题**：ReelCraft V3 E2E 在两个项目素材卡片数量刷新后（7→8 及 12→15），parse 验证失败，导致日报误报产品故障。
- **修复**：将专用 pin schema 与历史 parse-tool 计数分开验证，区分接收验证失败与产品失败，并限定诊断范围。
- **成果**：776 个专项测试通过，受影响项目现可正常推进至"生成资源"阶段，历史档案 5 个案例回放结果正确。

### [#7765](https://github.com/Vispie-AI/VisPie_backend/pull/7765) fix(infra-amy): investigate staging daily report failures
- **日期**：2026-09-11 | **状态**：✅ 已合并
- **问题**：ReelCraft 每日报告中显示的 staging 环境失败未被接入 Infra Amy 现有的自动 Incident/DSH 调查路径。
- **修复**：分别生成生产和 staging 环境故障信号，通过共享认证桥接同时发送，staging 调查链接和结论单独展示在 staging 卡片区域。
- **成果**：187 个 report-core 测试通过，staging 失败现可自动触发 Infra Amy 调查流程，与生产环境调查相互独立。
### [#7746](https://github.com/Vispie-AI/VisPie_backend/pull/7746) fix(e2e): close budget-interrupted results without new spend
- **日期**：2026-09-10 | **状态**：✅ 已合并
- **问题**：E2E 流程在 LLM 费用轻微超限（10.17 vs 10 USD）时拒绝关闭已完成的预算中断批次。
- **修复**：新增默认关闭的仅核销参数，通过原有守护后读取实际配额并跳过所有付费生成入口点。
- **成果**：预算中断批次可无新支出完成关闭，555 项测试通过，实际只读探针验证通过。

### [#7742](https://github.com/Vispie-AI/VisPie_backend/pull/7742) fix(reelcraft): close settled daily budget interruptions without generation
- **日期**：2026-09-10 | **状态**：✅ 已合并
- **问题**：ReelCraft 日评估无法关闭已结算的预算中断会话，导致正式日报无法如实展示五次真实尝试。
- **修复**：在现有精确哈希核销逻辑中新增严格纯预算证明路径，在付费循环前返回且不可继续执行。
- **成果**：512 项测试通过，读只 PostgreSQL 回放验证 0 个 job、3 个已结算轮次，日报可诚实展示状态。

### [#7737](https://github.com/Vispie-AI/VisPie_backend/pull/7737) fix(daily-eval): match real Preview database read contracts
- **日期**：2026-09-10 | **状态**：✅ 已合并
- **问题**：Preview V3 日评估预检发现两处数据库适配器不匹配：渲染请求字段错误且 jobs.input 未解码为严格对象。
- **修复**：将存在性查询改为 `SELECT 1 AS present` 并使用正确字段名，在核销辅助函数内解码 TEXT 类型的 jobs.input JSON。
- **成果**：377 项测试通过，针对实际只读 PostgreSQL 会话的完整核销身份验证通过，源内容与构建哈希全部匹配。

### [#7736](https://github.com/Vispie-AI/VisPie_backend/pull/7736) fix(amy): keep deploy workflow expressions under GitHub limit
- **日期**：2026-09-10 | **状态**：✅ 已合并
- **问题**：Amy 部署工作流插值后的 run: 块增至 22,809 字符，超过 GitHub 21,000 字符限制导致作业创建失败。
- **修复**：将超大部署脚本渲染拆分为两个串行 runner 步骤，拼接后的远程脚本字节完全一致。
- **成果**：29 项测试通过，三段插值块均在限制内，重建后脚本 SHA256 完全一致，独立审查批准上线。

### [#7735](https://github.com/Vispie-AI/VisPie_backend/pull/7735) fix(amy): deploy workspace prompts from workflow SHA
- **日期**：2026-09-10 | **状态**：✅ 已合并
- **问题**：PR #7732 合并后部署流程实为假成功：主机 git 刷新失败导致工作流复制了旧版 AGENTS 文件，新容器以过期提示词启动。
- **修复**：改为从部署作业自身的精确检出发布 Amy 引导提示词，并在容器重启前验证 S3 包和 AGENTS 哈希。
- **成果**：65 项测试通过，YAML 解析、bash -n 语法检查和 ContextBuilder 提示词探针均通过，安全审查批准上线。

### [#7734](https://github.com/Vispie-AI/VisPie_backend/pull/7734) fix(daily-eval): safely resume settled Preview V3 failures
- **日期**：2026-09-10 | **状态**：✅ 已合并
- **问题**：Preview V3 日评估中某个失败夹具在同一 UTC 日内独立结算后，无法在不重复付费的情况下安全恢复其他脚本执行。
- **修复**：新增无生成恢复步骤，绑定精确 SHA-256 和幂等已消费来源回执，恢复调用不可进入生成循环。
- **成果**：384 项扩展回归测试通过，恢复路径仅前进一次游标且不修改原始失败计数，独立审查批准上线。

### [#7732](https://github.com/Vispie-AI/VisPie_backend/pull/7732) fix(amy): preserve sourced public profile emails
- **日期**：2026-09-10 | **状态**：✅ 已合并
- **问题**：Amy 纳米机器人通用隐私守护过度应用，在创作者联系人列表场景中将抓取器已保留的公开邮件地址也一并脱敏。
- **修复**：在每次会话加载的系统指令中明确区分公开采购邮件与私密/推断/凭证类数据，并增加回归合约覆盖部署传播。
- **成果**：63 项测试通过，实时 ContextBuilder 公开邮件优先级探针和所有负边界检查均通过，独立审查批准上线。


### [#7704](https://github.com/Vispie-AI/VisPie_backend/pull/7704) fix(reelcraft): continue five independent Preview V3 script attempts
- **日期**：2026-09-09 | **状态**：✅ 已合并
- **问题**：评估批次中某个脚本失败后整个流水线停止，无法继续执行其余独立的Preview V3脚本尝试。
- **修复**：已结算失败样本不再阻断独立夹具轮换，`max_cases`改为计数真实产品案例尝试（默认5次），并新增精确续跑锁。
- **成果**：409个相关测试通过，正式部署（app/host/Prefect三端）验证完成，每日评估可在单次失败后继续执行最多5个独立脚本。

### [#7612](https://github.com/Vispie-AI/VisPie_backend/pull/7612) fix(reelcraft-player): count DOM progress events as download liveness
- **日期**：2026-09-07 | **状态**：✅ 已合并
- **问题**：#7588 上线后发现，冷启动时 moov 头尚未到达导致缓冲区无可解析范围，下载活跃度检测仍将正在接收字节的请求误判为"死链"并触发重载。
- **修复**：在 `DownloadLiveness.note()` 中将 DOM `progress` 事件纳入活跃度判断，并在 `useStallRecovery` 中绑定监听器，确保有字节到达时即视为存活。
- **成果**：与 #7588 协同修复慢速网络下冷启动触发多余缓存刷新的问题，卡顿监控链在首帧加载全程保持正确的活跃判断。

### [#7588](https://github.com/Vispie-AI/VisPie_backend/pull/7588) fix(reelcraft-player): never abort a live download in the stall watchdog
- **日期**：2026-09-07 | **状态**：✅ 已合并
- **问题**：ReelCraft 播放器卡顿监控在慢速网络下将"正在接收字节"的开片素材误判为卡死，连续触发 reseek/hard_reload 重置缓冲区，导致慢链路用户始终无法进入故事。
- **修复**：新增 `bufferedRanges.ts`、`downloadLiveness.ts` 等模块检测字节是否仍在到达；字节流入期间持 `buffering` 状态并展示加载动画，20 秒无进展后才显示手动操作提示。
- **成果**：消除慢链路用户遭遇"Playback got stuck"循环的主要路径，正在下载的素材不再被错误中断，`stall_unrecovered` 指标预期下降。
### [#7586](https://github.com/Vispie-AI/VisPie_backend/pull/7586) fix(infra-amy): rotate incident Sessions pinned to an unmountable preset
- **日期**：2026-09-06 | **状态**：✅ 已合并
- **问题**：DSH Session 绑定了 hand 不再挂载的预设时，日报信号直接返回 triage-failed，无法启动真实调查。
- **修复**：dispatchTriage 读取 Session 快照，预设不符时自动在当前预设下开启轮换 Session，写入幂等 session-rotated 台账事件。
- **成果**：绑定废弃预设的告警 Session 可被自动轮换，测试从 270 条增至 274 条全部通过。

### [#7582](https://github.com/Vispie-AI/VisPie_backend/pull/7582) fix(infra-amy): preserve retry feedback in bounded trace previews
- **日期**：2026-09-06 | **状态**：✅ 已合并
- **问题**：Langfuse trace 预览中，过长系统提示占满 2000 字符预算，导致真实重试反馈信息不可见。
- **修复**：将 2000 字符预览按最新四条消息均分，按 UTF-8 字节裁剪以保证中文摘要在 64 KiB 信封限制内。
- **成果**：重试反馈内容在 trace 预览中得以保留，135 项 Python 和 270 项 DSH 测试全部通过。
### [#7541](https://github.com/Vispie-AI/VisPie_backend/pull/7541) fix(infra-amy): scope historical Engine revision read access
- **日期**：2026-09-05 | **状态**：✅ 已合并
- **问题**：Infra Amy 的 Door 身份访问 ReelCraft Engine 历史 Revision 时返回 access_denied，调试链路中断。
- **修复**：为 Door 服务账号在生产与 Staging Engine 上精准授予 run.revisions.get 权限，并添加漂移检测脚本。
- **成果**：270 项测试全部通过，历史 Engine Revision 成功读取，Root Cause 调查链路完全打通。

### [#7534](https://github.com/Vispie-AI/VisPie_backend/pull/7534) fix(infra-amy): preserve historical engine and late trace evidence
- **日期**：2026-09-05 | **状态**：✅ 已合并
- **问题**：DSH 将 Studio 写入者 SHA 误标为 Engine 来源，且长 Trace 末尾关键输出被截断，导致调试证据不完整。
- **修复**：精准投影历史 Engine Revision，区分 Studio 来源，并优先保留长 Trace 末尾模型输出片段。
- **成果**：268 项 DSH 测试通过，真实 109 条观测 Trace 正确保留末尾输出，证据链完整。

### [#7502](https://github.com/Vispie-AI/VisPie_backend/pull/7502) fix(infra-amy): bind evidence to the native Agent id
- **日期**：2026-09-05 | **状态**：✅ 已合并
- **问题**：bridge 使用了工厂请求字段 sessionId 而非 Agent 实例的只读 id 属性，致使 Door 持续返回 HTTP 400。
- **修复**：将 receipt 中 session_id 绑定到 exec.agent.id，并修正回归 fixture 为真实原生 Agent 类型形状。
- **成果**：258 项 DSH 测试全部通过，原生调查首次完整收到 Door 证据响应。

### [#7500](https://github.com/Vispie-AI/VisPie_backend/pull/7500) fix(infra-amy): accept native composite evidence call IDs
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：原生 DSH/Grok 的 call_id 含管道符分隔的 provider 后缀，Door 校验逻辑误判无效并返回 HTTP 400。
- **修复**：在 receipt 元数据中允许管道符分隔的 call_id 格式，会话 ID、工具白名单及认证边界保持不变。
- **成果**：258 项测试通过，复合 call_id 的完整 bridge 往返及边界校验均验证成功。

### [#7497](https://github.com/Vispie-AI/VisPie_backend/pull/7497) fix(infra-amy): install evidence modules in materialized DSH profile
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：Full preset 引用了 remote-evidence-tools.mjs，但 prepare-profile 未将其复制到物化目录，导致候选 Hand 回滚。
- **修复**：将 bridge 及两个依赖模块安装到物化目录，扩展测试覆盖双 preset 本地导入遍历及镜像启动门控。
- **成果**：19 个部署契约测试全部通过，镜像启动门控可捕获未挂载 agent 问题。

### [#7496](https://github.com/Vispie-AI/VisPie_backend/pull/7496) fix(infra-amy): fail safely when staging traces are unconfigured
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：staging Langfuse Secret 资源无版本，部署时挂载空 :latest 引用会导致 staging 启动失败。
- **修复**：将 staging trace 挂载改为显式成对仓库变量选项，拒绝不完整配对，并保留 credential_unavailable 标记。
- **成果**：18 个部署契约测试通过，staging 服务可在无 trace 配置时安全运行。

### [#7495](https://github.com/Vispie-AI/VisPie_backend/pull/7495) fix(infra-amy): keep evidence IAM bootstrap outside release
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：#7494 在常规发布流程中加入了授予 Secret IAM 的步骤，但 deployer 自定义角色不应拥有该权限。
- **修复**：从发布流程中移除 IAM 授权步骤，仅保留一次性 bootstrap 脚本并添加中英文文档说明。
- **成果**：工作流权限范围收窄，Cloud Run 启动时仍验证运行时 secret 访问，无产品行为变化。

### [#7494](https://github.com/Vispie-AI/VisPie_backend/pull/7494) fix(infra-amy): reconnect evidence and verify investigation receipts
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：五个只读 evidence 工具与 Full DSH 断开连接，DSH 0.1.2 历史契约使用空 throughSeq=-1 截断，prompt ID 与 turn 起点关联错误。
- **修复**：通过认证 Door 恢复五个只读 evidence 工具，修正历史快照跟随逻辑，并为 staging Langfuse 接入 secret-scoped Door 访问。
- **成果**：DSH 255、harness 75、Python service 119 测试全部通过，生产与 staging 只读探测验证正常。

### [#7489](https://github.com/Vispie-AI/VisPie_backend/pull/7489) fix(report): show ReelCraft E2E project links
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：Bug-group 报告将原始 daily-eval JSON 条目展示给用户，可读性差且无法直接跳转项目页面。
- **修复**：将原始 JSON 替换为每个 ReelCraft E2E 项目的直接链接（指向资产视图），仅从合法 8 位十六进制 session ID 派生链接。
- **成果**：54 个测试通过，实时渲染显示 10 个项目链接，示例项目页面返回 HTTP 200。

### [#7472](https://github.com/Vispie-AI/VisPie_backend/pull/7472) fix(reelcraft): accept non-contiguous daily eval IDs
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：报告消费者将固定数据集数量（18）误用为 fixture ID 上限，导致包含 ID 19、20、21 的每日评估被拒绝。
- **修复**：改为用固定外部标签集验证 ID，而非以数据集基数作为最大 ID 判断依据。
- **成果**：53 个相关测试通过，schema-v4 latest.json 归一化正常并保留全部 18 个 ID。

### [#7464](https://github.com/Vispie-AI/VisPie_backend/pull/7464) fix(infra-amy): replace canary pinned peers
- **日期**：2026-09-04 | **状态**：✅ 已合并
- **问题**：npm ci 后 DSH peers 残留为真实目录，canary 镜像从 /app 而非 /opt/dsh 解析 cordis，导致 Cloud Build 在 Cloud Run 变更前即失败。
- **修复**：在创建 pinned link 前移除五个被替换的包，并要求清理步骤在部署契约测试中先于 pinned link 执行。
- **成果**：Infra Amy DSH 231 测试、CLI bridge 97 测试全部通过，专项回归测试修复前失败修复后通过。
### [#7452](https://github.com/Vispie-AI/VisPie_backend/pull/7452) fix(infra-amy): explain exhausted model budget
- **日期**：2026-09-03 | **状态**：✅ 已合并
- **问题**：额度耗尽时 Lark 卡片仅显示通用错误，无恢复引导。
- **修复**：检测 HTTP 402 映射为 budget_exhausted，Lark 展示"额度已用完"及恢复说明。
- **成果**：516 个测试通过，凭据不出 Lark，已合并。

### [#7402](https://github.com/Vispie-AI/VisPie_backend/pull/7402) fix(reelcraft): scope render spend to request job
- **日期**：2026-09-02 | **状态**：✅ 已合并
- **问题**：渲染授权检查将同一会话所有请求的消耗汇总，导致同级请求已用额度被错误计入当前请求而遭拒。
- **修复**：将视频/图片消耗读取范围缩小到当前调度任务及其子扣费记录，无请求场景保留会话级语义。
- **成果**：372 项测试通过，请求级消耗授权正确，生产会话的错误拒绝问题得到修复。

### [#7397](https://github.com/Vispie-AI/VisPie_backend/pull/7397) fix(reelcraft): honor direct video reference choice
- **日期**：2026-09-02 | **状态**：✅ 已合并
- **问题**：用户选择"不用作参考"时，分镜合成帧仍被送入视频生成请求，导致提供商以内容策略拒绝请求。
- **修复**：在故事板流水线中排除直接视频模式下的现有合成帧，保留角色/场景参考和显式帧行为。
- **成果**：86 项回归测试全部通过，BytePlus 敏感内容检测错误不再出现。

### [#7396](https://github.com/Vispie-AI/VisPie_backend/pull/7396) fix(reelcraft): restore reconnected story routes
- **日期**：2026-09-02 | **状态**：✅ 已合并
- **问题**：Story Tree 中手动连接分支后续保存时，过期的终端元数据未被清除，导致路由编译错误。
- **修复**：在原子编译前同时修复持久化 Canvas 数据和旧版手动树的终端字段，保留真实零出口和命名结局。
- **成果**：235 项后端测试通过，故事路由编译正确，零出口分支和命名结局保留正常。
### [#7370](https://github.com/Vispie-AI/VisPie_backend/pull/7370) fix(reelcraft): make daily canary interactive
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：每日金丝雀脚本缺乏真实互动选择，导致线性无选择逻辑矛盾无法有效验证。
- **修复**：将线性金丝雀替换为含明确作者选择和两个短结局目标的交互式版本，场景限定为一角色、一房间、一道具。
- **成果**：112个测试通过，金丝雀形状已通过回归测试固定，18个轮换用户场景不受影响。

### [#7369](https://github.com/Vispie-AI/VisPie_backend/pull/7369) fix(reelcraft): accept persisted storyboard completion
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：最终故事板卡片缺失时，即使持久化片段和帧任务证明所有图像成功，系统仍将其标记为失败。
- **修复**：当故事板卡片缺失但持久化片段及已完成帧任务证明全部图像请求成功时，接受完成状态。
- **成果**：111个测试通过，部分或失败帧批次仍正确标红，覆盖了验收边界的专项回归测试。

### [#7368](https://github.com/Vispie-AI/VisPie_backend/pull/7368) fix(reelcraft): split daily report by environment
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：每日报告将生产和预发布环境数据混合，无法区分各环境的健康状态和故障案例。
- **修复**：分别查询生产和预发布数据库，独立渲染各自的摘要、表格、分析和失败案例，生产事件创建仅限生产环境。
- **成果**：31个测试通过，双环境报告卡片渲染28个元素，预发布链接指向staging.reelcraft.art。

### [#7366](https://github.com/Vispie-AI/VisPie_backend/pull/7366) fix(infra-amy): isolate ReelCraft evidence by environment
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：Infra Amy处理ReelCraft证据时未区分预发布和生产环境，导致跨环境证据混用。
- **修复**：将每个面向模型的环境规范化为staging或production，并在所有证据层拒绝环境不匹配的数据。
- **成果**：147+61+4项测试通过，证据隔离为只读行为，未引入任何数据写入或付费媒体操作。

### [#7345](https://github.com/Vispie-AI/VisPie_backend/pull/7345) fix(infra-amy): prove ReelCraft metering root causes
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：Infra Amy无法完整追溯ReelCraft计量问题的根本原因，证据链存在断点。
- **修复**：扩展DSH能力，将日报计量别名映射至精确引擎常量，并限制仅在完整证据链确认后才输出根因结论。
- **成果**：143+38项测试通过，所有原始日志、成本、提示等敏感数据均不进入DSH，安全边界明确。

### [#7343](https://github.com/Vispie-AI/VisPie_backend/pull/7343) fix(reelcraft): repair one missing character reference
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：每日评估会话持久化7/8个视觉参考后停止，因图像网关未返回结果导致单个角色缺少图片。
- **修复**：新增仅生成单个缺失角色参考的智能体工具，复用共享视觉参考计费、版本和幂等性逻辑。
- **成果**：238个测试通过（含2个跳过），角色设计师和编排器可精确修复缺失角色而不重建已批准参考。

### [#7340](https://github.com/Vispie-AI/VisPie_backend/pull/7340) fix(reelcraft): append missing storyboard scene refs
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：故事板引入了story_analysis.settings中不存在的新场景，导致视觉参考锁定重试三次仍无法添加缺失场景。
- **修复**：新增generate_scene_reference工具，允许资产阶段在故事板报告缺失场景ID后动态生成并追加该场景设置。
- **成果**：174个测试通过（含2个跳过），支持幂等重放和所有权验证，上传自有视频模式下禁用该工具。

### [#7336](https://github.com/Vispie-AI/VisPie_backend/pull/7336) fix(infra-amy): drain known-disabled revisions
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：Lark监听器被明确禁用且实例指标序列缺失的短暂过期修订版本阻塞了单服务退役流程。
- **修复**：对已知禁用修订版本仅需两次连续删除后缺失序列读取即可解除阻塞，其他监听器状态仍要求明确零值数据点。
- **成果**：107+139+47+63项测试通过，回归验证确认未知监听器的缺失采样不被误判为零值。

### [#7333](https://github.com/Vispie-AI/VisPie_backend/pull/7333) fix(infra-amy): retire proven pre-listener revisions
- **日期**：2026-08-31 | **状态**：🚫 已关闭
- **问题**：历史修订版本因缺少明确监听器标志而阻止了部署运行，旧版本退役逻辑无法识别早于监听器引入的修订。
- **修复**：仅当Git证明源代码明确早于DSH Lark监听器引入提交时才退役该修订，缺失或未知等状态均保持失败关闭。
- **成果**：107+139+63项测试通过，覆盖缺失、未知、旁支、边界和后边界源状态的完整回归测试。
### [#7328](https://github.com/Vispie-AI/VisPie_backend/pull/7328) fix(reelcraft): pin eval image after manual staging
- **日期**：2026-08-31 | **状态**：🚫 已关闭
- **问题**：手动 staging 成功后，Prefect 任务仍使用旧版评估镜像，未同步到最新修复版本。
- **修复**：在手动精确 SHA staging 成功后补充执行镜像 pin 与回读流程，并将请求的 ref 解析为不可变的 master 祖先 SHA。
- **成果**：Prefect 评估任务与最新手动验证镜像保持同步，避免旧镜像持续占用评估槽位。

### [#7326](https://github.com/Vispie-AI/VisPie_backend/pull/7326) fix(reelcraft): resume repaired daily eval once
- **日期**：2026-08-31 | **状态**：✅ 已合并
- **问题**：生产环境 schema-2 结果已终态，导致修复后的资产审核和分镜帧逻辑无法通过 Prefect 再次执行。
- **修复**：将每日评估结果 schema 升至 3，清除旧三次失败熔断，保留原有花费与轮换游标。
- **成果**：修复后的评估逻辑可在当日通过 Prefect 再次触发，同日终态后不再重复执行。

### [#7324](https://github.com/Vispie-AI/VisPie_backend/pull/7324) fix(reelcraft): pass assets review in daily eval
- **日期**：2026-08-31 | **状态**：✅ 已合并
- **问题**：日常评估中脚本和资产均完整的会话，资产审核始终停留在草稿状态，无法推进流程终态。
- **修复**：补充从画布投影派生资产卡片逻辑，调用 `/design/assets/review` 正式确认接口后发送 UI 协议文本。
- **成果**：91 个端到端测试通过，资产审核可自动确认，每日评估流程得以正常推进。

### [#7321](https://github.com/Vispie-AI/VisPie_backend/pull/7321) fix(infra-amy): wire staging evidence sources
- **日期**：2026-08-31 | **状态**：✅ 已合并
- **问题**：Infra Amy 证据读取未区分环境，staging 事件错误地查询了生产 ReelCraft 数据。
- **修复**：为 ReelCraft 工具增加必填 `environment` 参数，分别配置生产和 staging 的 API 目标及 Langfuse 凭证引用。
- **成果**：134 个测试通过，staging 证据来源与生产完全隔离，Langfuse 未配置时返回明确提示。

### [#7295](https://github.com/Vispie-AI/VisPie_backend/pull/7295) fix(reelcraft): preserve live Grafana panels
- **日期**：2026-08-30 | **状态**：✅ 已合并
- **问题**：首次导入的仪表板 JSON 替换了已有面板并删除了生产 Grafana 中的 p99 查询，需修复对齐。
- **修复**：将仓库仪表板 JSON 与纯增量 v2 版本对齐，保留所有原有面板及查询，仅添加 Projects & attachments 行。
- **成果**：5 个仪表板测试通过，44 个面板 ID 完整保留，防止后续代码化应用引入历史破坏性变更。

### [#7294](https://github.com/Vispie-AI/VisPie_backend/pull/7294) fix(reelcraft): restore Projects and attachment metrics
- **日期**：2026-08-30 | **状态**：✅ 已合并
- **问题**：生产环境 7 天内 Projects/附件指标为零，根因是 Cloud Run 缺少 region 变量导致 Cloud Monitoring 写入返回 400。
- **修复**：将真实 Cloud Run region 传入运行时指标，将无效 fallback 替换为 API 合法值 `global`，写入失败从 debug 提升为 warn。
- **成果**：118 个指标及相关测试通过，生产 Projects/附件指标恢复正常上报。

### [#7293](https://github.com/Vispie-AI/VisPie_backend/pull/7293) fix(infra-amy): separate browser and bot Lark credentials
- **日期**：2026-08-30 | **状态**：🚫 已关闭
- **问题**：DSH canary 激活期间浏览器 OAuth 复用了 bot 凭证，导致监听器自动回滚，部署运行无法就绪。
- **修复**：恢复 bot 应用与公司 OAuth 应用的凭证隔离决策，在运行时和部署合约测试中强制校验边界（被同期 PR #7292 替代合并）。
- **成果**：DSH 套件 109 个、Infra Amy 套件 432 个测试全部通过，凭证隔离在代码层面得到保障。

### [#7292](https://github.com/Vispie-AI/VisPie_backend/pull/7292) fix(infra-amy): separate browser and bot Lark credentials
- **日期**：2026-08-30 | **状态**：✅ 已合并
- **问题**：统一登录上线后浏览器 OAuth 与 Infra Amy bot 凭证混用，新版本持续 `lark_listener_unavailable` 无法就绪。
- **修复**：保留 bot 应用凭证用于长连接监听，独立挂载 AI Asset Studio 凭证仅用于浏览器 OAuth，并补充边界测试。
- **成果**：109 个测试通过，bot 监听与浏览器 OAuth 凭证完全隔离，服务恢复正常就绪状态。
### [#7290](https://github.com/Vispie-AI/VisPie_backend/pull/7290) fix(infra-amy): keep automatic Bug screenshots off DSH harness
- **日期**：2026-08-30 | **状态**：🔀 待合并
- **问题**：生产环境启用 DSH harness 后，自动 Bug 话题的截图消息被路由到 DSH 会话而非视觉诊断路径，导致根因总结响应失效。
- **修复**：在所有 DSH 路由逻辑前排除自动 Bug 白名单话题，并在回归测试中覆盖生产级 DSH harness 配置。
- **成果**：修复后 6 个 DSH/Bug 专项测试及完整 432 个 Infra Amy 测试全部通过，截图诊断路径恢复正常。
### [#7268](https://github.com/Vispie-AI/VisPie_backend/pull/7268) fix(infra-amy): run auto bug analysis past DSH doorbell
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：生产环境 DSH 门铃始终启用，导致新 Bug 话题触发调查链接而非截图读取和根因分析。
- **修复**：为自动 Bug 话题根节点添加 DSH 门铃白名单绕过，普通调查流程保持不变。
- **成果**：407 个测试通过，自动分析可正常绕过 DSH 门铃并在话题内生成根因总结。

### [#7265](https://github.com/Vispie-AI/VisPie_backend/pull/7265) fix(reelcraft): move pipeline report to Infra Amy group
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：ReelCraft 流水线健康报告由普通 Amy 发送，目标群组和发送 App 均不正确。
- **修复**：将报告迁移至 Infra Amy 专属群组，并通过 Secret Manager 注入 Infra Amy 应用凭证。
- **成果**：22 个部署配置测试通过，报告正确发送至指定基础设施群组。

### [#7264](https://github.com/Vispie-AI/VisPie_backend/pull/7264) fix(reelcraft): unblock daily script image evaluation
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：首次执行评估仅完成 0/3 项，脚本审查端点未被正确调用，悬挂分支的脚本被误计为失败。
- **修复**：对齐真实 v1 浏览器脚本审查流程，增加无效夹具预检和 schema v2 分类计数。
- **成果**：126 个测试通过，无效输入零花费隔离，正式脚本审查流程打通。

### [#7263](https://github.com/Vispie-AI/VisPie_backend/pull/7263) fix(reelcraft): share Prefect report deployment
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：Prefect Cloud 工作区已达 100 个 Deployment 上限，新建单独 Deployment 注册失败。
- **修复**：复用现有 ReelCraft 报告 Deployment，以参数化方式添加每日脚本评估调度。
- **成果**：76 个测试通过，Deployment 注册通过 Prefect API 回读验证，双时间表正常运行。

### [#7256](https://github.com/Vispie-AI/VisPie_backend/pull/7256) fix(reelcraft): recognize gateway-only agent auth
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：每日评估专用网关虚拟密钥已挂载，但 agent 初始化仅识别直接 Anthropic 密钥，导致所有 case 在启动阶段失败。
- **修复**：扩展 agent 传输配置检测逻辑，使网关虚拟密钥可直接被识别并用于初始化。
- **成果**：65 个测试通过，付费调用正常通过专用网关虚拟密钥路由，无直接 provider 密钥暴露。

### [#7255](https://github.com/Vispie-AI/VisPie_backend/pull/7255) fix(reelcraft): decode supplied script fixture zip names
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：提供的压缩包缺少 ZIP UTF-8 标志位，Python 以 CP437 解码文件名导致乱码，首次 Cloud Run 执行找不到任何夹具而提前退出。
- **修复**：当文件名字节为合法 UTF-8 时无损还原 CP437 解码结果，并进行 NFC 规范化。
- **成果**：51 个测试通过，18 个夹具全部正确加载，IDs 1-21（含间隔）均可识别。
### [#7233](https://github.com/Vispie-AI/VisPie_backend/pull/7233) fix(reelcraft): keep idempotent Story Tree tidy saved
- **日期**：2026-08-28 | **状态**：✅ 已合并
- **问题**：自动布局整理在坐标未变化时仍将保存状态置为"未保存"。
- **修复**：在 setNodes 和 markDirty 前比较布局输出与已持久化节点坐标，坐标相同则跳过。
- **成果**：Story Tree 保存状态不再因无效整理触发重置，减少不必要的保存请求。

### [#7232](https://github.com/Vispie-AI/VisPie_backend/pull/7232) fix(reelcraft): converge Story Tree revision after reload
- **日期**：2026-08-28 | **状态**：✅ 已合并
- **问题**：GET /node-canvas 和 bootstrap 未返回 CAS 版本号，导致重载后客户端持续使用过期令牌重试保存。
- **修复**：在 bootstrap 和重载响应中附带原始存储的 Canvas 版本号，客户端成功重载后采用新的图与版本对。
- **成果**：Story Tree 重载后版本冲突状态清除，并发保存回归测试 130 项全通过。
### [#7192](https://github.com/Vispie-AI/VisPie_backend/pull/7192) fix(reelcraft): accept authored clip nodes for uploads
- **日期**：2026-08-27 | **状态**：✅ 已合并
- **问题**：上传校验器仅允许 opening/option/win/fail 节点类型，导致项目中合法的 Canvas `clip` 类型节点被拒绝，视频上传失败。
- **修复**：在上传目标校验逻辑中新增对 Canvas `clip` 类型节点的支持，未知节点和无关类型仍保持拒绝。
- **成果**：用户可正常上传视频至 clip 节点，7 个上传测试及 72 个路由测试全部通过。

### [#7171](https://github.com/Vispie-AI/VisPie_backend/pull/7171) fix(e2e): wait through active render polling
- **日期**：2026-08-27 | **状态**：✅ 已合并
- **问题**：E2E 最小循环 walker 将视频渲染轮询消耗在 18 次 creator 动作配额中，导致渲染成功后仍误报超时。
- **修复**：将主动渲染轮询排除在 creator 动作上限之外，并在超时时报告实际耗时及终止原因。
- **成果**：E2E 线束正确处理渲染等待，新增回归测试通过，41 个相关测试全部通过。
### [#7162](https://github.com/Vispie-AI/VisPie_backend/pull/7162) fix(infra-amy): bound GitHub deployment comparison
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：部署对比范围未限制，产生误报数据。
- **修复**：限定 GitHub 部署记录对比范围，防止越界查询。
- **成果**：对比结果准确，报告不再受无效数据干扰。

### [#7149](https://github.com/Vispie-AI/VisPie_backend/pull/7149) fix(infra-amy): read typed error producers
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：错误生产者类型未正确识别，日志解析失败。
- **修复**：支持读取带类型注解的错误生产者，修正解析逻辑。
- **成果**：错误信息提取完整，根因分析准确性提升。

### [#7148](https://github.com/Vispie-AI/VisPie_backend/pull/7148) fix(infra-amy): tolerate historical source moves
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：历史数据源路径变更后工具崩溃无法运行。
- **修复**：增加对历史路径迁移的兼容处理，跳过缺失来源。
- **成果**：数据源路径变迁后系统依然稳定运行。

### [#7146](https://github.com/Vispie-AI/VisPie_backend/pull/7146) fix(infra-amy): preserve failed job evidence
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：失败作业现场证据在分析流程中被意外清除。
- **修复**：修正证据保存逻辑，确保失败作业数据完整留存。
- **成果**：根因分析可访问完整失败现场，溯源提升。

### [#7144](https://github.com/Vispie-AI/VisPie_backend/pull/7144) fix(infra-amy): emit lossless job evidence
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：作业证据输出不完整，关键字段存在信息丢失。
- **修复**：改为无损方式输出作业证据，保留所有关键字段。
- **成果**：完整日志存档，根因分析不再缺漏信息。

### [#7143](https://github.com/Vispie-AI/VisPie_backend/pull/7143) fix(infra-amy): install root-cause evidence tools
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：根因分析工具未正确安装到容器运行环境。
- **修复**：补充根因证据收集工具的安装与依赖配置。
- **成果**：自动根因流程可正常调用所有必要工具。

### [#7140](https://github.com/Vispie-AI/VisPie_backend/pull/7140) fix(infra-amy): keep deployer out of IAM
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：部署角色被错误赋予 IAM 写权限，存在安全风险。
- **修复**：限制部署者权限至必要操作，移除 IAM 写权限。
- **成果**：权限最小化落实，安全漏洞和误操作风险降低。

### [#7138](https://github.com/Vispie-AI/VisPie_backend/pull/7138) fix(infra-amy): grant scoped ops secret access
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：运营密钥访问权限设置不当，导致服务调用失败。
- **修复**：赋予服务精确范围内的密钥访问权限配置。
- **成果**：服务正确获取所需密钥，避免过度授权风险。

### [#7127](https://github.com/Vispie-AI/VisPie_backend/pull/7127) fix(infra-amy): show latest incident conclusion first
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：事故结论列表排序旧，最新结论被埋在末尾。
- **修复**：调整查询排序，最新事故结论置于列表首位。
- **成果**：运维人员可第一时间看到最新事故结论。

### [#7126](https://github.com/Vispie-AI/VisPie_backend/pull/7126) fix(infra-amy): hide internal drafts from incident view
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：内部草稿被误显示在事故视图，干扰信息展示。
- **修复**：在事故视图查询中过滤草稿，仅展示已发布内容。
- **成果**：视图清晰，无效草稿干扰消除。
### [#7123](https://github.com/Vispie-AI/VisPie_backend/pull/7123) fix(infra-amy): explain incidents in plain Chinese
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：Infra Amy 事故解答使用技术英文，非技术阅读者难以理解。
- **修复**：将事故回答语言默认切换为简体中文，并本地化工作台界面及错误提示。
- **成果**：66/66 测试通过，中间推理不再显示，最终回答清晰可读。

### [#7119](https://github.com/Vispie-AI/VisPie_backend/pull/7119) fix(reelcraft): keep valid script imports from failing on display titles
- **日期**：2026-08-25 | **状态**：🔀 待合并
- **问题**：已通过解析和路由审计的脚本因展示标题生成触碰 prompt 上限而整体失败。
- **修复**：当标题丰富超出限制时降级为确定性本地映射，不再中断故事树保存。
- **成果**：154 项测试通过，有效脚本导入不再因辅助标题步骤失败而丢失。

### [#7111](https://github.com/Vispie-AI/VisPie_backend/pull/7111) fix(infra-amy): preserve persisted DSH model compatibility
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：切换到 Kimi K3 默认模型后，已持久化的 DSH 会话因找不到旧模型而报错。
- **修复**：在 DSH Provider 目录中同时注册 Kimi K3 与旧版 DeepSeek-V4-Pro，保留向后兼容。
- **成果**：64/64 测试通过，旧会话可继续使用，新会话默认使用 Kimi K3。

### [#7079](https://github.com/Vispie-AI/VisPie_backend/pull/7079) fix(infra-amy): prevent DSH WebSocket loading starvation
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：Cloud Run 实例并发为 1，官方 UI WebSocket 占用唯一槽位导致其他请求返回 429。
- **修复**：将单实例并发数从 1 提升至 80，消除 WebSocket 长连接对并发槽的独占。
- **成果**：63/63 测试通过，生产环境 429 错误不再出现。

### [#7067](https://github.com/Vispie-AI/VisPie_backend/pull/7067) fix(infra-amy): expose approved repair retry contract
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：DSH 修复 manifest 未暴露已审批的 plan 边界，模型修正 patch 后无法触发新修复尝试。
- **修复**：在 manifest 中明确暴露 approved plan 边界，同补丁保持幂等，不同补丁触发重试。
- **成果**：57/57 测试通过，修复重试合同行为已有回归断言覆盖。

### [#7066](https://github.com/Vispie-AI/VisPie_backend/pull/7066) fix(infra-amy): normalize bounded model diffs
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：多文件分隔符、空白上下文标记、hunk 计数及末尾换行符丢失，导致 patch 应用失败。
- **修复**：在保留原始 patch 字节和哈希的前提下，补全缺失的 Git 统一差异格式元素。
- **成果**：事故补丁 60/60 通过，ReelCraft 网关测试 60/60 通过。
### [#7062](https://github.com/Vispie-AI/VisPie_backend/pull/7062) fix(infra-amy): enforce complete repair patches
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：模型生成的统一差异 hunk 计数不准确，且修复计划未强制要求所有关键路径一并提交。
- **修复**：通过 git apply --recount 接受不准确 hunk 计数，并允许修复计划声明必须包含的路径集合。
- **成果**：56/56 测试通过，修复计划哈希、安全检查和禁止操作均保持原有约束。

### [#7057](https://github.com/Vispie-AI/VisPie_backend/pull/7057) fix(infra-amy): accept patch without final newline
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：模型生成的统一差异文件缺少末尾换行符，导致可信修复验证器解析失败。
- **修复**：验证器写入临时 patch 文件时补充解析器所需记录分隔符，审批载荷字节和 SHA-256 不变。
- **成果**：53/53 测试通过，真实事故 patch 重放成功，不影响 IAM、部署或数据。

### [#7054](https://github.com/Vispie-AI/VisPie_backend/pull/7054) fix(infra-amy): provision approved repair checks
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：生产验证运行在应用已审批修复包后因未预置 Python 环境而失败，修复被安全拦截。
- **修复**：在可信 Infra Amy 修复验证器中预置 Python 3.12 并从可信主分支安装 ReelCraft 依赖。
- **成果**：验证器环境完整，修复权限和允许操作范围未变，52/52 测试通过。

### [#7053](https://github.com/Vispie-AI/VisPie_backend/pull/7053) fix(infra-amy): page approved repair context
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：已审批修复轮次因 Harness 截断 160 KiB 工具结果而陷入循环，无法正常执行。
- **修复**：修复工具改为先返回有界不可变清单，再按需提供精确源文件页面，每页上限 240 行/24 KiB。
- **成果**：修复轮次不再因结果截断而循环，审批、租约纪元和沙箱等安全机制保持不变。

### [#7050](https://github.com/Vispie-AI/VisPie_backend/pull/7050) fix(alerts): exclude preview and staging Secret noise
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：预览和 staging 环境 Secret 访问日志持续触发生产告警，24 小时内 73/100 次均为非生产噪声。
- **修复**：在日志指标过滤器中排除含 preview 或 staging 标记的 Secret ID，保留所有生产覆盖。
- **成果**：告警洪泛停止，27 次生产访问信号完整保留，0 次预览/staging 访问泄漏。

### [#7047](https://github.com/Vispie-AI/VisPie_backend/pull/7047) fix(infra-amy): pass Cloud SQL config to canary deploy
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：CI 部署步骤未将 TASK-015 新增的四个 Cloud SQL 配置传入 canary 部署脚本，导致部署失败。
- **修复**：在工作流 env 中添加四个 Cloud SQL 资源引用并映射到私有 canary 部署步骤。
- **成果**：TASK-015 主部署恢复正常，无凭证、无 IAM 变更或数据库改动。

### [#7045](https://github.com/Vispie-AI/VisPie_backend/pull/7045) fix(reelcraft): keep production alarms actionable
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：staging 和 PR 服务的监控日志触发了生产告警组，导致大量误报噪声。
- **修复**：将调和看门狗告警范围限定为生产环境 viral-to-game 服务，排除非生产资源。
- **成果**：生产告警恢复可操作性，所有真实生产异常信号完整保留。
### [#7012](https://github.com/Vispie-AI/VisPie_backend/pull/7012) fix(infra-amy): preserve preprovisioned canary IAM
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：DSH Canary 部署时预置的 IAM 角色被覆盖，导致权限丢失。
- **修复**：保留预置的 Canary IAM 配置，避免部署流程重置现有权限。
- **成果**：Canary 部署后 IAM 权限正确保留，部署流程更加稳定。

### [#7011](https://github.com/Vispie-AI/VisPie_backend/pull/7011) fix(infra-amy): install pnpm in DSH canary
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：DSH Canary 环境缺少 pnpm 包管理器，导致依赖安装失败。
- **修复**：在 Canary 构建流程中添加 pnpm 安装步骤。
- **成果**：Canary 环境依赖安装恢复正常，构建流程顺利完成。

### [#7010](https://github.com/Vispie-AI/VisPie_backend/pull/7010) fix(infra-amy): deploy DSH canary from trusted workflow
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：DSH Canary 部署未通过受信任工作流执行，存在安全隐患。
- **修复**：将 Canary 部署改为从受信任的 GitHub Actions 工作流触发。
- **成果**：DSH Canary 部署流程安全合规，权限管控更加规范。

### [#6995](https://github.com/Vispie-AI/VisPie_backend/pull/6995) fix(infra-amy): preserve complete card evidence
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：Amy 处理 Lark 话题卡片时丢失了完整的证据信息。
- **修复**：修复卡片处理逻辑，确保完整保留卡片证据内容。
- **成果**：Amy 可正确保存并展示完整的话题卡片证据数据。

### [#6993](https://github.com/Vispie-AI/VisPie_backend/pull/6993) fix(infra-amy): read legacy topic root cards
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：旧版话题根卡片格式无法被 infra-amy 正确读取。
- **修复**：添加对旧版话题根卡片格式的兼容读取逻辑。
- **成果**：infra-amy 可正确处理历史话题根卡片数据，兼容性提升。

### [#6992](https://github.com/Vispie-AI/VisPie_backend/pull/6992) fix(amy): read Lark topic root cards
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：Amy 无法正确读取 Lark 话题的根卡片内容。
- **修复**：修复 Amy 读取 Lark 话题根卡片的解析逻辑。
- **成果**：Amy 可正常获取并处理 Lark 话题根卡片信息。

### [#6985](https://github.com/Vispie-AI/VisPie_backend/pull/6985) fix(reelcraft): keep preview default within deploy contract
- **日期**：2026-08-21 | **状态**：✅ 已合并
- **问题**：PR #6984 新增的可复用工作流输入导致 GitHub 在创建任务前即拒绝工作流。
- **修复**：移除新增输入项，改从现有 `environment` 输入派生 Preview 廉价默认值。
- **成果**：Preview 使用 `seedance-2.0-mini`，其余环境保持 `seedance-2.0`，52 个合约测试通过。

### [#6984](https://github.com/Vispie-AI/VisPie_backend/pull/6984) fix(reelcraft): default previews to cheap video tier
- **日期**：2026-08-21 | **状态**：✅ 已合并
- **问题**：PR 预览环境默认使用与生产相同的高价视频模型，造成不必要成本浪费。
- **修复**：将 PR 预览默认模型改为 `seedance-2.0-mini`，暂存及生产保持 `seedance-2.0`。
- **成果**：52 个预览/部署合约测试通过，网关、前端及生产行为均不受影响。

### [#6982](https://github.com/Vispie-AI/VisPie_backend/pull/6982) fix(reelcraft): explain report failures causally
- **日期**：2026-08-21 | **状态**：✅ 已合并
- **问题**：报告中的通用引擎分析失败示例无法区分模型调用成功与本地节点摘要合约拒绝的情形。
- **修复**：将通用示例替换为七部分因果分析，展示受影响节点、会话、恢复证据及后续操作。
- **成果**：11 个测试全部通过，外部代码审查结论为可发布（SHIP）。

### [#6970](https://github.com/Vispie-AI/VisPie_backend/pull/6970) fix(reelcraft): detail daily report outcomes
- **日期**：2026-08-20 | **状态**：✅ 已合并
- **问题**：报告将四类任务混合统计，分类不清晰。
- **修复**：分离成功/失败/门控/进行中，展开失败原因并修正历史统计。
- **成果**：8个测试通过，Lark卡片正常生成。
### [#6912](https://github.com/Vispie-AI/VisPie_backend/pull/6912) fix(gateway): expose safe Lark delivery errors
- **日期**：2026-08-19 | **状态**：✅ 已合并
- **问题**：Lark 消息投递失败时返回空 500，调用方无法得知具体阶段和错误码。
- **修复**：改为返回结构化的 stage/code/message，过滤控制字符并限制消息长度，日志只记录阶段和错误码。
- **成果**：投递错误信息透明可查，186 个测试全部通过，TypeScript 和生产构建均无报错。

### [#6910](https://github.com/Vispie-AI/VisPie_backend/pull/6910) fix(gateway): keep ID-less failures honest
- **日期**：2026-08-19 | **状态**：✅ 已合并
- **问题**：线上数据中存在无请求 ID 的 Media 失败记录，日报生成了无效的 /trace/*/null 链接。
- **修复**：对无 ID 的失败记录单独标注为不可溯源，日报和面板不再生成虚假追踪链接。
- **成果**：日报数据诚实度提升，185 个测试全部通过，TypeScript 和构建均正常。

### [#6761](https://github.com/Vispie-AI/VisPie_backend/pull/6761) fix(reelcraft): show completed retry as success
- **日期**：2026-08-11 | **状态**：🔀 待合并
- **问题**：已完成的重试任务被错误渲染为红色失败状态，误导用户重复操作。
- **修复**：将 `retry_generation`、`engine_refused`、HTTP 409 及 `EXECUTION_SUCCEEDED` 统一识别为已完成收据，不改变引擎重试保护逻辑。
- **成果**：历史重试卡片正确展示成功状态，41 项专项测试及全套 Vitest 测试均通过。

### [#6754](https://github.com/Vispie-AI/VisPie_backend/pull/6754) fix(studio): make thumbnail cache publication atomic
- **日期**：2026-08-11 | **状态**：🔀 待合并
- **问题**：并发请求在 Pillow 写入缩略图期间读取到截断文件，不可变缓存将损坏内容固化导致持续显示破损图片。
- **修复**：引入同键串行锁，渲染至临时路径验证后再用 `os.replace` 原子发布，并追加缓存版本号 `v=2` 绕过旧损坏缓存。
- **成果**：缩略图写入并发安全，历史损坏缓存自动重建，174 项端点测试及 53 项前端测试全部通过。

### [#6735](https://github.com/Vispie-AI/VisPie_backend/pull/6735) fix(ai-assets): switch locale immediately
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：AI 资产工作台切换中英文后页面文案未即时刷新，需手动刷页才能生效。
- **修复**：为语言切换添加响应式失效逻辑，确保消息、模型文案和错误提示立即重新渲染。
- **成果**：语言切换即时生效，用户 Lark 会话中的语言偏好持久保存，22 个测试全部通过。

### [#6733](https://github.com/Vispie-AI/VisPie_backend/pull/6733) fix(reelcraft): defer draft findings to graph gate
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：候选阶段的外观质量检测结果直接触发 G1 终止，导致合法剧本被错误拒绝。
- **修复**：将候选阶段发现降级为排名依据，由物化图及其有界修复承担最终质量决策。
- **成果**：减少了外观误判，保留对假分支、结构错误和 LAW14 的硬性拦截，1736 个测试通过。

### [#6730](https://github.com/Vispie-AI/VisPie_backend/pull/6730) fix(reelcraft): admit residual cosmetic warnings
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：有界重写和修复后残余的相似性警告仍触发 G1 硬性失败，阻断正常生成流程。
- **修复**：将残余相似性问题降级为软性警告放行，仅保留伪分支、结构校验和 LAW14 的硬失败。
- **成果**：完成修复后的剧本得以通过质量门控继续生成，1739 个测试通过。

### [#6725](https://github.com/Vispie-AI/VisPie_backend/pull/6725) fix(reelcraft): tokenize CJK branch text
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：中文分支文本在外观质量门控中被折叠为空字符串，导致正常内容被误判为重复。
- **修复**：对 CJK 文本进行字符级分词后再做相似度检测，ASCII 评分逻辑不受影响。
- **成果**：中文项目不再因字符折叠触发 COSMETIC_BRANCH 失败，1724 个测试通过。

### [#6721](https://github.com/Vispie-AI/VisPie_backend/pull/6721) fix(reelcraft): recover cosmetic branch failures
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：G1 阶段因外观分支问题持续失败，缺乏有效的有界重试和图修复机制。
- **修复**：引入最多一次有界重写和一次 savepoint 级图修复，对终止性根节点进行幂等重试。
- **成果**：G1 外观分支失败后支持有界修复，持久性失败可通过新 Engine 运行重试，1706 个测试通过。

### [#6720](https://github.com/Vispie-AI/VisPie_backend/pull/6720) fix(ci): protect AI asset tenant key
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：AI 资产 Lark 租户密钥存储于可读仓库变量中，存在密钥泄露安全风险。
- **修复**：将密钥迁移至受保护的 `ai-asset-workbench` 环境 Secret，更新工作流读取方式。
- **成果**：敏感密钥受环境隔离保护，敏感变量检查脚本通过，主分支安全守卫解除阻断。

### [#6719](https://github.com/Vispie-AI/VisPie_backend/pull/6719) fix(internal): expose safe Lark auth stage errors
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：Lark OAuth 各阶段错误信息不区分，难以判断是 token 交换还是用户信息获取失败。
- **修复**：区分 token 交换与用户信息查询失败，提供中英双语消息，不暴露 OAuth 密钥或上游数据。
- **成果**：认证错误定位更精准，租户和 open_id 校验保持失败封闭，22 个测试通过。

### [#6718](https://github.com/Vispie-AI/VisPie_backend/pull/6718) fix(internal): accept standard Lark OAuth token response
- **日期**：2026-08-10 | **状态**：✅ 已合并
- **问题**：Lark OAuth v2 返回标准 OAuth 格式（顶层 access_token），代码错误要求 `code: 0` 导致生产认证失败。
- **修复**：调整 token 解析逻辑以接受标准 Lark OAuth v2 响应格式，保留对显式错误和异常响应的失败封闭。
- **成果**：生产 Lark OAuth 认证流程恢复正常，20 个测试全部通过。
### [#6636](https://github.com/Vispie-AI/VisPie_backend/pull/6636) fix(reelcraft): preserve staging provider pin
- **日期**：2026-08-06 | **状态**：✅ 已合并
- **问题**：PR #6634 合并后部署快照丢失 byteplus 固定值。
- **修复**：在可复用部署快照中透传 ref2video 提供商固定参数。
- **成果**：17 项回归测试通过，staging 配置保留正常。
### [#6583](https://github.com/Vispie-AI/VisPie_backend/pull/6583) fix(reelcraft): stabilize post-merge asset concurrency checks
- **日期**：2026-08-03 | **状态**：✅ 已合并
- **问题**：#6577 合并后，SQLite 并发测试因顺序依赖导致两处幂等锁冲突失败。
- **修复**：SQLite 测试在幂等查询前加写锁以匹配 PostgreSQL 事务锁边界，并行材料测试改用 brief 而非调用顺序选取素材。
- **成果**：聚焦失败用例重复执行 5 次均通过，完整端点与材料套件 194 个用例全绿。

### [#6577](https://github.com/Vispie-AI/VisPie_backend/pull/6577) fix(reelcraft): make asset generation commits atomic
- **日期**：2026-08-03 | **状态**：✅ 已合并
- **问题**：并发生成请求读取旧的全量 JSON 再写回，导致不同请求结果互相覆盖，数据丢失。
- **修复**：用 PostgreSQL 序列化的逐引用意图/版本行替换整体资产写入，同一引用执行最新意图优先策略并精确去重并发请求。
- **成果**：真实 PostgreSQL 并发场景及各端点测试均通过，前端 2095 个测试全绿，监控告警定义验证通过。

### [#6569](https://github.com/Vispie-AI/VisPie_backend/pull/6569) fix(amy-lark): normalize card @mention syntax + text fallback on card rejection
- **日期**：2026-08-03 | **状态**：✅ 已合并
- **问题**：Amy 回复使用了文本消息 @提及语法，Lark 卡片（code=230099）拒绝渲染，用户等待 10 分钟仍看到进度卡片卡住。
- **修复**：在统一 sanitize 路径中将文本 @语法转换为卡片 Markdown 格式，卡片被拒绝时回退为纯文本消息发送以确保答案送达。
- **成果**：28 个相关测试全部通过，端到端回放验证卡片语法转换正确，用户无论卡片是否被接受均可收到最终答案。
### [#6563](https://github.com/Vispie-AI/VisPie_backend/pull/6563) fix(reelcraft): send production release cards directly
- **日期**：2026-08-01 | **状态**：✅ 已合并
- **问题**：正式发布后通知卡片通过旧 Cloud Run/HMAC 桥接路径发送，导致发布公告无法到达团队。
- **修复**：移除旧桥接路径，改用 Production GitHub Environment 凭证直接通过 George Lark 应用发卡。
- **成果**：正式发布后自动推送含版本号、SHA 及最多五条亮点的绿色 Lark 卡片，通知失败不影响发布。

### [#6559](https://github.com/Vispie-AI/VisPie_backend/pull/6559) fix(reelcraft): expose release-card capability
- **日期**：2026-08-01 | **状态**：✅ 已合并
- **问题**：端点手动校验请求体导致 FastAPI 未在 OpenAPI 中暴露新字段，兼容性检测始终判定后端为旧版。
- **修复**：在响应模型中新增 environment 字段作为能力信号，并将 OpenAPI 获取超时调高至 30 秒。
- **成果**：后端升级后兼容性探测可正确识别新能力，生产通知自动启用。

### [#6558](https://github.com/Vispie-AI/VisPie_backend/pull/6558) fix(reelcraft): guard production card rollout skew
- **日期**：2026-08-01 | **状态**：✅ 已合并
- **问题**：后端与 ReelCraft 独立发布，旧版后端不识别新 payload 字段，会将生产通知误渲染为 staging 卡片。
- **修复**：发送前先探测后端 OpenAPI schema，确认 environment 字段存在后再发送，否则跳过并记录警告。
- **成果**：灰度期间生产通知不因版本不匹配误发 staging 卡片，且完全不阻塞生产发布流程。
### [#6530](https://github.com/Vispie-AI/VisPie_backend/pull/6530) fix(studio): make uploaded assets editable
- **日期**：2026-07-30 | **状态**：✅ 已合并
- **问题**：用户上传的图片在加载后无法编辑，提示词修改无法持久化，删除会波及引用的媒体字节。
- **修复**：修正上传图片加载逻辑，增加提示词持久化及可逆的重新生成/还原历史，独立实现资源删除。
- **成果**：后端 139 个测试及前端 1984 个测试全部通过，上传资源现支持完整的编辑与管理操作。

### [#6517](https://github.com/Vispie-AI/VisPie_backend/pull/6517) fix(studio): revise stale prerun for script imports
- **日期**：2026-07-30 | **状态**：✅ 已合并
- **问题**：上传 TXT/DOCX 脚本并选择"使用原始内容"后，预运行仍基于旧暂存内容而非完整源文件分析。
- **修复**：将已接受的 Phase-0 提交绕过旧预运行路径，并将活跃引擎预运行修订为基于完整脚本的版本。
- **成果**：195 个测试全部通过，修复脚本导入后预运行过期问题并保证 Phase-0 重放的幂等性。
### [#6504](https://github.com/Vispie-AI/VisPie_backend/pull/6504) fix(studio): restore item asset versions
- **日期**：2026-07-29 | **状态**：✅ 已合并
- **问题**：Studio 资产编辑器中，物品类资产的版本恢复功能失效，点击还原时报 `Restore failed`。
- **修复**：在视觉引用历史还原的校验与交换逻辑中补充 `item_refs`，使物品资产与角色、场景的还原路径一致。
- **成果**：物品资产可正常还原历史版本，并新增 Photograph 类型回归测试。

### [#6496](https://github.com/Vispie-AI/VisPie_backend/pull/6496) fix(studio): place import notes beside script sections
- **日期**：2026-07-29 | **状态**：✅ 已合并
- **问题**：导入备注统一显示在文档顶部横幅，无法与对应脚本段落关联，难以定位问题。
- **修复**：将分段来源暴露至 Script 文档节，把分段级备注内联到第一个匹配节，文档级备注仍保留在顶部横幅。
- **成果**：备注精确显示在相关脚本节旁，前后端全量测试（179 文件，1878 用例）全部通过。

### [#6487](https://github.com/Vispie-AI/VisPie_backend/pull/6487) fix(reelcraft): show costs as 10 tokens per USD
- **日期**：2026-07-29 | **状态**：✅ 已合并
- **问题**：ReelCraft 未建立面向创作者的独立 Token 计量单位，费用数字与用户直觉（以美元为参考）脱节。
- **修复**：以 10 Token/USD 为新创作者单位，将 Studio 估价、余额、用量、管理员额度等全部换算，底层信用账本保持不变，并拒绝旧授权要求重新询价。
- **成果**：Token 展示与美元换算一致（USD 3 → 30 Token），219 项后端测试及 45 项前端测试全部通过。
### [#6465](https://github.com/Vispie-AI/VisPie_backend/pull/6465) fix(studio): make generated media taggable in chat
- **日期**：2026-07-28 | **状态**：✅ 已合并
- **问题**：Studio 聊天中生成的关键帧和视频已持久化，但主编辑器目录未聚合、后端来源解析器不接受 `session asset:` 协议。
- **修复**：在主编辑器 `@` 视觉选择器中暴露持久化的起止关键帧与已渲染视频，并让严格来源解析器支持 `session asset:` 行及中英文标签。
- **成果**：生成媒体可在聊天中被标记引用，无数据库结构变更，共修改 13 个文件，新增 1,066 行。

### [#6435](https://github.com/Vispie-AI/VisPie_backend/pull/6435) fix(engine): drain the span queue before the response — Cloud Run throttles after
- **日期**：2026-07-27 | **状态**：✅ 已合并
- **问题**：Cloud Run 在 HTTP 响应返回后立即限速，导致 BatchSpanProcessor 后台导出器冻结，G3~G7 阶段的 Langfuse span 全部丢失。
- **修复**：在 `run_chain` 的 `finally` 块及两个 pre-run 根节点返回前，调用 `flush_tracing()` 强制清空 span 队列。
- **成果**：所有阶段 span 在响应前完成导出，Langfuse 轨迹不再截断，同时兼顾了 $0 通道的无操作场景。

### [#6424](https://github.com/Vispie-AI/VisPie_backend/pull/6424) fix(engine): K1 follow-up — five defects from the #6397 review
- **日期**：2026-07-27 | **状态**：✅ 已合并
- **问题**：#6397 合并后发现五个缺陷：幂等键因 `studio_session_id` 写入导致重放永久失败、厂商 span 未被隔离、恢复路径未传递 session 键、测试向生产 Langfuse 输出垃圾 span、以及修复 #1 带来的镜像冲突。
- **修复**：幂等键改用固定身份元组，合并前清除 SDK span 处理器，恢复路径从 `PreRunState` 读取 session，测试统一使用保留 TLD，冲突裁决改为比较身份键而非哈希值。
- **成果**：五个 P1/P2 缺陷全部消除，回归测试 1349 通过，CI 不再向生产 Langfuse 发送垃圾数据。
### [#6297](https://github.com/Vispie-AI/VisPie_backend/pull/6297) fix(e2e): auto-rollback finds last-green revision by name, not image tag
- **日期**：2026-07-23 | **状态**：✅ 已合并
- **问题**：自动回滚通过镜像标签查找 Cloud Run 修订版本，但 Cloud Run 将标签解析为摘要，导致匹配失败、回滚从不生效。
- **修复**：改为通过修订版本名称中内嵌的短 SHA 进行匹配，确保准确定位目标修订版本。
- **成果**：自动回滚现在可正确切换到最后一个绿色修订版本，自愈功能真正生效。

### [#6039](https://github.com/Vispie-AI/VisPie_backend/pull/6039) fix(studio): "not linked"徽章遮挡卡片
- **日期**：2026-07-20 | **状态**：✅ 已合并
- **问题**：树视图孤立节点徽章 Y 坐标偏小，被卡片覆盖下半部分。
- **修复**：translate Y 从 -10 改为 -22，徽章完全位于卡片上方。
- **成果**：徽章可读，其余节点不受影响。

### [#5983](https://github.com/Vispie-AI/VisPie_backend/pull/5983) fix(monitoring): retire vio-gateway liveness_silent alert (Vio de-prioritized)
- **日期**：2026-07-19 | **状态**：✅ 已合并
- **问题**：vio-gateway liveness_silent Critical 告警已连续触发约 21 天，而 Vio 子系统已不再是监控优先级。
- **修复**：将 vio-gateway 从 CRITICAL_AGENTS_ALWAYS 与 CRITICAL_SILENT_AGENTS 配置中移除，消除持续告警噪音。
- **成果**：下次 Prefect 定时运行（约 15 分钟内）后告警自动停止，无需手动重部署。
### [#5832](https://github.com/Vispie-AI/VisPie_backend/pull/5832) fix(amy-nanobot): per-thread session + concurrency (stop cross-thread context bleed)
- **日期**：2026-07-18 | **状态**：✅ 已合并
- **问题**：Amy 在群组话题线程间共享会话上下文，导致跨线程内容串扰答非所问。
- **修复**：将 session_id 及并发表达式由 chat_id 改为 conversation_key，实现每线程独立会话与并发处理。
- **成果**：各线程拥有独立对话记忆，Stop 按钮可正确取消线程内运行，不同线程可并发执行无阻塞。

### [#5802](https://github.com/Vispie-AI/VisPie_backend/pull/5802) fix(reelcraft-daily-report): default digest model to Haiku, harden JSON extraction
- **日期**：2026-07-17 | **状态**：✅ 已合并
- **问题**：Sonnet 5 默认开启思考模式，1200 token 预算全被思考块耗尽，JSON 正则无内容可匹配，日报摘要持续回退失败。
- **修复**：将默认摘要模型切换为 `claude-haiku-4-5-20251001`（无默认思考），并强化 JSON 提取逻辑与 `max_tokens` 设置。
- **成果**：日报中文摘要可稳定生成，不再因思考块导致 JSON 提取失败。

### [#5801](https://github.com/Vispie-AI/VisPie_backend/pull/5801) fix(reelcraft-daily-report): parse text blocks from thinking-capable model responses
- **日期**：2026-07-17 | **状态**：✅ 已合并
- **问题**：Sonnet 响应以思考块开头，解析器假设 `content[0]` 为文本块，`KeyError 'text'` 导致摘要再次回退。
- **修复**：修改解析器合并所有 `type=="text"` 内容块，并添加图片数量日志便于验证卡片附件。
- **成果**：中文摘要可正确从思考模型响应中提取，Lark 卡片图片附件路径验证成功。

### [#5800](https://github.com/Vispie-AI/VisPie_backend/pull/5800) fix(reelcraft-daily-report): fetch summary key via WIF + always attach page images
- **日期**：2026-07-17 | **状态**：✅ 已合并
- **问题**：仓库 Secret `ANTHROPIC_API_KEY` 密钥轮换后失效（401），LLM 摘要步骤认证失败，首张 Lark 卡片无法生成中文摘要。
- **修复**：改用 WIF 身份从 GCP Secret Manager 运行时读取 `viral-to-game-anthropic-key`，并确保卡片始终附带页面截图。
- **成果**：LLM 摘要认证问题从根源修复，页面图片稳定附加到每张 Lark 日报卡片。

### [#5726](https://github.com/Vispie-AI/VisPie_backend/pull/5726) fix(studio): make the self-drawn scroll thumb draggable
- **日期**：2026-07-16 | **状态**：✅ 已合并
- **问题**：Studio 聊天列隐藏原生滚动条并绘制自定义滑块，但滑块设置了 `pointer-events-none` 且无指针事件处理，用户无法拖动滚动。
- **修复**：为三个自绘滚动滑块添加 `pointerdown`/`pointermove`/`pointerup` 事件处理，实现可拖动交互。
- **成果**：Studio 聊天列、@弹窗和素材选择器列表的自定义滚动条均可正常拖动。

### [#5717](https://github.com/Vispie-AI/VisPie_backend/pull/5717) fix(studio): three-direction review can't be skipped on the full-script canvas path
- **日期**：2026-07-16 | **状态**：✅ 已合并
- **问题**：通过自由探索画布粘贴完整脚本时，三方向评审步骤被跳过，代理直接进入分支生成阶段。
- **修复**：修复 `_narrative_direction_gate` 漏洞（无制品时直通）及提示层冗余兼容代码，确保所有路径均须完成方向选择。
- **成果**：无论通过哪种入口添加脚本，三方向评审均不可跳过，流程一致性得到保障。

### [#5616](https://github.com/Vispie-AI/VisPie_backend/pull/5616) fix(nanobot): keep exception type in Codex error logs, fail fast on timeouts
- **日期**：2026-07-14 | **状态**：🔀 待合并
- **问题**：Codex 超时异常的 str() 为空，导致错误日志无法识别超时类型，重试逻辑将其误判为致命错误。
- **修复**：空错误消息时回退到异常类名输出，并将 httpx 超时异常标记为不可重试以快速失败。
- **成果**：错误日志可诊断，用户不再因超时被迫多轮等待（最坏情况从 40 分钟降至一次 600 秒）。

### [#5566](https://github.com/Vispie-AI/VisPie_backend/pull/5566) fix(standup-digest): restore correct standup group id and English digest
- **日期**：2026-07-13 | **状态**：✅ 已合并
- **问题**：standup 摘要群组 ID 被误改，语言配置被改为非英文，导致摘要发送至错误群组。
- **修复**：还原正确群组 ID 与英文语言设置，保留 DEFAULT_BASE_APP 重命名。
- **成果**：摘要正确发送，secret_scan 及 dry-run 验证均通过。

### [#5422](https://github.com/Vispie-AI/VisPie_backend/pull/5422) fix(amy-codex): don't crash the turn on >64KB codex --json event lines
- **日期**：2026-07-11 | **状态**：🚫 已关闭
- **问题**：amy-codex 在解析超过 64KB 的 codex --json 流式事件行时触发分块长度异常，导致对话轮次崩溃。
- **修复**：扩大流式读取器的行大小上限，消除超长行引发的分隔符解析错误。
- **成果**：codex 10% 桶用户不再因超长事件行遭遇红色错误卡片。
### [#5362](https://github.com/Vispie-AI/VisPie_backend/pull/5362) fix(frontend-internal): pin Sourcing Email Blast + creator-pool to app FastAPI
- **日期**：2026-07-09 | **状态**：✅ 已合并
- **问题**：内部前端 Sourcing Email Blast 工具生产环境完全失效，Sender Profile 下拉为空，所有 API 请求均因路由未切换到 ECS 而 404。
- **修复**：在 `ECS_PINNED_ROUTES` 中新增两条固定条目，将 `/api/v1/creator-pool/` 和 `/api/internal_only/sourcing-email-blast/` 固定指向 `app.vizzylabs.ai/fastapi` 旧版后端。
- **成果**：邮件发送页面恢复正常，发件人列表和活动导入接口均返回 200，本地验证通过后合并生效。

### [#5275](https://github.com/Vispie-AI/VisPie_backend/pull/5275) revert(reelcraft): remove clip-render throttle — fal parallelizes better unthrottled
- **日期**：2026-07-06 | **状态**：✅ 已合并
- **问题**：#5273 引入的 Semaphore(3) 节流使 4 片段批次耗时超 25 分钟并触发 Seedance 回退，性能反而变差。
- **修复**：回退 #5273，移除并发节流，恢复完全并行模式，由 fal 平台自身队列进行并行调度。
- **成果**：5 片段批次不节流完成仅需约 382 秒（全 Veo），批量渲染恢复高效并避免 Seedance 回退。

### [#5273](https://github.com/Vispie-AI/VisPie_backend/pull/5273) fix(reelcraft): throttle concurrent clip renders (keep batch on fal/Veo)
- **日期**：2026-07-06 | **状态**：✅ 已合并
- **问题**：`generate_missing_clips` 无限并发触发所有缺失片段，超出 fal.ai 并发上限后失败并回退到不支持唇形同步的 Seedance。
- **修复**：引入 Semaphore(3) 限制最大并发数，确保批量渲染请求不超出 fal 平台限额。
- **成果**：防止并发超限导致的回退问题，保证唇形同步质量（后被 #5275 回退）。

### [#5251](https://github.com/Vispie-AI/VisPie_backend/pull/5251) fix(reelcraft): graph clips render silent — end caption/audio mismatch
- **日期**：2026-07-05 | **状态**：✅ 已合并
- **问题**：Blood Money 剧情 clip 的 AI 生成音频与字幕内容不一致，Seedance 2.0 默认开启音频并自行捏造台词。
- **修复**：为 generate_video 新增 generate_audio 参数，graph clip 生成时默认静音（False），接口层可按需覆盖。
- **成果**：剧情 clip 以静音方式渲染，字幕与画面一致，音画矛盾问题彻底消除。

### [#5247](https://github.com/Vispie-AI/VisPie_backend/pull/5247) fix(amy): codex-dispatch recipe — verified dispatch path that can actually run
- **日期**：2026-07-05 | **状态**：✅ 已合并
- **问题**：Amy 的 codex-dispatch 技能分发路径从未成功运行，7 条记录均无 Session Link，48 小时日志零分发标记。
- **修复**：重写 SKILL.md 文档，修正超时参数、本地仓库路径、git token 获取及 codex 执行目录共五处缺陷，并在生产容器上端到端验证。
- **成果**：分发链路完整可用，Amy 可成功执行 codex 任务并提交 PR，需重新部署镜像后生效。

### [#5196](https://github.com/Vispie-AI/VisPie_backend/pull/5196) fix(reelcraft): apply edited graph JSON when graph not yet persisted
- **日期**：2026-07-03 | **状态**：✅ 已合并
- **问题**：在图尚未持久化（仅前端缓冲区）的会话中点击 Apply，PATCH 端点返回 404"No decision graph imported"错误，在 staging 会话 `c30542cf` 上已复现。
- **修复**：`applyGraphJson` 改为复用已有 `saveGraph`，该函数在图未持久化时自动先 POST 创建再 PATCH 更新，净减 18 行冗余代码。
- **成果**：无论图是否已持久化，编辑后点击 Apply 均可正常保存并刷新画布，彻底消除 404 报错。

### [#5159](https://github.com/Vispie-AI/VisPie_backend/pull/5159) fix(amy): crash-proof Bitable cell extraction + webhook non-JSON guard
- **日期**：2026-07-02 | **状态**：✅ 已合并
- **问题**：Amy 从 Lark Bitable 读取候选人数据时，对数字/时间戳字段执行文本路径导致 `'float' object is not subscriptable` 崩溃，且 webhook 遇到非 JSON payload 时返回 500 并触发 Lark 重试风暴。
- **修复**：新增 `flattenCell()`/`plainFields()` 辅助函数覆盖所有单元格类型并支持 `--plain` 标志；为 `parse_message` 增加非 JSON 保护，异常时返回 `None` 而非抛出。
- **成果**：Bitable 提取不再崩溃，webhook 500 错误消除，接口向后兼容，并附 19 个单元测试覆盖。
### [#5118](https://github.com/Vispie-AI/VisPie_backend/pull/5118) fix(reelcraft): stop the Studio Video Play-in-feed CTA from clipping off-screen
- **日期**：2026-07-01 | **状态**：✅ 已合并
- **问题**：Studio 视频阶段的"在 Feed 中播放"按钮因父容器缺少 `min-w-0` 被推出视口右侧，导致按钮被裁剪不可见。
- **修复**：为右侧内容列添加 `min-w-0`，按钮头部改为 `justify-between` + `flex-wrap`，窄面板时自动换行显示。
- **成果**：按钮在各屏幕尺寸下均可见，纯布局修复，构建通过。

### [#5087](https://github.com/Vispie-AI/VisPie_backend/pull/5087) fix(reelcraft): auto-fall back to Claude for text calls when Vertex is denied
- **日期**：2026-06-29 | **状态**：✅ 已合并
- **问题**：#5081 将客户端切换为 Vertex 模式后，SA 缺少 aiplatform.user 权限导致全部文本和视频调用均返回 403，整条流水线中断。
- **修复**：在 _generate_with_retry 中识别 Vertex 鉴权失败，纯文本调用自动降级至 Claude，多模态视频调用仍报错提示授权缺失。
- **成果**：SA 未授权期间文本模式经由 Claude 恢复正常，SA 授权后自动切回 Vertex，无需手动切换模式。

### [#5063](https://github.com/Vispie-AI/VisPie_backend/pull/5063) fix(reelcraft): agent silently stops responding to follow-ups after a deploy (SDK resume hang)
- **日期**：2026-06-28 | **状态**：🔀 待合并
- **问题**：Cloud Run 每次部署启动新实例磁盘为空，SDK 会话文件丢失导致 agent 对后续消息无响应。
- **修复**：仅在当前进程内恢复 SDK 会话，跨重启的上下文由每轮状态前导文本承载。
- **成果**：follow-up 消息与 continue/retry 操作不再挂起，agent 可正常响应后续对话。

### [#5062](https://github.com/Vispie-AI/VisPie_backend/pull/5062) fix(reelcraft): lock_visual_references saves refs under fixed art_id (Studio Characters/Scenes empty)
- **日期**：2026-06-28 | **状态**：✅ 已合并
- **问题**：agent 工具保存视觉参考时未指定固定 art_id，Studio 角色与场景面板读取固定 ID 时 404 显示空白。
- **修复**：将 visual_references artifact 改为以固定 art_id="visual_references" 写入，保证各消费方均可命中。
- **成果**：Studio Characters 和 Scenes 阶段正常展示角色与场景内容，Cast & Sets 面板数据一致。

### [#5061](https://github.com/Vispie-AI/VisPie_backend/pull/5061) fix(reelcraft): lock_visual_references works without a source video (text mode)
- **日期**：2026-06-28 | **状态**：✅ 已合并
- **问题**：纯文本输入模式下 lock_visual_references 强依赖源视频而报错，导致流水线卡死在脚本阶段无法产出图片或视频。
- **修复**：将源视频改为可选，无源视频时跳过帧提取，直接从分析描述生成角色与场景参考。
- **成果**：文字创作模式全流程可跑通，图片与视频片段正常生成，视频模式行为不受影响。

### [#5051](https://github.com/Vispie-AI/VisPie_backend/pull/5051) revert(reelcraft): #5042 one-click Start (landed in disabled code path)
- **日期**：2026-06-27 | **状态**：🚫 已关闭
- **问题**：#5042 添加的一键 Start 按钮位于 `!graphWorkspaceActive` 分支，因 `graphWorkspaceActive` 硬编码为 `true` 而永远不会执行，新增 UI 完全无法展示。
- **修复**：回退 #5042 的全部改动，恢复 `Create.tsx` 及 `ProductionChain` 组件至合并前状态，保持 master 分支整洁。
- **成果**：清除了无效代码，为在真正的 `GraphWorkspace` 界面重新实现该功能铺平道路。
### [#4951](https://github.com/Vispie-AI/VisPie_backend/pull/4951) fix(amy-nanobot): point GitHub App creds at rebuilt app 4073428
- **日期**：2026-06-25 | **状态**：✅ 已合并
- **问题**：Amy 无法审批或合并 PR，因 GitHub App ID 仍指向已于 06-17 删除的旧应用，token 铸造 404 失败。
- **修复**：将部署配置中的 GITHUB_APP_ID 和 GITHUB_INSTALLATION_ID 更新为新应用 4073428 及其安装 ID 140788856。
- **成果**：Amy 的 GitHub 操作恢复正常，下次 redeploy 不再回退到失效凭据。

### [#4948](https://github.com/Vispie-AI/VisPie_backend/pull/4948) fix(eva-nanobot): route Eva through codex/gpt-5.5 instead of denied Bedrock
- **日期**：2026-06-25 | **状态**：✅ 已合并
- **问题**：Eva-nanobot 因 DenyAllBedrock 策略于 06-14 生效，所有 Bedrock 调用被显式拒绝，Eva 无法响应。
- **修复**：将 Eva 的 LLM_MODEL 改为 openai-codex/gpt-5.5 并挂载 codex-shared-token 卷，与 Amy 配置对齐。
- **成果**：Eva 恢复正常对话，Bedrock 仅保留为 fallback，配置与 Amy 保持一致。
### [#4914](https://github.com/Vispie-AI/VisPie_backend/pull/4914) fix(reelcraft): synthesize start frame for prompt-only clips so kling i2v can render
- **日期**：2026-06-24 | **状态**：✅ 已合并
- **问题**：纯提示词片段调用 Kling 图转视频模型时因缺少 `start_image_url` 触发 HTTP 422 错误，且失败被静默吞没，前端无任何错误提示。
- **修复**：对无起始帧节点先通过默认图像模型合成 9:16 开场帧再传入视频生成；`generateMissing` 在 200 响应中检测 `status=error` 并向前端抛出提示。
- **成果**：生产环境互动剧失败分支（5 个卡住片段）恢复正常生成，前端错误不再静默，现有全流程无回归。

### [#4805](https://github.com/Vispie-AI/VisPie_backend/pull/4805) fix(nanobot): pre-post thinking card before Hatchet dispatch
- **日期**：2026-06-23 | **状态**：✅ 已合并
- **问题**：Hatchet云调度延迟期间（延迟最高265秒），"🧠 Thinking"思考卡片需等待数十秒才出现，严重影响用户体验。
- **修复**：将思考卡片发送从Hatchet任务内部提前至`_flush_batch`的分发前预发送，任务通过`prepost_card_id`复用该卡片。
- **成果**：卡片展示与Hatchet调度延迟解耦，消息发送后即可即时看到思考卡片，并保证失败软降级和向后兼容。

### [#4746](https://github.com/Vispie-AI/VisPie_backend/pull/4746) fix(monitoring): drop decommissioned amy from liveness safety-net
- **日期**：2026-06-20 | **状态**：✅ 已合并
- **问题**：Lark运营频道因`amy`存活探针cron被注释导致`liveness_silent`告警每30分钟触发一次，持续约3.8天。
- **修复**：将`amy`从`CRITICAL_AGENTS_ALWAYS`中移除，保留在`CRITICAL_SILENT_AGENTS`，并新增回归测试。
- **成果**：告警在下次Prefect运行后停止，52个测试全部通过，`vio-gateway`成为唯一强制监控项。
### [#4713](https://github.com/Vispie-AI/VisPie_backend/pull/4713) fix(nanobot): forward LARK_APP_ID/LARK_APP_SECRET to exec env
- **日期**：2026-06-19 | **状态**：🔀 待合并
- **问题**：exec env 白名单缺 Lark 凭证，密钥轮换后飞书技能报认证失败。
- **修复**：`shell.py` `_build_env` 补加 `LARK_APP_ID/SECRET`。
- **成果**：子进程直读运行时凭证，不再依赖 config.json 过期密钥。

### [#4696](https://github.com/Vispie-AI/VisPie_backend/pull/4696) fix(feishu-doc): wire `fetch <url>` command + use live LARK_* credentials
- **日期**：2026-06-18 | **状态**：✅ 已合并
- **问题**：feishu-doc 技能的 `fetch <url>` CLI 入口从未接入，且 `auth.js` 使用已失效的 `FEISHU_APP_*` 凭证，导致 Amy 无法读取任何飞书表格。
- **修复**：在 `index.js` 新增 `fetchByUrl()` 及 `fetch <url>` 分支并分发至各读取器，`auth.js` 改为优先读取容器内有效的 `LARK_APP_*` 凭证。
- **成果**：Amy 可正常读取飞书 Wiki/Sheet，经真实容器验证认证通过并返回 Markdown 表格。

### [#4610](https://github.com/Vispie-AI/VisPie_backend/pull/4610) fix(deploy): point amy-nanobot at rebuilt AmyVizzylabs GitHub App
- **日期**：2026-06-17 | **状态**：🔀 待合并
- **问题**：旧版 AmyVizzylabs GitHub App（App ID `2793033`）被删除，amy-nanobot 失去推送和开 PR 能力。
- **修复**：更新部署工作流，将 App ID、Installation ID 及私钥文件名替换为新建 GitHub App 的配置。
- **成果**：下次部署不再回退到已删除的旧 App，amy-nanobot 推送与合并权限恢复正常。

### [#4587](https://github.com/Vispie-AI/VisPie_backend/pull/4587) fix(monitoring): stop liveness_silent paging for retired amy-prod shadow
- **日期**：2026-06-16 | **状态**：🔀 待合并
- **问题**：amy-prod 影子容器（OpenClaw shadow，端口 18789）已被有意下线，R4 liveness_silent 规则仍每 30 分钟触发 Critical 告警。
- **修复**：将 `amy` 从 `CRITICAL_SILENT_AGENTS` 列表移除，同步更新合成健康告警测试，新增 `test_amy_shadow_silent_does_not_page`。
- **成果**：amy-prod 影子栈停止页面告警，vio-gateway 及用户侧 amy-nanobot 监控均不受影响。

### [#4188](https://github.com/Vispie-AI/VisPie_backend/pull/4188) fix(nanobot): deliver message tool text content — it was silently dropped
- **日期**：2026-06-03 | **状态**：✅ 已合并
- **问题**：nanobot _drain_outbound只遍历media附件，msg.content文本从未发送；loop.py的防重复发送机制也将最终文本丢弃，Lark文档链接从未到达用户。
- **修复**：在lark/client.py新增send_text_message，nanobot_server.py的_drain_outbound先发content文本再发媒体附件。
- **成果**：修复影响全部13个fleet机器人，message tool文本内容从此正常送达用户，无双发问题。

### [#4187](https://github.com/Vispie-AI/VisPie_backend/pull/4187) fix(creative-agent): deliver Lark doc link only + accept en/em-dash timestamps
- **日期**：2026-06-03 | **状态**：✅ 已合并
- **问题**：用户反馈创作方案应只发Lark文档链接而非markdown附件；两次实测中em-dash时间戳触发门禁误报浪费一轮检查。
- **修复**：SKILL.md及wrapper改为只发送Lark文档链接，filming_timestamps正则接受连字符及全角破折号变体。
- **成果**：en-dash格式好样本通过测试，回归全部通过，用户交付体验更简洁直接。

### [#4186](https://github.com/Vispie-AI/VisPie_backend/pull/4186) fix(creative-agent): parameterize gate format count + --help + doc URL delivery
- **日期**：2026-06-03 | **状态**：✅ 已合并
- **问题**：发布门禁对format数量硬编码≥6，用户要求5个format时Amy无法通过门禁并违反铁规则绕过校验。
- **修复**：self-check.js添加--formats N参数，publish-gameplan.sh增加--help及正整数校验，SKILL.md明确合法退出路径防止绕过行为。
- **成果**：5格式文档使用--formats 5可通过，非法参数正确退出，首次实测完整pipeline运行成功。
### [#4135](https://github.com/Vispie-AI/VisPie_backend/pull/4135) fix(amy): expose scraper creds to exec env + fix Langfuse trace observability
- **日期**：2026-06-02 | **状态**：✅ 已合并
- **问题**：ExecTool 白名单缺少爬虫 API Key，#4115 的容器注入未完全生效；Langfuse trace 输入取最旧消息且工具 span 缺失 args/result。
- **修复**：将三个爬虫 Key 加入 exec 环境白名单；修正 trace.input 取最新用户消息；工具事件附加 args/result 供追踪钩子使用。
- **成果**：exec 正确传递爬虫凭证，Langfuse trace 输入与工具调用信息准确，有机视频计划排障效率显著提升。

### [#4115](https://github.com/Vispie-AI/VisPie_backend/pull/4115) fix(amy-nanobot): inject social-scraper API keys (RAPIDAPI/TIKHUB/YOUTUBE) into .env.nanobot
- **日期**：2026-06-02 | **状态**：✅ 已合并
- **问题**：部署脚本 heredoc 未将三个社交爬虫 API Key 写入 .env.nanobot，导致 social-scraper 技能无凭证，有机视频计划退化为通用网页搜索。
- **修复**：在 .env.nanobot heredoc 中补充 RAPIDAPI_KEY、TIKHUB_API_KEY、YOUTUBE_API_KEY，与 LANGFUSE_* 同模式注入，无新建密钥。
- **成果**：重新部署后 amy-nanobot 可调用 TikTok/YouTube 爬虫，有机视频排名分析恢复正常。

### [#4051](https://github.com/Vispie-AI/VisPie_backend/pull/4051) fix(shadow-judge): switch fair-judge to Gemini (DeepSeek key out of balance)
- **日期**：2026-05-31 | **状态**：✅ 已合并
- **问题**：DeepSeek 余额耗尽，fair-judge 全量返回 `error`，shadow arena 裁判层瘫痪。
- **修复**：切换为 Gemini，模型名改读 `GEMINI_JUDGE_MODEL` env，workflow 中 `JUDGE_BACKEND` 改为 repo variable。
- **成果**：实测 Gemini 正常返回 verdict，裁判层恢复，后端和模型均可无代码变更切换。

### [#4047](https://github.com/Vispie-AI/VisPie_backend/pull/4047) fix(monitoring): vio-liveness skips ephemeral *-staging tenants
- **日期**：2026-05-31 | **状态**：🚫 已关闭
- **问题**：CI 短暂创建的 staging 容器被采集入库，销毁后约 1 小时触发虚假 `liveness_silent` 告警。
- **修复**：在采集层以 `-staging($|-)` 正则过滤 staging 租户，使其不写入 DB 和自动发现。
- **成果**：staging 容器完全排除于监控链路，虚假告警消除，不误伤含 staging 子串的真实租户名。
### [#4030](https://github.com/Vispie-AI/VisPie_backend/pull/4030) fix(amy-lark): auto-refresh tenant_access_token on 99991663 for card send/update
- **日期**：2026-05-30 | **状态**：✅ 已合并
- **问题**：Lark 长任务超过 token 有效期后，send_card/update_card 未自动刷新令牌，连续触发 47 次 99991663 错误，卡片卡死在执行中状态。
- **修复**：在 update_card 和 send_card 中各加外层 range(2) token 刷新重试，与内层 range(3) 网络重试正交，新增 test_card_token_retry.py 覆盖 9 个场景。
- **成果**：彻底消除第三次同类卡片卡死复现，9 项新测试全部通过，53 项回归测试无回归。

### [#3925](https://github.com/Vispie-AI/VisPie_backend/pull/3925) fix(amy-codex): re-derive prior_messages from Lark chat history
- **日期**：2026-05-28 | **状态**：✅ 已合并
- **问题**：amy-codex 每次响应均为冷启动，`prior_messages` 被硬编码为空列表，导致对话无历史上下文。
- **修复**：从 Lark `/im/v1/messages` 接口拉取近期消息，构建时序化的 `prior_messages` 注入 Codex 提示。
- **成果**：Amy 可跨轮次正确引用历史对话，"你怎么知道的？" 等追问问题得以准确回答。
### [#3908](https://github.com/Vispie-AI/VisPie_backend/pull/3908) fix(vio): register correct OpenClaw event names for langfuse-tracer
- **日期**：2026-05-27 | **状态**：✅ 已合并
- **问题**：Hook 注册了错误的事件名 `notification:receive/send`，OpenClaw 从未将消息事件分发给该 Hook，追踪始终为 0。
- **修复**：将 HOOK.md 事件名改为 OpenClaw 实际派发的 `message:received/sent`，并补充 sessionKey 回退逻辑。
- **成果**：彻底关闭从 #3864 延续的 Bug 链，studyx/shesaid 的 Langfuse 追踪正式接通。

### [#3906](https://github.com/Vispie-AI/VisPie_backend/pull/3906) fix(amy-codex): parse codex --json event stream for accurate tool count
- **日期**：2026-05-27 | **状态**：✅ 已合并
- **问题**：Activity 卡片始终显示"0 calls"，Langfuse 核查 66/66 条记录 tool_count 均为 0，确认为展示层 Bug。
- **修复**：改用 `codex exec --json` 解析 JSONL 事件流，以 `item.completed` 类型统计工具调用数，保留旧格式回退。
- **成果**：工具调用次数准确上报，Activity 卡片与 Langfuse metadata.tool_count 均显示正确数值。

### [#3905](https://github.com/Vispie-AI/VisPie_backend/pull/3905) fix(vio): correct OpenClaw event field mapping in langfuse-tracer
- **日期**：2026-05-27 | **状态**：✅ 已合并
- **问题**：sessionKey 取值路径错误导致每条消息都提前返回，Hook 加载正常但 Langfuse 追踪仍为 0。
- **修复**：将 sessionKey 读取改为 `event.sessionKey`，并修正 received/sent 两类事件的上下文字段名。
- **成果**：字段映射修正后，studyx/shesaid 的消息事件可正常生成 Langfuse Trace。

### [#3901](https://github.com/Vispie-AI/VisPie_backend/pull/3901) fix(vio): use cp not rsync in sync_hooks (JuiceFS EPERM)
- **日期**：2026-05-27 | **状态**：✅ 已合并
- **问题**：`sync_hooks` 使用 `rsync -a` 时，JuiceFS 以 EPERM 拒绝 chown/chmod 调用，新 Hook 实际从未写入租户工作区。
- **修复**：将 rsync 替换为 `cp -rf`，仅复制内容不保留属性，并加入写入验证与逐 Hook 错误上报。
- **成果**：langfuse-tracer 成功同步至所有租户 workspace/hooks，解决 #3864/#3872 以来的部署失败链。
### [#3877](https://github.com/Vispie-AI/VisPie_backend/pull/3877) fix(amy-codex): inject reply parent text into prompt server-side
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：`lark_webhook.py` 只读取 `content.text`，未提取 `parent_id`，引用消息上下文完全丢失，Codex 产生幻觉回复"I don't see the quoted message"。
- **修复**：在 Python 层服务端获取父消息文本，以 `[reply_to: …]` 块形式预注入提示词，绕过对模型主动工具调用的依赖。
- **成果**：Amy-Codex 在 Lark 引用回复场景下可正确感知被引用内容，消除了因上下文缺失导致的回复漂移。

### [#3872](https://github.com/Vispie-AI/VisPie_backend/pull/3872) fix(vio): close langfuse-tracer rollout gap on existing tenants
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：#3864/#3868 合并后 langfuse-tracer 对全部 22 个租户均未生效，排查发现三层独立缺陷：注入脚本未注册钩子、并行子 shell 未导出环境变量、rsync 未将钩子目录同步至 JFS。
- **修复**：独立添加 langfuse-tracer 的幂等注入块、显式 `export LANGFUSE_*` 变量、并在 rsync 后校验目标目录是否存在。
- **成果**：langfuse-tracer 在 StudyX 和 SheSaid 租户上成功激活，Langfuse 可正常接收 Vio 对话追踪数据。

### [#3868](https://github.com/Vispie-AI/VisPie_backend/pull/3868) fix(vio): replace heredoc with echo block for Langfuse .env upsert
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：#3864 在 YAML run-block 中使用 heredoc，bash 要求终止符须在第 0 列，缩进导致终止符被误读，部署静默成功但容器从未重建。
- **修复**：将 heredoc 替换为花括号分组的 `echo` 块重定向写文件，消除缩进约束并添加注释防止再次踩坑。
- **成果**：vio-studyx 和 vio-shesaid 容器在后续部署中正确重建，LANGFUSE_* 环境变量成功注入。

### [#3863](https://github.com/Vispie-AI/VisPie_backend/pull/3863) fix(amy-prompt): remove .env.merged hallucination in fleet AGENTS.md
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：舰队 AGENTS.md 指示 Amy 从不存在的 `.env.merged` 读取 API 密钥，6 天内造成 15 次工具调用失败，占全部 ERROR 级观测的 18.5%。
- **修复**：删除 AGENTS.md 中 `.env.merged` 相关条目，将密钥来源说明更新为 `docker run -e` 注入和 GitHub Variables。
- **成果**：消除最高频工具调用错误，每次迭代节省约 40K prompt token 和 7–10s 延迟。

### [#3859](https://github.com/Vispie-AI/VisPie_backend/pull/3859) fix(amy-codex): heartbeat card refresh + anti-realtime-hallucination guard
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：纯推理轮次（无工具调用）因卡片更新仅依赖 exec/tool 标记而冻结不动；同时 Codex 在零工具调用下伪造了实时天气数据"28°C 小雨"。
- **修复**：引入后台 heartbeat 任务每 3 秒渲染工作卡片，在系统提示中明确列出 Codex 无法获取的实时信息类型并添加气候知识豁免条款。
- **成果**：用户在纯推理轮次也能看到卡片定时刷新，Amy 在被问及实时数据时能正确声明无法获取。

### [#3858](https://github.com/Vispie-AI/VisPie_backend/pull/3858) fix(amy-codex): heartbeat card refresh + anti-realtime-hallucination guard
- **日期**：2026-05-26 | **状态**：🚫 已关闭
- **问题**：#3855 部署后纯推理轮次卡片静止不动，且 Codex 幻觉生成实时天气数据，两个 bug 需同时修复。
- **修复**：提交了 heartbeat 后台任务和 prompt 加固方案，但因与 #3855 squash-merge 产生冲突，本 PR 被关闭并由 rebased 副本 #3859 替代。
- **成果**：作为过渡 PR 推动了 heartbeat 机制和反幻觉 prompt 的最终落地（由 #3859 实际合并）。

### [#3855](https://github.com/Vispie-AI/VisPie_backend/pull/3855) fix(amy-codex): stream codex stdout + fix Activity 0-call counter
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：Activity 面板始终显示"0 calls"（正则未匹配 Codex CLI 实际输出格式），且 `proc.communicate()` 阻塞导致复杂任务期间用户只能看到静态思考卡片长达 30–120 秒。
- **修复**：将 `_run_codex` 改为逐行流式读取 stdout，新增 `^(?:exec|tool)\b` 正则，通过 `on_progress` 回调限速触发 Lark 卡片更新（默认间隔 3 秒）。
- **成果**：工具调用计数准确，用户在长耗时任务中可实时看到卡片从"思考中"变为"进行中"并刷新工具数量。

### [#3746](https://github.com/Vispie-AI/VisPie_backend/pull/3746) fix(amy-nanobot): retry update_card on transient httpx errors
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：Lark `update_card` 在 TLS 握手超时时直接失败，导致成功的 nanobot 响应被覆盖为空白错误卡片。
- **修复**：为 `update_card` 添加指数退避重试（最多 3 次），并在顶层异常处理中改用异常类名显示错误信息。
- **成果**：避免因短暂网络抖动将成功操作（如充值）误报为错误，防止用户重复提交。

### [#3745](https://github.com/Vispie-AI/VisPie_backend/pull/3745) fix(amy-codex): tool guide — feishu-doc skill actually supports --action create
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：身份提示词错误指引 codex 通过 curl 创建飞书文档，而技能脚本已原生支持 `--action create`。
- **修复**：更新 `identity.py` 工具指引，将 `--action create` 作为正式选项并说明创建→追加内容的完整链路。
- **成果**：codex 可直接调用飞书文档技能创建文档，消除了幻觉返回"已完成"而不实际执行的风险。

### [#3744](https://github.com/Vispie-AI/VisPie_backend/pull/3744) fix(amy-codex): include skills/common/ so feishu-doc can require feishu-client
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：PR #3743 部署后，feishu-doc 技能在启动时因缺少 `skills/common/feishu-client.js` 而崩溃。
- **修复**：在 Dockerfile 中补充 `COPY project_amy/shared/skills/common /skills/common` 一行。
- **成果**：feishu-doc 技能在 amy-codex 容器中可正常加载并执行飞书文档操作。

### [#3742](https://github.com/Vispie-AI/VisPie_backend/pull/3742) fix(gateway): card.action.trigger must skip ab_split routing
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：Lark 按钮点击回调经过 `resolveAbSplit()` 路由，会被分配到无卡片处理器的 amy-codex，导致反馈按钮失效。
- **修复**：在 `lark-webhook.ts` 中提前检测 `isCardAction`，跳过 ab_split 路由逻辑，将所有回调固定发往 nanobot。
- **成果**：codex 分桶用户的反馈按钮点击可正确到达 nanobot 的 `handle_card_action`，卡片状态更新正常。
### [#3728](https://github.com/Vispie-AI/VisPie_backend/pull/3728) fix(amy-codex): roll codex bucket back to 0% pending feature parity
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：Codex桶在30%实流量下暴露出反馈按钮缺失、Lark文档工具未挂载等功能差距。
- **修复**：将fleet.json中ab_split.percent由30回滚至0，暂停实流量直至功能对齐完成。
- **成果**：真实用户流量恢复全量走nanobot桶，codex基础设施保留，回滚仅改一处配置。

### [#3727](https://github.com/Vispie-AI/VisPie_backend/pull/3727) fix(amy-codex): ab_split.target double-appended path = 404
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：Day 6上线后网关将请求转发至/lark/webhook/lark/webhook（路径重复），amy-codex返回404导致bot无响应。
- **修复**：从fleet.json的ab_split.target中去掉多余的/lark/webhook前缀。
- **成果**：路由路径恢复正确，codex桶请求成功到达目标端点。

### [#3726](https://github.com/Vispie-AI/VisPie_backend/pull/3726) fix(amy-codex): land ab_split on fleet.json (actual source of truth)
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：Day 6 PR修改了routes.json，但网关部署流程实际通过fleet.json生成routes.json，导致ab_split未真正生效。
- **修复**：将相同的ab_split配置同步写入fleet.json（真正的配置源）。
- **成果**：ab_split配置在正式部署中真正落地，A/B分流开关按预期运行。

### [#3696](https://github.com/Vispie-AI/VisPie_backend/pull/3696) fix(amy-codex): hard-code main Amy app_id, only read app_secret from CI
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：GitHub Secret AMY_LARK_APP_ID实际存储的是amy-fin的app_id，错误使用导致Lark卡片通过错误租户凭证发送，破坏"用户只见一个Bot"的目标。
- **修复**：将main Amy的app_id硬编码到部署Workflow中，只保留app_secret读取自CI Secrets。
- **成果**：amy-codex容器使用正确的Amy身份发送消息，与SPEC §A.1设计保持一致。

### [#3695](https://github.com/Vispie-AI/VisPie_backend/pull/3695) fix(amy-codex): add httpx to requirements
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：Day 1新增的lark_client.py依赖httpx，但requirements.txt未声明，导致容器健康检查失败（ModuleNotFoundError）。
- **修复**：在requirements.txt中固定httpx==0.28.1，与amy-nanobot保持版本一致。
- **成果**：amy-codex容器可正常启动并通过健康检查，服务恢复可用。
### [#3633](https://github.com/Vispie-AI/VisPie_backend/pull/3633) fix(openclaw-base): install long as root so NODE_PATH actually resolves it
- **日期**：2026-05-20 | **状态**：✅ 已合并
- **问题**：#3630中全局安装`long`因`USER openclaw`切换落入用户目录，不在`NODE_PATH`扫描路径内，模块仍无法解析。
- **修复**：将`npm install -g long`移至`USER root`阶段执行，确保包安装在全局路径且`NODE_PATH`可识别。
- **成果**：`long`模块现在可通过`NODE_PATH`正确解析，OpenClaw容器启动稳定，依赖问题彻底修复。

### [#3630](https://github.com/Vispie-AI/VisPie_backend/pull/3630) fix(openclaw-base): install long to NODE_PATH as baileys transitive shim
- **日期**：2026-05-20 | **状态**：✅ 已合并
- **问题**：OpenClaw的Slack扩展通过baileys传递依赖引入`long`，pnpm符号链接布局无法正确提升该包，启动时报`Cannot find module 'long'`。
- **修复**：在Dockerfile中全局安装`long`并将路径加入`NODE_PATH`，绕过pnpm符号链接提升失败的问题。
- **成果**：OpenClaw容器可正确找到`long`模块，Slack扩展不再因传递依赖缺失而崩溃启动。

### [#3558](https://github.com/Vispie-AI/VisPie_backend/pull/3558) fix(ci/amy-codex): drop sudo on git+docker (ubuntu user has perms)
- **日期**：2026-05-19 | **状态**：✅ 已合并
- **问题**：CI 工作流中 sudo 执行 git 命令导致 root 无 SSH 密钥而鉴权失败。
- **修复**：去掉 git fetch/reset 和 docker 命令前的 sudo，与 nanobot 部署流程保持一致。
- **成果**：amy-codex 的 CI 自动部署流水线可正常拉取代码并构建镜像。

### [#3557](https://github.com/Vispie-AI/VisPie_backend/pull/3557) fix(ci/amy-codex): drop sudo on git+docker (ubuntu user has perms)
- **日期**：2026-05-19 | **状态**：🚫 已关闭
- **问题**：CI 工作流中 sudo git 命令因 root 无 SSH 密钥而触发权限拒绝错误。
- **修复**：移除 git 和 docker 命令前的 sudo 前缀（已在 #3558 以干净分支重新提交）。
- **成果**：PR 因历史冲突关闭，修复内容由 #3558 合入主干。

### [#3555](https://github.com/Vispie-AI/VisPie_backend/pull/3555) fix(amy-codex): pipe prompt on stdin + isolate auth volume
- **日期**：2026-05-19 | **状态**：✅ 已合并
- **问题**：多词 prompt 通过命令行参数传入时触发 clap 解析错误，且共享 OAuth 卷存在令牌竞争导致刷新失败。
- **修复**：将 prompt 改为通过 stdin 传入，并为 amy-codex 挂载独立 Docker 卷以隔离认证文件。
- **成果**：amy-codex 可正确接收完整提示词并完成端到端 smoke test。

### [#3554](https://github.com/Vispie-AI/VisPie_backend/pull/3554) fix(amy-codex): pipe prompt on stdin + isolate auth volume
- **日期**：2026-05-19 | **状态**：🚫 已关闭
- **问题**：codex exec 不支持多词 positional 参数，且两个容器共享 OAuth 卷导致令牌刷新竞争。
- **修复**：切换为 stdin 传参并隔离认证卷（已在 #3555 以干净分支重新提交）。
- **成果**：PR 因分支冲突关闭，有效修复已通过 #3555 合入主干。

### [#3550](https://github.com/Vispie-AI/VisPie_backend/pull/3550) fix(amy-codex): drop --ask-for-approval from codex exec args
- **日期**：2026-05-19 | **状态**：✅ 已合并
- **问题**：`--ask-for-approval` 是 codex 根命令参数，误传给 codex exec 导致退出码 2，每次 shadow 调用均失败。
- **修复**：从 codex exec 参数列表中删除该标志及无用环境变量 CODEX_APPROVAL_POLICY。
- **成果**：amy-codex 端到端 smoke test 可正常触发 Codex 模型调用。

### [#3546](https://github.com/Vispie-AI/VisPie_backend/pull/3546) fix(amy-codex): drop --ask-for-approval from codex exec args
- **日期**：2026-05-19 | **状态**：🚫 已关闭
- **问题**：codex exec 不识别 --ask-for-approval 参数，导致所有 shadow 调用在到达模型前即失败。
- **修复**：移除错误标志（已在 #3550 以干净分支重新提交）。
- **成果**：PR 因分支状态关闭，有效修复已在 #3550 合并入主干。
### [#3298](https://github.com/Vispie-AI/VisPie_backend/pull/3298) fix(vio): hide feedback buttons by default for ISV apps (avoids code:200340)
- **日期**：2026-05-14 | **状态**：✅ 已合并
- **问题**：Lark ISV/store app 有独立 Callback Configuration URL slot，未配置时点反馈按钮报 `code:200340` 错误，vio-test 用户每次点都失败。
- **修复**：把 `LARK_FEEDBACK_BUTTONS` 默认值按 `LARK_APP_TYPE` gate —— selfbuild→true、isv→false，运维 ISV 配好回调后可显式 `=true`。
- **成果**：ISV 用户点击不再报错，amy/eva/skin-bots 行为保持原样；9/9 单元测试覆盖各 env 组合。

### [#3288](https://github.com/Vispie-AI/VisPie_backend/pull/3288) fix(cost-report): empty webhook short-circuits with rc=6 (don't None-poison urllib)
- **日期**：2026-05-14 | **状态**：✅ 已合并
- **问题**：PR #3141 把 `DEFAULT_WEBHOOK` 改为 `os.environ.get(...)` 无默认，mitchell 容器未注入 env 导致 None → urllib 报 `unknown url type: 'None'`，日报静默丢失三天。
- **修复**：默认改为空字符串，启动时检测为空立即 rc=6 退出，把静默失败变成响亮失败；保留 #3141 的 secret 清理意图。
- **成果**：cost report 失败可观测可告警，配合 PR #3312 的 CI 注入彻底关闭这条静默丢失通路。

### [#3153](https://github.com/Vispie-AI/VisPie_backend/pull/3153) fix(monitoring): amy-liveness L3 — auto-discover gateway port
- **日期**：2026-05-10 | **状态**：✅ 已合并
- **问题**：amy-liveness.sh L3 探针硬编码 `localhost:3000`，部署切换至 `OPENCLAW_GATEWAY_PORT=18789` 后持续报告 L3 不健康并触发误报告警。
- **修复**：探针运行时从容器环境变量读取端口，缺省回退至 3000，无需重启脚本。
- **成果**：L3 探针恢复返回 200，R1 告警停止误报，监控状态恢复正常。

### [#3137](https://github.com/Vispie-AI/VisPie_backend/pull/3137) fix(vio): Gemini API key runtime-exposure mitigation (URL→header + per-call read)
- **日期**：2026-05-10 | **状态**：✅ 已合并
- **问题**：Gemini API Key 以 `?key=` 参数暴露在请求 URL 中并在模块加载时缓存，密钥泄露后须重启容器才能切换新密钥。
- **修复**：改为每次调用从环境变量读取密钥并通过 `x-goog-api-key` 请求头传递，401/403 快速失败不再重试。
- **成果**：密钥不再出现于日志 URL，轮换后无需重启即可生效，12 项安全单元测试全部通过。

### [#3120](https://github.com/Vispie-AI/VisPie_backend/pull/3120) fix(deploy-vio-tenant): allow nanobot-only tenants (no OpenClaw workspace)
- **日期**：2026-05-09 | **状态**：✅ 已合并
- **问题**：部署脚本强制要求 `workspace/` 目录存在，ISV 直接配置的 nanobot 租户仅有 `workspace-nanobot/`，导致部署以 exit 2 中止。
- **修复**：允许三种合法目录布局，仅当两种工作区均缺失时才报错退出。
- **成果**：ISV nanobot 专属租户可正常部署，vio-test 租户阻塞问题解除。

### [#3119](https://github.com/Vispie-AI/VisPie_backend/pull/3119) fix(nanobot/lark): bypass local mention gate for ISV apps (follow-up to #3117)
- **日期**：2026-05-09 | **状态**：✅ 已合并
- **问题**：nanobot `channel.py` 本地 @mention 校验将 `BOT_OPEN_ID` 与 ISV 容器的 open_id 比对始终为假，群组 webhook 全部被丢弃。
- **修复**：读取 `LARK_APP_TYPE` 环境变量，ISV 模式下跳过本地 mention 校验，依赖 Lark 服务端过滤保障准确性。
- **成果**：ISV 租户群组消息成功触发 Hatchet 任务，机器人可在群组中正常回复，7 项新测试通过。

### [#3117](https://github.com/Vispie-AI/VisPie_backend/pull/3117) fix(vio-gateway): trust Lark scope filter for ISV-app group webhooks
- **日期**：2026-05-09 | **状态**：✅ 已合并
- **问题**：网关将 ISV 群组 @mention 与自身 `larkBotOpenId`（仅属于 SelfBuild 应用）比对，导致 ISV 群消息全部静默丢弃长达 48 小时。
- **修复**：新增 `lib/mention.js` 辅助函数，ISV 跨应用 webhook 直接信任 Lark 服务端范围过滤，跳过本地 open_id 校验。
- **成果**：ISV 群组 @mention 成功转发，8 项新单元测试全部通过，SelfBuild 路径无回归。

### [#3003](https://github.com/Vispie-AI/VisPie_backend/pull/3003) fix(alerter): R1 schema guard — stop false-positive Critical from foreign liveness probes
- **日期**：2026-05-07 | **状态**：✅ 已合并
- **问题**：`cloud-run-health-probe.py` 写入的 `details` JSON 格式与宿主机 liveness 脚本不兼容，R1 规则误将所有 cloud-run 行判定为 `infra_down`。
- **修复**：新增 `_has_host_liveness_schema()` 守卫，R1 仅评估含 `l1_health` 和 `l2_process` 字段的行，其余 schema 默认返回 False。
- **成果**：cloud-run-fastapi 误报 Critical 告警消除，新增 1 项测试，共 67 项通过。

### [#2945](https://github.com/Vispie-AI/VisPie_backend/pull/2945) fix(auto-amy): cost report — detect Lark biz errors, retry on rate-limit
- **日期**：2026-05-06 | **状态**：✅ 已合并
- **问题**：Lark 限流返回 `HTTP 200 + {"code":9499,"msg":"frequency limited..."}`，旧 `post_to_webhook` 只 catch `HTTPError` 误判成功 → 5/4、5/6 cost 报表静默丢失。
- **修复**：新增 `WebhookError(retryable)` 区分瞬时/永久错误，`post_with_retry` 3 次指数退避（0/4/16s ± jitter），业务码非零视为失败；cron 时间错开拥挤的 :00/:30 分钟。
- **成果**：限流自动重试成功，永久错误立即 fail loud；cron-storm 错开后再未观察到 5/6 类静默漏发。

### [#2740](https://github.com/Vispie-AI/VisPie_backend/pull/2740) fix(shadow-judge): align GeminiJudge URL regex with gemini-3-pro-preview
- **日期**：2026-05-01 | **状态**：✅ 已合并
- **问题**：PR #2738 只更新了 modelName 断言，`fair-judge.test.ts:222` 的 URL regex 还 pin 在 `gemini-2.5-flash:generateContent`，Deploy Amy Gateway Router 持续红。
- **修复**：把 L222 regex 改为 `gemini-3-pro-preview:generateContent`。
- **成果**：gateway 62/62 测试通过，CI 恢复绿，可继续 dev → prod 部署。

### [#2739](https://github.com/Vispie-AI/VisPie_backend/pull/2739) fix(auto-amy): DeepSeek cost — cache-hit + active promo pricing
- **日期**：2026-05-01 | **状态**：✅ 已合并
- **问题**：DeepSeek shadow 月报 \$565 是实际账单 10-30 倍 —— 两 bug 叠加：emit 事件丢失 `prompt_cache_hit_tokens` 字段全按 cache-miss 计价；`_DEEPSEEK_PRICING` 用了过期 post-promo 价。
- **修复**：emit_usage_event 读取并 carry cache hit token，pricing table 切换到当前 75% off 促销价（V4-Pro \$0.435 input / \$0.87 output / \$0.003625 cache）。
- **成果**：DeepSeek 月报从 \$565 修正为 ~\$22 真实值；附 `test_pricing_v4_pro_real_world_overestimate_fix` 用 prod 数据做回归 sentinel。

### [#2738](https://github.com/Vispie-AI/VisPie_backend/pull/2738) fix(shadow-judge): align GeminiJudge test assertion with gemini-3-pro-preview
- **日期**：2026-05-01 | **状态**：✅ 已合并
- **问题**：PR #2735 升级 `GEMINI_MODEL` 到 `gemini-3-pro-preview` 但 `fair-judge.test.ts:182` 仍断言 `gemini-2.5-flash`，Gateway Router 部署 fail-closed。
- **修复**：把 L182 断言改为 `'gemini-3-pro-preview'`，无 production-code 改动。
- **成果**：Gateway Router build+test 通过，可触发 amy-gateway-prod 镜像滚动。

### [#2697](https://github.com/Vispie-AI/VisPie_backend/pull/2697) fix(ci): repair jq filter quoting in Deploy Vio Nanobot workflow
- **日期**：2026-04-30 | **状态**：✅ 已合并
- **问题**：jq 引号嵌套错误导致 Vio Nanobot 部署 workflow 自上线起每次均失败。
- **修复**：改用 heredoc 传入 jq 过滤器，规避 bash 词语分割引起的引号提前终止。
- **成果**：部署 workflow 恢复正常，合并后自动补齐了落下的镜像更新。

### [#2692](https://github.com/Vispie-AI/VisPie_backend/pull/2692) fix(amy): bump primary timeout 600s→1500s, Hatchet 15m→30m
- **日期**：2026-04-30 | **状态**：✅ 已合并
- **问题**：Amy 执行多源任务时在 600s 被强制终止，复杂任务无法完成。
- **修复**：asyncio 超时提升至 1500s，Hatchet 执行超时提升至 30m，内外差保持 5 分钟。
- **成果**：Amy 可完整执行复杂多源任务，根因技能发现优化跟进中。

### [#2690](https://github.com/Vispie-AI/VisPie_backend/pull/2690) fix(alert-card): action items use Vio host paths for Vio agents
- **日期**：2026-04-30 | **状态**：✅ 已合并
- **问题**：Vio 租户告警操作指引硬编码了 Amy 的主机路径，误导值班人员 SSH 至错误主机。
- **修复**：根据 agent 前缀动态推导容器名、主机标签和日志路径，消除硬编码。
- **成果**：Vio 告警操作指引指向正确主机，新增 4 个回归测试。

### [#2671](https://github.com/Vispie-AI/VisPie_backend/pull/2671) fix(monitoring): nanobot L2 pattern + de-Amyfy alert card title
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：L2 进程检查未匹配 vio-*-nanobot 容器导致健康容器误报 Critical，且告警卡片标题硬编码 "Amy Alert" 无视实际 agent。
- **修复**：扩展 L2 grep 模式以识别 python.*nanobot_server，并将告警卡片中的 "Amy" 替换为实际 agent 名称。
- **成果**：nanobot 容器健康时不再触发误报，告警卡片准确显示受影响的 agent 名称。

### [#2668](https://github.com/Vispie-AI/VisPie_backend/pull/2668) fix(amy): synthesize reasoning_content for seeded assistant turns (3rd attempt)
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：DeepSeek thinking 模式要求每条历史 assistant 消息携带非空 reasoning_content，种子中 Bedrock 的空值导致 iter 1 立即返回 4xx。
- **修复**：在种子边界为 Bedrock 助手消息合成占位 reasoning_content，同时剥离 thinking_blocks。
- **成果**：DeepSeek shadow 有种子时不再触发 4xx，回复类场景（"撤回/不对"）恢复正常响应。

### [#2667](https://github.com/Vispie-AI/VisPie_backend/pull/2667) fix(amy): synthesize reasoning_content for seeded assistant turns (3rd attempt)
- **日期**：2026-04-29 | **状态**：🚫 已关闭
- **问题**：PR #2658 和 #2662 修复方向相反，生产日志证明任意种子均触发 iter 1 即时 4xx，根本原因仍未解决。
- **修复**：在种子边界合成 reasoning_content 占位符（本 PR 与 master 有冲突，由 rebase 版本 #2668 取代）。
- **成果**：本 PR 已关闭，核心修复思路通过无冲突的 #2668 落地。

### [#2662](https://github.com/Vispie-AI/VisPie_backend/pull/2662) fix(amy): strip Bedrock thinking artifacts at shadow seed boundary
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：PR #2658 错误地在 provider 层剥除 reasoning_content，导致 DeepSeek 自身 thinking 链路断裂，相同错误在生产复现。
- **修复**：还原 provider 层修改，改在种子边界精准剥除 Bedrock 注入的 reasoning_content 和 thinking_blocks。
- **成果**：种子边界处理更精准，不影响 DeepSeek 正常 thinking 轮次，测试覆盖 22 个用例。

### [#2658](https://github.com/Vispie-AI/VisPie_backend/pull/2658) fix(lark-isv): correct app_ticket schema (V1 event_callback wrapper)
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：vio-isv-lark PR1+PR3 都把 `app_ticket` 当作 header.type 顶层事件解析，但 Lark Open Platform 实际发的是 V1 schema `{type:"event_callback", event:{type:"app_ticket", app_id, app_ticket}}`，真实推送静默丢弃。
- **修复**：在 gateway parseLarkWebhook + nanobot `/webhook` handler 用 `event.type || header.event_type || body.type` 衍生 `_event_type`，同时覆盖 V1 与未来 schema；更新测试 fixtures。
- **成果**：真实 Lark app_ticket 推送可被识别，gateway 9/9 + nanobot 18/19 测试通过。

### [#2656](https://github.com/Vispie-AI/VisPie_backend/pull/2656) fix(ci): recursive S3 sync for vio-gateway deploy (P0)
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：`vizbot-deploy-vio-gateway.yml` 用 `for f in .../*.js` flat glob 上传 S3，PR2 新增的 `lib/proxy.js` 子目录被静默跳过 → 容器 `ERR_MODULE_NOT_FOUND` 进入 crash loop，14 OpenClaw 租户 + manus-nanobot 全断 webhook。
- **修复**：换成 `aws s3 sync` 递归同步整个 gateway 目录（排除 test/、node_modules/），未来子目录零配置覆盖。
- **成果**：vio-gateway 恢复健康，所有租户 Lark webhook 通路恢复；约 10min 下线。

### [#2636](https://github.com/Vispie-AI/VisPie_backend/pull/2636) fix(amy): seed DeepSeek shadow with primary's session history
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：DeepSeek shadow 以全新会话运行，导致回复式对话缺少上下文，答复"没有之前的上下文"。
- **修复**：为 DeepSeek shadow 注入主模型的历史会话记录，使其具备上下文感知能力。
- **成果**：shadow 回复质量与主模型对齐，多轮对话连贯性显著提升。

### [#2598](https://github.com/Vispie-AI/VisPie_backend/pull/2598) fix(amy): align DeepSeek shadow budget with primary Opus
- **日期**：2026-04-28 | **状态**：✅ 已合并
- **问题**：DeepSeek 影子模型超时/迭代上限远低于主模型 Opus，长问题在影子侧提前终止，A/B 对比数据失真。
- **修复**：将影子模型四项限制（超时/迭代/上下文等）对齐至与主模型 Opus 相同量级。
- **成果**：A/B 对比面板在长复杂问题场景下可正常完成 DeepSeek 侧的完整推理。

### [#2591](https://github.com/Vispie-AI/VisPie_backend/pull/2591) hotfix(env): drop PR_NOTIFY_TITLE — unblocks deploy-ec2
- **日期**：2026-04-28 | **状态**：✅ 已合并
- **问题**：`PR_NOTIFY_TITLE` 环境变量值含空格，`deploy-ec2` CI 步骤解析失败，#2587 后所有主分支部署中断。
- **修复**：删除 `PR_NOTIFY_TITLE` 环境变量，解除对 `deploy-ec2` 工作流的阻塞。
- **成果**：主分支 EC2 自动部署恢复正常，CI 流水线不再因含空格的环境变量报错。

### [#2524](https://github.com/Vispie-AI/VisPie_backend/pull/2524) fix(amy): v3 — explicit shadow tool deny-list (config gates bypassed in prod)
- **日期**：2026-04-26 | **状态**：✅ 已合并
- **问题**：DeepSeek shadow v2 的配置层禁用在生产中被绕过，shadow agent 实际调用了 shell 命令，存在双写风险。
- **修复**：新增 `_SHADOW_BLOCKED_TOOLS` 常量，在注册默认工具后立即 unregister exec/message/spawn。
- **成果**：89 个测试通过，pinning 测试确保危险工具不会被意外恢复到 shadow agent。

### [#2506](https://github.com/Vispie-AI/VisPie_backend/pull/2506) fix(auto-amy): switch weekly cost card to purple
- **日期**：2026-04-26 | **状态**：✅ 已合并
- **问题**：weekly cost 卡片用蓝色与 daily 的靛蓝色辨识度低，用户希望在 Lark group 一眼区分三种节奏。
- **修复**：`REPORT_TYPE_DEFAULTS["weekly"]["template"]` 改为 purple，同步更新 README 配色表与对应测试 `test_template_purple`。
- **成果**：daily 靛/weekly 紫/monthly 绿三档颜色清晰可分；41/41 测试通过；立即热修 prod `/opt/amy/scripts` 让用户当天看到效果。

### [#2396](https://github.com/Vispie-AI/VisPie_backend/pull/2396) fix(vio-liveness): match plain 'node index.js' for vio-gateway L2 check
- **日期**：2026-04-23 | **状态**：✅ 已合并
- **问题**：L2 进程存活检测使用错误的 grep 关键词，无法匹配实际进程命令。
- **修复**：将 L2 检测条件改为匹配 `node index.js`，与实际进程命令保持一致。
- **成果**：vio-gateway 存活监控准确率恢复正常，误报问题消除。

### [#2376](https://github.com/Vispie-AI/VisPie_backend/pull/2376) fix(auto-amy): apply 1.1x US inference-profile multiplier
- **日期**：2026-04-22 | **状态**：✅ 已合并
- **问题**：AWS Bedrock实际费率比Anthropic直连高约10%，但费用追踪未作修正。
- **修复**：在美区推理配置文件费用计算中统一加入1.1倍乘数系数。
- **成果**：成本追踪数据与实际AWS账单对齐，提升计费准确性。

### [#2356](https://github.com/Vispie-AI/VisPie_backend/pull/2356) fix(auto-amy): correct Bedrock pricing — Opus was 3x too high
- **日期**：2026-04-21 | **状态**：✅ 已合并
- **问题**：usage.py 中 Bedrock 定价表沿用 Claude-3 旧费率，导致每日报告 Opus 成本虚高约 3 倍。
- **修复**：按 2026-04-21 AWS Bedrock 官方定价更新 `_BEDROCK_PRICING` 中各型号费率。
- **成果**：每日 API 成本报告数据准确，不再虚报使用费用。

### [#2353](https://github.com/Vispie-AI/VisPie_backend/pull/2353) fix(auto-amy): hook streaming path + cache-aware pricing
- **日期**：2026-04-21 | **状态**：✅ 已合并
- **问题**：#2351 上线后生产环境仍产生 0 条 usage_events，钩子挂载点错误且未区分缓存与非缓存价格。
- **修复**：将 UsageMeter 挂入 `chat_stream_with_retry()` 流式路径，并按输入/缓存命中分段计价。
- **成果**：Mitchell 生产环境 LLM 调用被正确记录，成本追踪管道正常运行。

### [#2352](https://github.com/Vispie-AI/VisPie_backend/pull/2352) fix(auto-amy): hook streaming path + cache-aware pricing
- **日期**：2026-04-21 | **状态**：🚫 已关闭
- **问题**：#2351 上线后生产环境未记录任何 usage 事件，钩子挂载点和缓存计价均有误。
- **修复**：尝试修复流式路径挂载与缓存感知定价，后被 #2353 替代并关闭。
- **成果**：此 PR 已关闭，相关修复由 #2353 最终落地。

### [#2350](https://github.com/Vispie-AI/VisPie_backend/pull/2350) fix(deploy): poll FastAPI healthcheck instead of racing 15s sleep
- **日期**：2026-04-21 | **状态**：✅ 已合并
- **问题**：统一部署流程 FastAPI 验证步骤与 --force-recreate 存在竞态条件，近期 16 次中 11 次失败。
- **修复**：将硬编码的 15s sleep 改为轮询 FastAPI /health 端点直到服务就绪。
- **成果**：消除部署竞态条件，Unified Deployment CI 稳定通过。

### [#2282](https://github.com/Vispie-AI/VisPie_backend/pull/2282) fix(daily-report): Lark send_lark_card 在 HTTP 4xx 时重试一次
- **日期**：2026-04-20 | **状态**：🚫 已关闭（未合并）
- **问题**：2026-04-19 和 2026-04-20 连续两天定时日报在 01:00 UTC 发送失败，Lark POST 返回 HTTP 400，卡片未送达。
- **根因**：`send_lark_card` 无重试机制；Lark 偶发瞬时 4xx（内容正确，10 分钟后重发即成功）直接导致当天日报丢失。
- **修复**：仅对 HTTP 4xx 添加一次 30 秒后重试（4xx = Lark 未处理消息，重试安全）；5xx / 超时 / 连接错误维持不重试（避免重复发卡风险）。
- **成果**：最小化改动，消除瞬时 4xx 导致日报丢失的场景；PR 关闭未合并，待后续决策。

### [#2228](https://github.com/Vispie-AI/VisPie_backend/pull/2228) fix(monitoring): liveness probe_type 缺失 + L2 进程检测修复
- **日期**：2026-04-17 | **状态**：✅ 已合并
- **问题**：`ProbeResultCreate.probe_type` 的 `Literal` 未包含 `"liveness"`，导致所有 liveness 行 POST 均被 Pydantic 以 422 拒绝，无数据入库；L2 check 使用 `pgrep` 但 amy-prod 容器内无此工具，静默失败。
- **根因**：模型层 Literal 定义遗漏新枚举值；依赖容器内工具而非宿主 `/proc`。
- **修复**：在 `models.py` 的 `VALID_PROBE_TYPES` 和 Literal 中补充 `"liveness"`；L2 改为宿主侧 `docker top amy-prod | grep openclaw-gateway`，无需容器内任何工具。
- **成果**：liveness 探针数据正常入库，L2 进程检测 100% 可靠。

### [#2225](https://github.com/Vispie-AI/VisPie_backend/pull/2225) fix(vizzy-lark): 折叠面板内标题与表格渲染修复
- **日期**：2026-04-17 | **状态**：✅ 已合并
- **问题**：Shadow / Activity / Reasoning 折叠面板中 `####` 和 `| col |` 显示为原始 Markdown 文本，不可读。
- **根因**：飞书 `markdown` 标签不支持 ATX 标题和管道表格；`table` 组件无法嵌套在折叠面板内（官方文档限制）。
- **修复**：新增 `sanitizePanelMarkdown()`，将标题转为 `**bold**`，表格转为带标签的 bullet rows，代码块内容受保护不被转换。接入 `buildCollapsiblePanel` 和 `buildShadowPanel` 两处调用点。
- **成果**：13 个单元测试全通过；折叠面板内容可读性大幅提升。

### [#2224](https://github.com/Vispie-AI/VisPie_backend/pull/2224) fix(nanobot/feishu): 最终流式卡片中表格与标题渲染修复
- **日期**：2026-04-17 | **状态**：✅ 已合并
- **问题**：nanobot Feishu 频道流式回复结束时，通过 `markdown` 元素展示最终内容，导致管道表格和 `#` 标题以原始字符显示。
- **根因**：`_stream_end` 路径直接写入 CardKit `markdown` 标签，未经表格/标题解析。
- **修复**：`_stream_end` 时删除流式卡片，重发为调用现有 `_build_card_elements` / `_split_elements_by_table_limit` 构建的 `interactive` 卡片，与 OpenClaw Done-card 路径一致。顺带清理了不再使用的 `_close_streaming_mode_sync`。
- **成果**：nanobot 最终回复卡片渲染效果与 amy-prod/eva-prod 一致。

### [#2176](https://github.com/Vispie-AI/VisPie_backend/pull/2176) fix(migration): 修正 error_reason 迁移的 down_revision
- **日期**：2026-04-16 | **状态**：✅ 已合并
- **问题**：迁移文件 `down_revision` 使用了文件名而非真实 revision ID，Alembic 无法解析；另一迁移并行落地导致 head 变更。
- **根因**：迁移链指针错误，无法升级数据库。
- **修复**：将 `down_revision` 改为实际当前 DB head `"56c43216fc2a"`，形成线性链：`56c43216fc2a` → `20260416_1400`。
- **成果**：数据库迁移链恢复正常，无多头分叉。

### [#2175](https://github.com/Vispie-AI/VisPie_backend/pull/2175) fix(shadow): error/cancel 路径通知 OpenClaw + 延长 cardCache TTL
- **日期**：2026-04-16 | **状态**：✅ 已合并
- **问题**：shadow nanobot 出错或被取消时，`/shadow-done` 回调从未发送，OpenClaw 卡片永久卡在 `shadow=processing`；Opus shadow 运行常需 5-10 分钟，旧 5 分钟 TTL 导致 cardCache 过期死锁。
- **根因**：`/shadow-done` 仅在成功路径调用；TTL 设计未考虑 Opus 模型耗时。
- **修复**：提取 `_post_shadow_done()` helper，在成功/取消/错误三条路径均调用；`shadow-judge.ts` cardCache TTL 从 5 分钟延长至 15 分钟。
- **成果**：所有路径下 shadow 面板均能正确更新，消除永久卡死问题。

### [#2143](https://github.com/Vispie-AI/VisPie_backend/pull/2143) fix(shadow): 队列排空时跨消息保留 trace_id 用于 shadow-done fan-out
- **日期**：2026-04-15 | **状态**：✅ 已合并
- **问题**：Amy nanobot 并发处理时，后续 shadow 请求入队时未携带原始 `x-trace-id`，队列排空后生成新 UUID，`/shadow-done/<trace_id>` 回调指向未知 trace，所有合并消息的卡片永远卡在 `shadow=processing`。
- **根因**：`QueuedMessage` 未持久化 trace_id；`_drain_pending` 未对多个原始 trace 进行 fan-out。
- **修复**：`QueuedMessage` 增加 `trace_id` + `is_shadow` 字段；`_drain_pending` 收集所有排队消息的 trace 到 `MessageInput.source_trace_ids`；shadow-done POST fan-out 到每个原始 trace。
- **成果**：多消息并发场景下所有 shadow 面板均能正常解锁。

### [#2140](https://github.com/Vispie-AI/VisPie_backend/pull/2140) fix(shadow): shadow 回复展示上限 1500 → 4000 字符
- **日期**：2026-04-15 | **状态**：✅ 已合并
- **问题**：shadow 面板内容在 1500 字符处被截断，用户明显感知到回复不完整。
- **根因**：`shadow-judge.ts` 中 `slice(0, 1500)` 硬编码，与主回复无上限的不对称截断。
- **修复**：`slice(0, 1500)` → `slice(0, 4000)`，覆盖典型 Claude 输出，仍远低于飞书卡片 ~30KB 限制。
- **成果**：shadow 面板完整展示，用户体验显著改善。

### [#2024](https://github.com/Vispie-AI/VisPie_backend/pull/2024) fix(vizzy-lark): elapsed_sec 计时对齐，确保 shadow A/B 比较公平
- **日期**：2026-04-11 | **状态**：✅ 已合并
- **问题**：OpenClaw 从模型首次输出计时（不含 session 加载/prompt 组装），nanobot 从 handler 入口计时，导致 shadow 在 A/B judge 中始终显得更慢。
- **修复**：OpenClaw 改为从 `routeMessage()` 入口 (`routeStartTime`) 开始计时，与 nanobot 的 `start_time` 作用域一致。
- **成果**：A/B 性能对比数据更客观准确。

### [#2023](https://github.com/Vispie-AI/VisPie_backend/pull/2023) fix(nanobot): 对齐 context window 和 max output tokens 与 OpenClaw
- **日期**：2026-04-11 | **状态**：✅ 已合并
- **问题**：nanobot CONTEXT_WINDOW 618K（OpenClaw 200K）、max_tokens 64K（OpenClaw 16384），导致 shadow 在 A/B 中 TTFT 多 5-10s、生成时间多 1-5s。
- **修复**：CONTEXT_WINDOW 618K → 200K，max_tokens 64K → 16,384。
- **成果**：消除 A/B 比较中最大的两项系统性偏差。

### [#2017](https://github.com/Vispie-AI/VisPie_backend/pull/2017) fix(nanobot): feedback 使用 env var bot_name，修复旧卡片数据残留
- **日期**：2026-04-11 | **状态**：✅ 已合并
- **问题**：旧飞书卡片 action payload 中 `bot_name="nanobot"` 固化，点击 feedback 时代码优先读取 payload 中的旧值，导致仍记录为 `nanobot`。
- **修复**：`handle_card_action` 中移除 `value.get("bot_name")` fallback，完全依赖 env var（`BOT_NAME` → `AGENT_NAME`）。
- **成果**：feedback 记录 bot_name 完全准确，旧卡片不再污染数据。

### [#1969](https://github.com/Vispie-AI/VisPie_backend/pull/1969) fix(nanobot): feedback 记录使用 AGENT_NAME 作为 bot_name fallback
- **日期**：2026-04-10 | **状态**：✅ 已合并
- **问题**：所有 fleet bot 的 `agent_feedback` 记录 `bot_name` 均为 `"nanobot"`，无法区分具体 agent（george-ai、zane-ai 等）。
- **根因**：docker-compose 只设置 `AGENT_NAME` 未设 `BOT_NAME`，代码回退到硬编码字符串 `"nanobot"`。
- **修复**：`os.environ.get("BOT_NAME") or os.environ.get("AGENT_NAME", "nanobot")`，无需改动 docker-compose。
- **成果**：feedback 数据中 agent 归因准确，支持后续分析。

---

## 二、新功能开发（feat:）

### [#20873](https://github.com/Vispie-AI/VisPie_backend/pull/20873) feat(admin): show which accounts each Lark Agent uses on the quota pool page
- **日期**：2026-12-31 | **状态**：✅ 已合并
- **问题**：管理员无法在配额池页面直观看到每个 Lark Agent 使用了哪些账号。
- **修复**：在配额池页面新增账号归属展示，列出每个 Agent 对应的账号列表。
- **成果**：管理员可清晰了解 Agent 与账号的绑定关系，便于配额管理和问题排查。

### [#20706](https://github.com/Vispie-AI/VisPie_backend/pull/20706) feat(taplot-admin): add the GCP 费用 V2 tab, read live from the bill
- **日期**：2026-12-31 | **状态**：✅ 已合并
- **问题**：管理后台缺少实时 GCP 费用查看入口，团队需手动查询账单。
- **修复**：新增 GCP 费用 V2 标签页，实时读取账单数据并展示在管理界面。
- **成果**：团队可在后台直接查看 GCP 实时费用，提升成本监控效率。

### [#20643](https://github.com/Vispie-AI/VisPie_backend/pull/20643) feat(studio): enable production panels in Zuocan Ying Studio with workspace billing
- **日期**：2026-12-30 | **状态**：✅ 已合并
- **问题**：Zuocan Ying Studio 的生产环境面板未启用，工作区计费功能缺失。
- **修复**：为该 Studio 开启生产面板并接入工作区计费逻辑。
- **成果**：Studio 生产环境功能完整上线，计费流程正常运转。

### [#19533](https://github.com/Vispie-AI/VisPie_backend/pull/19533) feat(breakdown): lower similar-story reference threshold from 50% to 40%
- **日期**：2026-12-25 | **状态**：✅ 已合并
- **问题**：相似剧本引用阈值为 50%，导致 40–49% 相似度的跨家族验证引用未被纳入 breakdown/mapping 页面展示。
- **修复**：将 SIM_LINK、SIM_RECHECK 和 SIMILAR_LINK 三个阈值从 50 下调至 40，并同步更新 UI 文案和单元测试。
- **成果**：breakdown/mapping 页面现纳入 40–79% 相似度的跨家族验证引用，Python 32 个测试通过，Go vet 及测试均正常。

### [#19407](https://github.com/Vispie-AI/VisPie_backend/pull/19407) feat(taplot-quota): say in the alert who is hit, why and what to do
- **日期**：2026-12-25 | **状态**：✅ 已合并
- **问题**：号池报警内容不清晰，同一件事重复发多条，且不说明影响谁、原因是什么、应该怎么处理。
- **修复**：改为最多五行大白话报警，包含事件、受影响对象、原因、建议操作和开始时间，同一事件只发一条，恢复时补发一行通知。
- **成果**：报警去向改为直接私聊 Zuocan，可读性大幅提升，噪音明显减少。
### [#19067](https://github.com/Vispie-AI/VisPie_backend/pull/19067) feat(taplot-quota): alarm on failing lender calls and stop lending used-up accounts
- **日期**：2026-12-24 | **状态**：✅ 已合并
- **问题**：出借程序占Claude借号约51%流量，借号大量失败时无报警，用完额度的账号也会继续被借出。
- **修复**：每次借号后写日志，health.sh每分钟统计失败率并按现有门槛触发报警；用完额度的账号恢复前不再参与借号。
- **成果**：出借程序故障可及时发现并报警，同时避免将已耗尽额度的账号借出给用户。

### [#19059](https://github.com/Vispie-AI/VisPie_backend/pull/19059) feat(admin): add the quota pool page beside Agent Gateway
- **日期**：2026-12-24 | **状态**：✅ 已合并
- **问题**：要了解号池借号状态、使用情况和机器健康，需在多个页面手动拼凑数据，效率低。
- **修复**：在后台侧边栏Agent Gateway下新增"Quota pool"页，分总览、号、使用、快慢、机器五个标签，每分钟自动刷新。
- **成果**：运营可在一个页面直接看到号池当前是否可用及需要处理的问题，仅只读不影响现有功能。
### [#19014](https://github.com/Vispie-AI/VisPie_backend/pull/19014) feat(taplot-quota): run release 11191 and the lender as on taplot-batch
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：主干仓库号池独立机器设置过旧，按旧配置重建会导致出借程序无法启动且内存不足。
- **修复**：将 12-23 线上正在运行的机器规格（64 GB）和版本号（11191）补入仓库配置。
- **成果**：仓库配置与线上一致，重建机器可直接使用，不再依赖人工记录。

### [#18838](https://github.com/Vispie-AI/VisPie_backend/pull/18838) feat(quota-pool): keep the batch workspace's borrowing unchanged when the pool moves
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：原切换方案让批量工作区像外部用户借号，会丢失 Yohan 网关通道并无法使用 Kimi/MiniMax。
- **修复**：批量工作区将模型请求整体转发给号池新机器，由新机器按原规则挑号和调度。
- **成果**：号池搬家后批量工作区借号行为不变，可用模型和通道全部保留，默认不影响线上。

### [#18837](https://github.com/Vispie-AI/VisPie_backend/pull/18837) feat(quota-vm): switch the shared pool's two entrances between machines
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：入口切换工具仅存于个人电脑，存在与他人发布冲突、退回顺序出错等多处风险。
- **修复**：将切换脚本入仓，默认只显示计划，加 --apply 才执行，切前核对版本和并发发布状态。
- **成果**：切换可由任何人安全运行，未满足条件时拒绝执行，流量不会误切。

### [#18808](https://github.com/Vispie-AI/VisPie_backend/pull/18808) feat(super-zane): let the pool patrol follow the shared pool to taplot-quota
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：Zane 号池巡检写死登录旧机器，号池搬家后读到过期数据，席位掉线无人知晓。
- **修复**：新增配置项让巡检指向新机器，说明 Zane 和 Yohan 切换时各自需要的操作步骤。
- **成果**：一次配置修改即可让巡检跟随号池迁移，掉线告警持续有效。

### [#18797](https://github.com/Vispie-AI/VisPie_backend/pull/18797) feat(personal-accounts): renew the same Claude account in place
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：失效的 Claude 账号重新登录后会生成新记录和新编号，借号名单需手动更新。
- **修复**：登录前先查询账号身份，本人名下已有同名号则原地替换旧登录，编号和首次时间不变。
- **成果**：同一账号多次续登只保留一条记录，编号稳定，借号名单无需维护。

### [#18796](https://github.com/Vispie-AI/VisPie_backend/pull/18796) feat(taplot-quota): let the batch workspace borrow from the pool machine
- **日期**：2026-12-23 | **状态**：🔀 待合并
- **问题**：号池搬到独立机器后，批量工作区本机将没有 Claude/Gemini 登录可用。
- **修复**：提供开关脚本 batch-borrow.mjs，on 时让批量工作区通过入口向号池新机器借号。
- **成果**：合并不改线上，切换时手动运行脚本即可平滑过渡，风险可控。

### [#18795](https://github.com/Vispie-AI/VisPie_backend/pull/18795) feat(taplot-quota): alert when the quota VM, its containers or its data disk fail
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：号池新机器停机、容器挂掉、磁盘满或无可用号时无任何告警通知。
- **修复**：机器每分钟自查，连续约 5 分钟异常则由 Zuocan AI 在飞书群 @ Zuocan，恢复后再通知。
- **成果**：四类故障场景均有告警，12-23 已在线上启用，合并只补齐代码和登记。

### [#18787](https://github.com/Vispie-AI/VisPie_backend/pull/18787) feat(quota-pool): handover script between taplot-batch and taplot-quota
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：号池搬家全靠人工记步骤，遗漏停止旧容器会导致双机同时续登从而掉号。
- **修复**：提供迁移和回退脚本，先隐藏登录文件再交接，支持中断后重复运行和 undo 退回。
- **成果**：搬家流程可重复执行，断网或中断均可安全撤销，显著降低人工失误风险。

### [#18772](https://github.com/Vispie-AI/VisPie_backend/pull/18772) feat(taplot-gate): switch where the batch workspace's shared accounts live
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：号池搬到新机器后入口只会把借号和加号请求送到旧机器，半切换会导致账号存错位置。
- **修复**：为入口新增三档开关（旧机器/暂停/新机器），借号和加号请求一起切换。
- **成果**：合并后线上默认不变，切换时一条命令同步拨流量，不会出现账号分裂。

### [#18771](https://github.com/Vispie-AI/VisPie_backend/pull/18771) feat(taplot-quota-vm): a machine of its own for the shared account pool
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：号池与批量工作区同进程，工作区重启则所有借号中断，12-17 曾断约 6.5 小时。
- **修复**：为号池准备独立机器 taplot-quota，账号存于独立数据盘，镜像和版本写死不自动更新。
- **成果**：号池与批量工作区解耦，重建机器不丢账号，合并时机器为空不影响线上。

### [#18765](https://github.com/Vispie-AI/VisPie_backend/pull/18765) feat(devbox): send the Admin CI cost chart through Zuocan AI after approval
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：现有云主机不能直接读取费用快照，Admin CI 成本图无法每日自动推送到群。
- **修复**：新增只返回 CI 日报的只读入口，复用已有机器凭证，不开放 BigQuery 或存储桶。
- **成果**：Zuocan AI 可在每天北京时间 07:00 向指定群推送 CI 日成本图，合并只发布入口，定时器需单独启用。

### [#18520](https://github.com/Vispie-AI/VisPie_backend/pull/18520) feat(admin): set the CI cost tips' sums off in colour
- **日期**：2026-12-22 | **状态**：✅ 已合并
- **问题**：CI 成本页面悬浮提示中，汇总行与明细行外观相同，难以区分三类费用。
- **修复**：为付给 GitHub、GCP 机器费用和总计三个汇总行分别添加蓝/黄/绿色背景色带。
- **成果**：管理员可快速辨认各类汇总数据，CI 成本报表可读性显著提升。
### [#18401](https://github.com/Vispie-AI/VisPie_backend/pull/18401) feat(breakdown): similar-story links from 50% with high-similarity vs framework-reference tiers
- **日期**：2026-12-21 | **状态**：✅ 已合并
- **问题**：相似剧情 tile 因晋江书卡与英文竖屏短剧配对中无非改编对达到 80% 阈值（最高 64%），导致 tile 显示全为 0。
- **修复**：将相似剧情链接起始阈值降至 50%，并按"高度相似（≥80%）"和"框架参考（50–79%）"两级分层展示。
- **成果**：相似剧情 tile 不再全为 0，低相似度结果也能分层呈现，便于运营参考与决策。

### [#18385](https://github.com/Vispie-AI/VisPie_backend/pull/18385) feat(breakdown): expand drama-novel mapping recall, Chinese similarity notes, and UI display
- **日期**：2026-12-21 | **状态**：✅ 已合并
- **问题**：小说与短剧映射管道召回率低，相似度说明仅有英文，且 /breakdown/mapping 控制台页面 UI 展示不完整。
- **修复**：扩展 novel_drama_recall.py 支持 book_card_breakdown 全书卡并行召回，新增中文结构化相似度解释，更新控制台页面展示逻辑。
- **成果**：映射召回覆盖率提升，运营可在控制台直接查看中文相似度分析，UI 展示更全面完整。

### [#18367](https://github.com/Vispie-AI/VisPie_backend/pull/18367) feat(admin): CI cost page (GitHub bill + GCP CI machines, per workflow)
- **日期**：2026-12-21 | **状态**：✅ 已合并
- **问题**：管理后台缺少 CI 成本可视化页面，GitHub 和 GCP CI 机器费用无法统一追踪，团队难以管控每日成本。
- **修复**：在 Admin 新增 /costs/ci 页面，按 runner 类型统计每日 GitHub 费用（含 $100/天预算线）及 GCP CI 机器实际账单，支持按工作流维度拆解。
- **成果**：团队可实时监控 CI 成本并按工作流拆解费用，便于识别高消耗流水线并做出优化决策。
### [#18122](https://github.com/Vispie-AI/VisPie_backend/pull/18122) feat(quota): 分离 Taplot Batch 与共享号池部署，保护两侧额度并支持回滚
- **日期**：2026-12-18 | **状态**：🔀 待合并
- **问题**：Taplot Batch 与共享号池共用同一入口，工作区升级导致 403 时多名同事同时无法借号。
- **修复**：为 Batch 和 SuperAgent 增加可分机部署的独立号池，三族模型分别保留并发和调用次数限额。
- **成果**：Batch 发布或重启不再要求共享 Worker 同步升级，故障时支持保留磁盘并回滚到原路径。

### [#18099](https://github.com/Vispie-AI/VisPie_backend/pull/18099) feat(taplot-admin): show per-check evidence for VMOS playback
- **日期**：2026-12-18 | **状态**：✅ 已合并
- **问题**：VMOS 云手机质检结果需从英文字段中自行推断，无法直观看到每项检查依据和实测值。
- **修复**：在质检详情页逐项展示首帧时间、黑白屏、画面变化、播放卡死、点击响应和异常，含实测值与文字状态。
- **成果**：从列表或节点详情均可查看同一份六项清单，重跑不继承旧数据，不影响审核判断和发布流程。

### [#17404](https://github.com/Vispie-AI/VisPie_backend/pull/17404) feat(taplot-admin): redesign Quality › Model eval workbench UI & stop-loss fast-close flow
- **日期**：2026-12-13 | **状态**：✅ 已合并
- **问题**：评测控制台布局凌乱、止损流程缺失，评审员须多次切换页面完成视频对比与打分，整体效率低。
- **修复**：重新设计为双标签控制台与四列宽表，新增"止损快速结案"功能，左侧 9:16 双栏同步视频、右侧触感评分药丸，盲评期间折叠 AI 筛查信息防止锚定偏差。
- **成果**：`go test -race` 全量通过，本地 1440×980 预览确认五种状态均正常，止损结案可自动跳过人工打分。
### [#17355](https://github.com/Vispie-AI/VisPie_backend/pull/17355) feat(taplot-admin): new-model auto-discovery queue (P2), I2V lock-face / 1-min launch & L0+L1 auto-screening (P0)
- **日期**：2026-12-12 | **状态**：✅ 已合并
- **问题**：新模型发现依赖开发者个人 devbox，P0 自动筛选缺失，I2V 评测入口不完整。
- **修复**：将新模型自动发现迁入 taplot-admin（每 12h 自动刷新，扫描三个上游源），并实现 L0+L1 自动筛查及 I2V 锁脸一分钟发起。
- **成果**：新模型监控和预筛选完全在 admin 侧闭环，P0 自动过滤大幅减少人工评审量。

### [#17353](https://github.com/Vispie-AI/VisPie_backend/pull/17353) feat(taplot-admin): one-click data-gateway launch & status sync for Quality › Model eval
- **日期**：2026-12-12 | **状态**：✅ 已合并
- **问题**：Taplot-admin 质量模型评测页缺乏自动发起数据网关任务的入口，需手动操作。
- **修复**：新增一键发起（POST /qa/model-eval/launch）和状态同步（POST /qa/model-eval/sync）接口，复用现有 agent_media 通道并支持预算硬上限约束。
- **成果**：管理员可在评测页直接对多模型并发下发任务，盲测评分完全自动化。
### [#17338](https://github.com/Vispie-AI/VisPie_backend/pull/17338) feat(admin-qa): integrate blind media model evaluation console and model-auto-eval sync
- **日期**：2026-12-11 | **状态**：✅ 已合并
- **问题**：admin.taplot.ai 缺少媒体模型盲评可视化控制台，George 的 model-auto-eval 自动化评估流程结果无法便捷人工审核。
- **修复**：在 admin.taplot.ai「Quality › Model eval」路径下集成盲评控制台（/qa/model-eval），对接 model-auto-eval 管道并支持 1 分钟快速脚本盲评工作流。
- **成果**：模型评估与人工盲审流程打通，管理员可在统一界面查看和操作媒体模型评估结果。

### [#17233](https://github.com/Vispie-AI/VisPie_backend/pull/17233) feat(infra-amy): switch SUPERAGENT_INBOX_MODE from shadow to on
- **日期**：2026-12-11 | **状态**：✅ 已合并
- **问题**：Infra Amy SuperAgent 长期处于 shadow 观察模式，未正式接管 Inbox 处理工作，实际消息仍由旧系统处理。
- **修复**：完成 24 小时 shadow 稳定验证（在线 23.9h、0 卡死、10 项健康全绿）后，将 SUPERAGENT_INBOX_MODE 从 shadow 切换为 on。
- **成果**：Infra Amy SuperAgent 正式上线，开始独立接管实际 Inbox 任务处理。

### [#17228](https://github.com/Vispie-AI/VisPie_backend/pull/17228) feat(infra-amy): add ended-ticket worktree reclaim, intra-pool Sonnet fallback, and outbox/channel health alerts
- **日期**：2026-12-11 | **状态**：✅ 已合并
- **问题**：Infra Amy SuperAgent 切换上线前存在已结束工单 worktree 未回收、单池无模型兜底、outbox/channel 健康无告警三项核心缺口。
- **修复**：新增白名单校验的 worktree 自动回收、池内 Sonnet 模型兜底，以及 outbox 与 channel 健康状态告警机制。
- **成果**：三项基础设施缺口补齐，系统可靠性和可观测性显著提升，为正式上线提供保障。

### [#17184](https://github.com/Vispie-AI/VisPie_backend/pull/17184) feat(superagent): port Yohan stall-watch, OOMPolicy=continue, and systemd timer jitter
- **日期**：2026-12-10 | **状态**：✅ 已合并
- **问题**：公司 SuperAgent 底座缺少 Yohan VPS 中的卡顿自动监控、OOM 重启策略和 systemd 计时器抖动功能，稳定性不足。
- **修复**：移植 StallWatch 卡住监控（带状态文件）、OOMPolicy=continue 重启策略及 systemd 计时器随机抖动三项稳定性能力到通用底座。
- **成果**：底座可自动检测并恢复卡死状态，减少 OOM 造成的服务中断，整体稳定性显著提升。
### [#17034](https://github.com/Vispie-AI/VisPie_backend/pull/17034) feat(superagent): move Super Amy (Cissi) off DeepSeek to Claude/Codex plan
- **日期**：2026-12-10 | **状态**：🔀 待合并
- **问题**：Super Amy（Cissi 专属 devbox）仍使用按量 DeepSeek API，存在成本浪费风险。
- **修复**：将 devbox-superamy 的路由、评估和执行模型全部切换至 Claude/Codex 订阅号池，移除 DeepSeek 兜底配置。
- **成果**：PR 设为 Draft 待登录态就绪后上线，迁移方案与 Super Quinn/Leo 保持一致。
### [#15970](https://github.com/Vispie-AI/VisPie_backend/pull/15970) feat(admin): Quality > Patrol drawn as charts instead of text
- **日期**：2026-12-02 | **状态**：✅ 已合并
- **问题**：Quality Patrol 页面以纯文本展示巡检结果，内容冗长、难以快速阅读。
- **修复**：将每日巡检结果改为柱状图展示，失败项置底对齐基准线，并在每日柱下标注各检查面状态。
- **成果**：Admin Quality Patrol 页面可视化程度大幅提升，巡检结果一目了然。

### [#15966](https://github.com/Vispie-AI/VisPie_backend/pull/15966) feat(admin): Quality > Patrol, the daily patrol's records day by day
- **日期**：2026-12-01 | **状态**：🔀 待合并
- **问题**：每日巡检结果仅存于 Lark 页面，无法跨天汇总或与其他质检记录统一查看。
- **修复**：在管理后台新增只读页面 Quality › Patrol（/qa/patrol），以日历点阵展示近 30 天各端巡检结果，并支持逐层追溯至截图证据。
- **成果**：巡检数据集中可视化，团队可在同一质检面板内纵览多端每日状态并快速定位问题。

### [#13875](https://github.com/Vispie-AI/VisPie_backend/pull/13875) feat(playtest): wider coverage, and only failures that hold are reported
- **日期**：2026-11-19 | **状态**：✅ 已合并
- **问题**：单次失败即标红导致误报率高，且清单覆盖的用户场景有限。
- **修复**：新增失败自动重跑机制，仅两次均失败才标红；扩展 4 个检查项，每天轮换测试新上架剧目和全站七分之一剧目。
- **成果**：清单增至 17 项，误报减少，覆盖范围延伸至付费点和集尾场景。

### [#13862](https://github.com/Vispie-AI/VisPie_backend/pull/13862) feat(playtest): daily patrol plays like a person and reports one acceptance checklist
- **日期**：2026-11-19 | **状态**：✅ 已合并
- **问题**：每日 Taplot 手机巡检缺乏统一验收标准，无法自动判断玩家核心流程是否通过。
- **修复**：新增 checklist.mjs 定义 13 个检查项，手机网页默认主动操作（长按、连点、免费选项优先），自动采集首页推荐剧。
- **成果**：巡检结果以 ✅/❌/⏳ 三态清单呈现，每个失败项附现场截图链接，可读性大幅提升。
### [#12108](https://github.com/Vispie-AI/VisPie_backend/pull/12108) feat(devbox): enable scoped GitHub access for Zuocan AI
- **日期**：2026-11-06 | **状态**：🔀 待合并
- **问题**：Zuocan AI devbox 缺少仓库凭证，无法推送分支或创建 PR。
- **修复**：将专属 GitHub App 注册到现有 token broker，CLI 在请求合并前校验 Amy 审批状态。
- **成果**：broker 测试和语法检查通过，等待签名密钥交付后即可正式上线。

### [#12103](https://github.com/Vispie-AI/VisPie_backend/pull/12103) feat(devbox): make Zuocan AI Lark DMs event-driven
- **日期**：2026-11-06 | **状态**：✅ 已合并
- **问题**：Zuocan AI Lark 应用需通过 WebSocket 桥接附加到 devbox，实现事件驱动的私信处理。
- **修复**：通过 George 风格的 WebSocket 桥和 slot-0 DSH 将 Lark 应用附加至 owner devbox，仅接受已验证的 owner DM。
- **成果**：314 个 Python 测试、9 个 Node 测试、ruff 及 shell 语法检查全部通过，已合并。

### [#11700](https://github.com/Vispie-AI/VisPie_backend/pull/11700) feat(infra-amy): Codex allowance snapshots and guarded automatic reset
- **日期**：2026-11-04 | **状态**：✅ 已合并
- **问题**：Infra Amy 在遇到 Codex 配额耗尽错误时无法保留发生故障时刻的可用额度快照。
- **修复**：在 Hand 中添加账户绑定的额度/重置采样，将历史快照注入 Lark 请求回执卡片，并增加 Grafana 配额面板。
- **成果**：确认配额耗尽的请求可触发一次有幂等日志保障的自动重置，历史与当前观测数据在监控中明确区分。
### [#11480](https://github.com/Vispie-AI/VisPie_backend/pull/11480) feat(infra-amy): show each failure on the Grafana timeline
- **日期**：2026-11-02 | **状态**：✅ 已合并
- **问题**：Grafana滚动小时失败曲线无法区分和显示每个独立请求的具体失败情况。
- **修复**：在现有趋势图上叠加每个失败请求的原始时间戳散点，附时间、原因和追踪标签。
- **成果**：28个监控测试通过，四个独立失败请求在Grafana时间轴上可清晰区分展示。
### [#11429](https://github.com/Vispie-AI/VisPie_backend/pull/11429) feat(infra-amy): bound task storage and expose cleanup trends
- **日期**：2026-10-31 | **状态**：🔀 待合并
- **问题**：已完成任务目录在全局活跃轮次围栏后持续累积，历史清理缺乏字节总量度量，磁盘压力难以预测。
- **修复**：添加 Session/祖先租约、有界保留策略和可重建缓存回收机制，并在 Grafana 展示清理/守卫/字节趋势。
- **成果**：独特证据、会话和共享运行时缓存受保护，磁盘压力超阈值时自动回收可重建缓存，存储利用率可观测性提升。

### [#10591](https://github.com/Vispie-AI/VisPie_backend/pull/10591) feat(agimy): add Infra Amy dashboard entry to Health
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：AGImy 健康页面缺少 Infra Amy 基础设施监控的快捷入口。
- **修复**：在现有健康插件页面新增 Infra Amy 卡片，点击后在新标签页中打开已有的 Grafana 监控面板。
- **成果**：用户可通过 AGImy 侧边栏直接访问 Infra Amy 主服务与隔离任务的监控覆盖数据。
### [#10585](https://github.com/Vispie-AI/VisPie_backend/pull/10585) feat(infra-amy): show isolated workers in Grafana
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：隔离 worker 运行状态无法在 Grafana 中可视化，运维缺乏监控手段。
- **修复**：在 Grafana 中新增隔离 worker 监控面板，展示其健康状态与资源使用情况。
- **成果**：隔离 worker 纳入统一监控视图，基础设施可观测性全面提升。

### [#10568](https://github.com/Vispie-AI/VisPie_backend/pull/10568) feat(infra-amy): isolate heavy tests in bounded execution Pods
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：重型测试与常规任务共享执行资源，存在相互干扰和资源超限风险。
- **修复**：将重型测试迁移至独立的有界执行 Pod 中运行，实现资源隔离与限制。
- **成果**：重型测试不再影响常规任务，系统稳定性和资源利用率得到改善。

### [#10567](https://github.com/Vispie-AI/VisPie_backend/pull/10567) feat(infra): qualify George legacy ingress cutover to GCP
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：George 遗留入口流量尚未完成迁移验证，存在 GCP 切换风险。
- **修复**：完成 George 遗留入口流量切换至 GCP 的资质验证，确保迁移可靠性。
- **成果**：George 遗留入口流量 GCP 切换通过资质验证，基础设施现代化进程推进。

### [#10530](https://github.com/Vispie-AI/VisPie_backend/pull/10530) feat(monitoring): add dedicated Infra Amy health and request dashboard
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：Infra Amy 缺乏专属的健康状态和请求量监控仪表板，运维可见性不足。
- **修复**：新建 Infra Amy 专属 Grafana 仪表板，覆盖健康检查和请求量两大监控维度。
- **成果**：Infra Amy 监控体系建立，运维团队可实时感知其运行健康度。

### [#10457](https://github.com/Vispie-AI/VisPie_backend/pull/10457) feat(infra): move legacy Amy and web URLs behind isolated GCP edge
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：遗留 Amy 和 Web URL 直接暴露，缺乏隔离的 GCP 边缘层保护。
- **修复**：将遗留 Amy 和 Web URL 统一迁移至独立 GCP 边缘层后，增强访问隔离性。
- **成果**：遗留服务访问路径统一收口，安全性和可管理性提升。

### [#10422](https://github.com/Vispie-AI/VisPie_backend/pull/10422) feat(ops): move retained EC2 web sites to GCP
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：部分保留的 EC2 站点仍运行在旧有基础设施上，未完成云平台迁移。
- **修复**：将保留的 EC2 Web 站点迁移至 GCP，统一基础设施平台。
- **成果**：EC2 存量站点迁移完成，基础设施平台统一度提升，运维复杂度降低。

### [#10351](https://github.com/Vispie-AI/VisPie_backend/pull/10351) feat(amy): prepare native GCP CI review responder
- **日期**：2026-10-20 | **状态**：✅ 已合并
- **问题**：旧 EC2 Amy 审查员已停止，`prreview-ci` 请求积压，缺少原生 GCP DSH CI 审查通道。
- **修复**：在 GCP Amy Workbench 中新增默认关闭的原生审查通道，复用现有 GitHub App 身份，添加专用 `amy-prreview` 预设。
- **成果**：40 项平台测试、10 项 Kubernetes 渲染测试和 10 项审查员测试全部通过，原生引导验证成功。

### [#10349](https://github.com/Vispie-AI/VisPie_backend/pull/10349) feat(amy): prepare direct Lark event delivery to the GCP DSH door
- **日期**：2026-10-20 | **状态**：✅ 已合并
- **问题**：Amy Lark 事件 URL 仍指向 EC2 网关，GCP Door 因不支持 Lark URL 验证握手而无法直接接收事件。
- **修复**：在 GCP Door 仅用现有验证令牌响应 `url_verification`，回显受限 challenge，并从 Secret Manager 挂载令牌到 Amy Door 部署。
- **成果**：256 项 Python 传输测试通过，Ruff 格式/Lint 及部署脚本语法检查通过，候选监听器已就绪待切换。

### [#10269](https://github.com/Vispie-AI/VisPie_backend/pull/10269) feat: track Facebook Reels with company Apify
- **日期**：2026-10-19 | **状态**：🔀 待合并
- **问题**：仪表盘缺少 Facebook Reels 数据追踪，无法将 FB 内容与 TikTok/Instagram 统一呈现。
- **修复**：接入公司 Apify 账号，支持配置 FB 公开主页或直链，手动/后台刷新时导入指标和媒体。
- **成果**：119 条 Python 回归测试通过，前端过滤与展示逻辑已完成；待 Apify token 授权后生产上线。

### [#10254](https://github.com/Vispie-AI/VisPie_backend/pull/10254) feat(dashboard): serve manual refresh API before frontend release
- **日期**：2026-10-19 | **状态**：✅ 已合并
- **问题**：前端手动刷新按钮（#10253）依赖的后端 API `/api/v1/dashboards/{id}/refresh` 尚未发布。
- **修复**：提前单独发布已通过评审的后端路由及回归测试，后端与前端解耦上线。
- **成果**：51 条测试通过，后端 API 已上线；前端 PR #10253 可在此基础上合并发布。

### [#9928](https://github.com/Vispie-AI/VisPie_backend/pull/9928) feat(amy): move the full ordinary Lark entry to DSH
- **日期**：2026-10-15 | **状态**：🔀 待合并
- **问题**：普通 Lark Amy 入口仍默认路由至 nanobot，旧版每人选择器可绕过 DSH 全量切换。
- **修复**：将 Amy 的来源网关和 fleet 行全部指向合规 DSH Door，并移除旧版 Codex/聊天/AB/影子选择器。
- **成果**：QA 实测 DSH Done 卡片 6 秒内送达，所有 237 项 Hub/插件测试通过，路由生成 16 条。

### [#9847](https://github.com/Vispie-AI/VisPie_backend/pull/9847) feat(infra-amy): edit authorized Lark documents in place
- **日期**：2026-10-15 | **状态**：✅ 已合并
- **问题**：Infra Amy 能发布 Lark 文档，但无法修改已有页面的内容。
- **修复**：扩展 Hand-only Door 路由及 infra-amy-doc，支持读取、追加、段落/标题文字更新和图片缩放。
- **成果**：通过 65 项代理/控制平面/金丝雀测试，授权文档可在保留原 URL 的情况下被安全编辑。
### [#9718](https://github.com/Vispie-AI/VisPie_backend/pull/9718) feat(amy): prepare full Lark DSH cutover and record shared acceptance
- **日期**：2026-10-14 | **状态**：✅ 已合并
- **问题**：Amy 的 Lark 入口需要从 nanobot 迁移到 DSH，本地会话链接应指向已签名的 AGImy Hub。
- **修复**：将本地会话链接重定向至已签名的 AGImy Hub，保留 Pod 现有的已签名 Door Origin，并添加带捕获哈希、私有回滚和读回的限定范围试运行路由助手。
- **成果**：8 项专项切换测试通过，共享媒体发布记录和 Taplot 自动驾驶目录元数据均已归档，其他机器人路由及用户设置保持不变。

### [#9386](https://github.com/Vispie-AI/VisPie_backend/pull/9386) feat(posthog): verify findings with first-party game event records
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：Replay Vision 发现的内容仅依赖 PostHog 镜像，无法通过第一方数据库记录独立核实游戏事件是否真实到达。
- **修复**：新增 Door 支持的 get_game_event_mirror 读取器和原生 infra-amy-evidence game-events CLI，并更新 PostHog 技能使用该独立数据源。
- **成果**：497 项 DSH Node 测试通过，真实端点返回 200 行规范化数据，验证了读取器对生产端点的访问能力。
### [#9289](https://github.com/Vispie-AI/VisPie_backend/pull/9289) feat(amy-dsh): restore GTM and qualify capabilities on current DSH
- **日期**：2026-10-09 | **状态**：🔀 待合并
- **问题**：Amy 在当前 DSH 主线上无法回答 GTM 问题，因工作台缺少可用凭证路由，且启动读取存在多余模型调用。
- **修复**：将 #9065 的 GTM/上下文修复集成至当前主线，新增原生证据工具，GTM 签名保持控制台所有权并拒绝付费生成。
- **成果**：平台 11/11、GTM 客户端 9/9、基准 Python 11/11、平台模板 5/5，共 148/149 项原生测试通过。

### [#9177](https://github.com/Vispie-AI/VisPie_backend/pull/9177) feat(taplot): monitor Harness v4 and refactor daily health report
- **日期**：2026-10-09 | **状态**：🔀 待合并
- **问题**：每日健康卡片仍汇总已停用的 Studio 任务，且在空日时可能错误描述为稳定执行。
- **修复**：将定时报告切换至 Taplot Harness v4，新增每五分钟变更监控，区分缺数据/空闲/失败/取消等状态，并移除旧版数据库依赖。
- **成果**：81 项报告/部署测试、110 项主机/同步测试及 342 项预览测试全部通过，待 GCP 日志权限就绪后上线。
### [#9067](https://github.com/Vispie-AI/VisPie_backend/pull/9067) feat(replay): capture package iframes and read Replay Vision evidence
- **日期**：2026-10-08 | **状态**：✅ 已合并
- **问题**：包访问在PostHog回放中错过了游戏iframe，宿主录制启动等待长达8秒。
- **修复**：在两侧启用官方跨域录制，宿主录制在包页面/SPA入口时立即开始，iframe仅接收公开采集密钥。
- **成果**：前端23个测试和Infra Amy 30个工具/中间件/部署测试通过，4个现有不可变包已完成重新打包上传。

### [#9065](https://github.com/Vispie-AI/VisPie_backend/pull/9065) feat(agimy): restore console GTM access and measure native Amy capabilities
- **日期**：2026-10-08 | **状态**：🔀 待合并
- **问题**：AGImy Hub存有旧GTM技能但无可用凭证路由，导致真实Meta广告查询在多次配置发现调用后失败。
- **修复**：添加使用Amy现有范围密钥的固定来源控制台签名器，工作台获得传输标记，Amy原生预设仅在需要时加载启动上下文。
- **成果**：完成153个旧技能盘点和50次真实模型执行的历史问题测试，11个平台测试、9个GTM客户端测试通过。
### [#8960](https://github.com/Vispie-AI/VisPie_backend/pull/8960) feat(infra-amy): shared Lark session Hub with collaboration and presence
- **日期**：2026-10-07 | **状态**：✅ 已合并
- **问题**：Infra Amy的会话列表缺乏基于登录的所有权分组和协作消息归属功能。
- **修复**：新增`/hub`接口按Lark用户分组共享DSH会话，Door层以短暂租户验证身份替换原有身份断言。
- **成果**：Hub上线staging，支持OAuth登录、会话归属与在线状态，经559个DSH测试验证通过。

### [#8958](https://github.com/Vispie-AI/VisPie_backend/pull/8958) feat(amy-dsh): verify document comments through the staging door
- **日期**：2026-10-07 | **状态**：🔀 待合并
- **问题**：Amy的DSH门控逻辑忽略了Lark文档评论事件，无法处理`drive.notice.comment_add_v1`通知。
- **修复**：新增仅Amy使用的handler，验证评论作者、bot提及有效性及新鲜度，staging以预览模式（只读）部署。
- **成果**：92个本地测试通过，staging验证了评论接受、作者伪造拒绝及bot未提及拒绝等关键路径。

### [#8953](https://github.com/Vispie-AI/VisPie_backend/pull/8953) feat(amy-dsh): prepare B9 routine previews and scheduled test replies
- **日期**：2026-10-06 | **状态**：🔀 待合并
- **问题**：Amy的B9例程预览和计划回复功能缺失，DSH定时轮次的Lark出口尚未实现。
- **修复**：实现B9反馈预览（全分页、保留去重语义）和schedule-replies插件（幂等交付密钥、最多重试45分钟）。
- **成果**：73个测试通过，staging验证全局写入门控block有效，B9验收待真实DSH定时模型轮次确认。

### [#8940](https://github.com/Vispie-AI/VisPie_backend/pull/8940) feat(amy-dsh): migrate memory and restore cached campaign reads
- **日期**：2026-10-06 | **状态**：🔀 待合并
- **问题**：Amy DSH 缺少对现有记忆的访问权限，缓存活动读取指向已退役的 HTTP 后端。
- **修复**：新增控制台记忆搜索与完成轮次投递，将缓存分析读取指向可达的 Cloud Run API，并添加网络策略隔离元数据服务器。
- **成果**：37项平台测试、10项记忆插件测试通过，镜像已部署至暂存环境两个 Pod，并经由聊天→控制台→InsForge 链路验证恢复了九月群组记忆记录。
### [#8816](https://github.com/Vispie-AI/VisPie_backend/pull/8816) feat(infra-amy): handle Vercel delegation through Door
- **日期**：2026-10-03 | **状态**：✅ 已合并
- **问题**：Infra Amy 无法通过 Door 读取 Vercel 账户成员信息与敏感变量，George 的委托请求无法处理。
- **修复**：为 Amy 新增 Door 权限，可检查成员身份与敏感变量，在 George 明确审批后执行有限邀请操作。
- **成果**：Door 套件 496/496 通过，Amy 语义验证 13/13 通过，实际适配器读取零写入验证成功。
### [#8768](https://github.com/Vispie-AI/VisPie_backend/pull/8768) feat(infra-amy): George 为 Zuocan 开临时模型权限（默认关闭）
- **日期**：2026-10-02 | **状态**：✅ 已合并
- **问题**：George 无法在不访问管理控制台的情况下为 Zuocan 授予临时模型权限。
- **修复**：构建 Infra Amy 门控流程，Door 验证身份后发放最多 $1/1 小时的临时 OpenAI 密钥并私信通知。
- **成果**：首次实现通过 Lark 消息驱动的一次性模型权限委托，默认关闭待实际验收。
### [#8491](https://github.com/Vispie-AI/VisPie_backend/pull/8491) feat(auth): prepare isolated Supabase migration with safe compatibility default
- **日期**：2026-09-27 | **状态**：✅ 已合并
- **问题**：需要将认证系统从 InsForge 迁移到独立的 Supabase Auth，同时保持现有 InsForge 为默认，不影响生产用户。
- **修复**：实现提供商中立的后端认证网关，添加前端 PKCE 登录流程，并提供安全的固定环境迁移预检工具。
- **成果**：完成认证迁移准备工作，通过 957 项后端测试及 5751 项前端测试，兼容旧有 InsForge 行为。
### [#8331](https://github.com/Vispie-AI/VisPie_backend/pull/8331) feat(reelcraft): video render capacity monitoring (seats + queue) and quieter reconcile alerts
- **日期**：2026-09-23 | **状态**：✅ 已合并
- **问题**：2026-09-22 发生席位泄漏导致渲染池满，87 个视频任务超时失败，但现有 Grafana 监控和告警均未能发现该问题。
- **修复**：新增只读容量监控模块定期记录席位占用与队列深度，添加 Lark 告警策略，并限制 reconcile 告警标签提取器避免每次修订触发独立告警。
- **成果**：新增 10 个日志指标、3 条告警策略及 Grafana 容量监控行，161 个测试全部通过，可及时发现席位泄漏与渲染队列阻塞。
### [#8292](https://github.com/Vispie-AI/VisPie_backend/pull/8292) feat(infra-amy): safely reclaim completed worktrees
- **日期**：2026-09-22 | **状态**：✅ 已合并
- **问题**：Hand 的 100 GiB PVC 因积累 153 个持久工作树而被填满，导致磁盘空间耗尽无法新建工作区。
- **修复**：引入显式工作树生命周期和 15 分钟清理进程，按稳定任务 ID 复用检出，完成后七天保留期后安全回收。
- **成果**：容量达 80% 时预清理、90% 时拒绝新建，恢复引用和收据持久保存，已通过 Linux 隔离测试验证。
### [#8164](https://github.com/Vispie-AI/VisPie_backend/pull/8164) feat(reelcraft): safely cut Staging business DB to Cloud SQL
- **日期**：2026-09-20 | **状态**：🔀 待合并
- **问题**：Staging 业务 DB 迁至 Cloud SQL，需保生产不受影响。
- **修复**：固定 Staging 连接至 Cloud SQL，加一次性 CAS 切换器并冻结写入。
- **成果**：751 项测试通过，数据复制预演通过，待最终校验后合并。
### [#8085](https://github.com/Vispie-AI/VisPie_backend/pull/8085) feat(amy): plain-language buttons, a 24h default, and no cut-off text
- **日期**：2026-09-18 | **状态**：✅ 已合并
- **问题**：会议同步卡片按钮使用内部代码命名，且摘要文本被截断至110字符，用户无法完整审核待确认内容。
- **修复**：将按钮改为自然语言（"确认更新这一行"/"不要更新"），新增24小时自动应用机制，并移除文本截断限制。
- **成果**：卡片交互更直观，摘要完整展示，自动应用降低人工操作负担，共92个测试通过。

### [#8082](https://github.com/Vispie-AI/VisPie_backend/pull/8082) feat(amy): link each meeting-sync proposal back to its recording
- **日期**：2026-09-18 | **状态**：✅ 已合并
- **问题**：会议同步提案卡片缺少录音来源链接，用户需自行搜索会议录音以核查摘要准确性。
- **修复**：在提案卡片及确认卡片中新增录音来源链接，确保全程可追溯。
- **成果**：用户可直接从卡片跳转至对应录音，提升摘要审核效率，共86个测试通过。
### [#7984](https://github.com/Vispie-AI/VisPie_backend/pull/7984) [codex] feat(infra-amy): deliver selected DSH screenshots in Lark
- **日期**：2026-09-16 | **状态**：✅ 已合并
- **问题**：Infra Amy 的 DSH 会话包含成功的 `read_image` 截图附件，但 Lark 消息桥仅转发文字，无法在回复中展示截图图片。
- **修复**：解析最终答案中的 Markdown 图片引用，经回环路由获取同请求的 DSH 附件，验证后上传并以 Lark Card 2.0 图片渲染，限制最多 5 张共 15 MiB。
- **成果**：Lark 回复现可携带带标题的图片卡片，重试时复用已上传图片键，部分失败时降级为纯文字并显示警告，Python/Node/DSH 测试共 723 项全部通过。

### [#7898](https://github.com/Vispie-AI/VisPie_backend/pull/7898) feat(amy): sync Damian's partnership meetings into the production table
- **日期**：2026-09-15 | **状态**：🔀 待合并
- **问题**：Narrative Team合作沟通会议结果需人工手动填入生产多维表格，效率低下且容易遗漏。
- **修复**：Amy每日两次通过租户管理员API获取Damian主持的合作类会议，识别录音后提取摘要与后续事项，精确匹配公司名后写入指定字段，同时记录AI更新时间列。
- **成果**：64个单元测试通过，容器干跑完整验证主链路及provider降级路径，设计不自动创建新行、重读前先校验防并发覆盖。
### [#7880](https://github.com/Vispie-AI/VisPie_backend/pull/7880) feat(infra-amy): ping the Bug reporter when an automatic analysis ends
- **日期**：2026-09-14 | **状态**：✅ 已合并
- **问题**：自动Bug分析结束后更新进度卡片，但Lark不会通知用户，reporter无法知晓分析已完成。
- **修复**：分析完成后在同一Bug线程中发送@reporter文本通知，带幂等UUID防止Lark重投递重复发送。
- **成果**：reporter可实时收到分析完成或失败的通知，无需手动回溯查看卡片。

### [#7879](https://github.com/Vispie-AI/VisPie_backend/pull/7879) feat(reelcraft): show which evaluator PR produced the daily E2E result
- **日期**：2026-09-14 | **状态**：✅ 已合并
- **问题**：多个评测修复在同一天合并，日报E2E区域无法标识是哪个版本产生了当前结果。
- **修复**：在workflow中固定评测器PR号，runner记录到每次运行结果，report显示评测程序版本链接。
- **成果**：每张日报卡片清晰展示评测程序版本（PR号+commit SHA），便于追溯和对比。
### [#7660](https://github.com/Vispie-AI/VisPie_backend/pull/7660) feat(reelcraft): run daily image evaluation and reports on Preview V3
- **日期**：2026-09-09 | **状态**：✅ 已合并
- **问题**：ReelCraft每日图像评估使用旧版V1回路，无法在已验证的Preview V3通道运行，日报缺乏真实V3项目链接。
- **修复**：将旧版V1评估器替换为V3产品流程，添加PostgreSQL顾问锁与可恢复断点，迁移Cloud Run Job和Prefect任务到统一合约。
- **成果**：每日评估成功部署到Preview V3通道，Infra Amy发送含真实V3会话链接的正式报告，$10 LLM+$10媒体预算限制完整保留。

### [#7367](https://github.com/Vispie-AI/VisPie_backend/pull/7367) feat(reelcraft): make daily image eval prove end to end
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：每日图像评估缺乏端到端验证，无法证明从脚本到图像的完整流程在真实条件下正常运行。
- **修复**：在18个轮换场景前先运行固定最小金丝雀，要求真实脚本审批和完整持久化故事板图像，并设置$10 LLM+$10媒体费用硬性上限。
- **成果**：154个测试通过（含2个跳过），Bug组报告卡片展示金丝雀结果、参考图像、故事板图像、费用及故障诊断。

### [#7347](https://github.com/Vispie-AI/VisPie_backend/pull/7347) feat(reelcraft): include daily eval in Bug group report
- **日期**：2026-09-01 | **状态**：✅ 已合并
- **问题**：付费每日评估通过Prefect共享部署运行，但其结果未出现在Bug组09:05每日报告卡片中。
- **修复**：将04:00执行的18场景脚本转图像评估加入ReelCraft管道健康卡片，展示完成数、花费、失败场景和下一轮换场景等关键指标。
- **成果**：46个测试通过，实时缓存破除读取正常工作，外部代码审查批准合并。
### [#7325](https://github.com/Vispie-AI/VisPie_backend/pull/7325) feat(infra-amy): add read-only ReelCraft E2E evidence
- **日期**：2026-08-31 | **状态**：✅ 已合并
- **问题**：Infra Amy DSH 缺乏对 ReelCraft E2E 最小闭环工作流 CI 失败的直接可观测能力。
- **修复**：新增只读 `get_reelcraft_ci_e2e` 工具，通过降权 GitHub App token 获取测试 SHA、失败步骤及 Cloud Run 执行信息，明确禁止任何 CI 变更操作。
- **成果**：140 个测试通过，Infra Amy 可直接读取 E2E 失败证据，故障定位效率显著提升。
### [#7286](https://github.com/Vispie-AI/VisPie_backend/pull/7286) feat(infra-amy): reuse company Lark browser login
- **日期**：2026-08-30 | **状态**：✅ 已合并
- **问题**：Infra Amy 浏览器入口缺乏统一的 Lark 登录页，未经认证的访问可直接进入 DSH 和 Incident 页面。
- **修复**：新增中文 Lark OAuth 登录页，将未认证请求路由至登录页，并复用公司 AI Asset Studio 应用进行浏览器 OAuth。
- **成果**：105 个单测全部通过，本地登录页渲染正常，DSH/Incident 页面访问须经 Lark 认证方可进入。
### [#7267](https://github.com/Vispie-AI/VisPie_backend/pull/7267) feat(infra-amy): auto-analyze new bug topics
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：Bug 反馈群中的新话题根节点需要手动 @Infra Amy 才能触发分析，响应不及时。
- **修复**：自动识别并准入人工发起的新 Bug 话题根节点，通过视觉路径读取截图后在原话题内完成根因分析。
- **成果**：407 个测试通过，自动分析强制输出根因总结，其他群组和话题的仅 mention 行为保持不变。

### [#7262](https://github.com/Vispie-AI/VisPie_backend/pull/7262) feat(reelcraft): schedule daily script eval in Prefect
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：18 个夹具每日脚本转图片评估原由 GitHub Actions 定时触发，受组织 Actions 预算限制无法稳定运行。
- **修复**：将每日评估 cron 迁移至 Prefect Cloud，Cloud Run Job 保持原有数据集、轮转、$20 硬上限和故事板图片完成边界不变。
- **成果**：76 个测试通过，Prefect 部署签名和 CronSchedule 本地验证通过，旧工作流保留为手动回退。

### [#7252](https://github.com/Vispie-AI/VisPie_backend/pull/7252) feat(reelcraft): bounded daily script-to-image evaluation
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：缺少对 18 个紧凑脚本夹具的每日自动评估，无法持续验证 ReelCraft 脚本导入至故事板图片生成的核心链路。
- **修复**：新增具备轮转状态、UTC 日预算上限（LLM $5 + 媒体 $15）的每日评估任务，20:00 UTC 调度并向 Lark 报告递增结果。
- **成果**：50 个测试通过，每日报告增加完成数、尝试数、图片数、花费和下一夹具证据，数据集 SHA-256 已验证。
### [#7215](https://github.com/Vispie-AI/VisPie_backend/pull/7215) feat(reelcraft): observe Projects and image attachment latency
- **日期**：2026-08-28 | **状态**：🔀 待合并
- **问题**：缺乏对 Projects 列表和图片附件上传延迟的分段观测数据，难以定位性能瓶颈。
- **修复**：新增 ReelCraft 延迟面板 Projects & attachments 行（面板 205-216），覆盖列表响应、分页及附件服务器/浏览器耗时。
- **成果**：生产观测记录已写入，104 项后端测试通过，为后续针对性性能优化提供数据支撑。

### [#7202](https://github.com/Vispie-AI/VisPie_backend/pull/7202) feat(infra-amy): replace Google IAP with Lark OAuth
- **日期**：2026-08-28 | **状态**：✅ 已合并
- **问题**：Infra Amy DSH/Incident 入口依赖 Google IAP，无法实现飞书租户级身份验证。
- **修复**：引入签名 Lark OAuth 状态和 7 天 HttpOnly 会话，限定 Vizzy Labs 租户访问，机器端点改用专用 Header 认证。
- **成果**：395 项 Python 测试、93 项 Node 测试通过，Cloud Run 服务鉴权成功迁移至 Lark OAuth。
### [#7161](https://github.com/Vispie-AI/VisPie_backend/pull/7161) feat(infra-amy): verify ReelCraft PR deployment status
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：缺乏对 ReelCraft PR 部署状态的自动校验。
- **修复**：新增自动校验 PR 对应部署是否成功的功能。
- **成果**：日报准确反映部署结果，辅助排查风险。

### [#7160](https://github.com/Vispie-AI/VisPie_backend/pull/7160) feat(infra-amy): show confirmed cause in ReelCraft daily report
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：日报未展示已确认根因，运维信息不完整。
- **修复**：日报新增确认根因，与失败任务关联展示。
- **成果**：运维人员在日报了解根因，无需查找。

### [#7136](https://github.com/Vispie-AI/VisPie_backend/pull/7136) feat(infra-amy): trace daily failures to root cause
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：每日失败任务缺乏自动根因溯源，效率低。
- **修复**：新增每日自动根因溯源，汇总失败路径证据。
- **成果**：根因报告自动生成存档，人工分析时间减少。

### [#7129](https://github.com/Vispie-AI/VisPie_backend/pull/7129) feat(infra-amy): confirm deterministic ReelCraft root causes
- **日期**：2026-08-26 | **状态**：✅ 已合并
- **问题**：根因结果不确定，难以可靠复现与验证。
- **修复**：增加确定性验证，对候选根因交叉确认。
- **成果**：根因结论置信度提升，误判率降低可重复。
### [#7076](https://github.com/Vispie-AI/VisPie_backend/pull/7076) feat(infra-amy): expose official DSH UI behind IAP
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：Infra Amy 事故工作台缺少官方 DSH Web UI 入口，调试需直接访问内部端口。
- **修复**：在 IAP 身份验证保护下代理官方 DSH HTTP RPC 和 WebSocket，向 vizzylabs.ai 域开放。
- **成果**：62/62 测试通过，浏览器端 Sessions/Workspaces/Settings 及对话编辑器均正常渲染。

### [#7072](https://github.com/Vispie-AI/VisPie_backend/pull/7072) feat(infra-amy): add read-only DSH session inspector
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：事故工作台缺少对 DSH 会话的只读审计视图，无法直观浏览事件和 token 用量。
- **修复**：在工作台新增受 IAP 保护的只读会话检视器，展示事件、工具调用和计时等信息。
- **成果**：59/59 测试通过，检视器不包含任何写入控件，符合安全边界要求。
### [#7049](https://github.com/Vispie-AI/VisPie_backend/pull/7049) feat: connect Infra Amy production incident loop
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：ReelCraft 日报失败信号缺乏持久化事故追踪、自动分诊和安全审批修复路径。
- **修复**：将日报失败信号接入 DSH 事故和 IAP 工作台，实现安全无密钥的审批修复流程，仅允许创建草稿 PR。
- **成果**：生产事故循环全连通，修复路径不自动合并或部署，安全边界完整保留。

### [#7046](https://github.com/Vispie-AI/VisPie_backend/pull/7046) feat(infra-amy): persist shared incidents and DSH sessions in Cloud SQL
- **日期**：2026-08-24 | **状态**：✅ 已合并
- **问题**：共享事故和 DSH 会话缺乏持久化存储，容器重启后状态丢失。
- **修复**：新增仅云端 Postgres SessionPersistence 插件，将事故账本和会话一并持久化到 Cloud SQL，并实现数据库写入者所有权和纪元隔离。
- **成果**：37/37 测试通过，跨容器会话可恢复，数据库并发安全机制验证通过。

### [#7014](https://github.com/Vispie-AI/VisPie_backend/pull/7014) feat(infra-amy): render readable incident trajectory
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：原始 DSH 历史 JSON 面板对运营人员不可读，缺乏可操作的事故工作台界面。
- **修复**：将 JSON 日志面板替换为有界的人类可读回合/消息/工具投影，并新增事故工作台页面支持分诊、修复审核和接管。
- **成果**：35/35 测试通过，浏览器合同不再暴露系统提示和原始载荷，事故追踪可读性显著提升。
### [#7009](https://github.com/Vispie-AI/VisPie_backend/pull/7009) feat(infra-amy): add approved DSH repair and reversible canary
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：DSH 存在故障，需要经过审批的修复方案和可回滚的 Canary 发布机制。
- **修复**：实现了经审批的 DSH 修复流程及可逆的 Canary 发布方案。
- **成果**：DSH 修复和 Canary 发布流程安全可控，支持快速回滚。

### [#7007](https://github.com/Vispie-AI/VisPie_backend/pull/7007) feat(infra-amy): add shared incident collaboration slices
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：跨团队处理线上故障时缺乏共享的协作任务切片机制。
- **修复**：新增共享故障协作任务切片功能，支持多方协同处理线上事件。
- **成果**：团队故障响应效率提升，多方协作处理事件的能力得到加强。

### [#7006](https://github.com/Vispie-AI/VisPie_backend/pull/7006) feat(infra-amy): complete TASK-002 read-only ReelCraft diagnosis
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：需要完成 TASK-002 任务，对 ReelCraft 进行只读诊断分析。
- **修复**：实现完整的 TASK-002 只读诊断功能，覆盖 ReelCraft 核心模块。
- **成果**：TASK-002 完成，输出详细的 ReelCraft 系统只读诊断报告。

### [#6996](https://github.com/Vispie-AI/VisPie_backend/pull/6996) feat(infra-amy): complete TASK-001 with DSH auth bundle
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：TASK-001 需要完成 DSH 认证套件的集成工作。
- **修复**：实现 DSH 认证套件并完成 TASK-001 的全部功能要求。
- **成果**：TASK-001 全部完成，DSH 认证功能上线并通过验收。

### [#6931](https://github.com/Vispie-AI/VisPie_backend/pull/6931) feat(gateway): render daily report as Lark card
- **日期**：2026-08-19 | **状态**：✅ 已合并
- **问题**：Model Router 日报以纯文本形式发送，关键指标不直观，可读性差。
- **修复**：用 Lark Card 2.0 布局替换纯文本，新增彩色状态头、KPI 区块、可折叠失败追踪和仪表盘跳转按钮。
- **成果**：日报展示效果大幅提升，188 个测试全部通过，TypeScript 和生产构建均正常。

### [#6897](https://github.com/Vispie-AI/VisPie_backend/pull/6897) feat(gateway): add request traces and daily stability brief
- **日期**：2026-08-19 | **状态**：✅ 已合并
- **问题**：Gateway Panel 缺少请求追踪页面和每日稳定性简报，故障排查效率低下。
- **修复**：新增 Media/Language 最近失败链接追踪页和每日 09:00 上海时间 Lark 自动报告，追踪页仅展示白名单字段。
- **成果**：183 个测试全部通过，浏览器 QA 通过，每日稳定性报告已接入指定 Lark 群组。

### [#6760](https://github.com/Vispie-AI/VisPie_backend/pull/6760) feat(ai-assets): expose every live gateway media model
- **日期**：2026-08-11 | **状态**：✅ 已合并
- **问题**：AI 资产工作室未能展示网关目录中的全部在线媒体模型，图像与视频模型覆盖不完整。
- **修复**：新增 21 个图像和 14 个视频模型合约，支持模型特定参数、双语名称描述及动态隐藏下线模型。
- **成果**：工作室现支持完整在线媒体模型注册表，26 项专项测试通过、构建无误。

### [#6706](https://github.com/Vispie-AI/VisPie_backend/pull/6706) feat(internal): add Vizzylabs Lark gate for AI Asset Studio
- **日期**：2026-08-09 | **状态**：✅ 已合并
- **问题**：AI Asset Studio 页面缺乏针对 Vizzylabs 员工的独立 Lark OAuth 鉴权保护。
- **修复**：为 `/ai-assets` 及其 API 路由添加专属 Lark OAuth 会话门控，其余内部路由维持原有共享密码验证。
- **成果**：18 项测试通过，支持中英双语 UI 自动切换，用户生成历史绑定至 Lark open_id。
### [#6634](https://github.com/Vispie-AI/VisPie_backend/pull/6634) feat(studio): allow manual asset renaming
- **日期**：2026-08-06 | **状态**：✅ 已合并
- **问题**：ReelCraft Studio 资产卡片名称不可编辑。
- **修复**：名称栏改为内联可编辑，Enter 保存，Escape 取消，拒绝空白名称。
- **成果**：230 项测试通过，构建与 i18n 校验正常。

### [#6629](https://github.com/Vispie-AI/VisPie_backend/pull/6629) feat(amy): upgrade Codex model to GPT-5.6 Terra
- **日期**：2026-08-06 | **状态**：✅ 已合并
- **问题**：Amy 代理 Codex 模型停留在 gpt-5.5，需升级。
- **修复**：配置更新至 gpt-5.6-terra，同步别名，行为不变。
- **成果**：live 实测成功，667 项测试通过。
### [#6601](https://github.com/Vispie-AI/VisPie_backend/pull/6601) feat(internal): add AI asset workbench P0
- **日期**：2026-08-04 | **状态**：✅ 已合并
- **问题**：内部工具缺少非技术团队自助生成 AI 图片和视频的工作台。
- **修复**：新增 `/ai-assets` 工作台，支持模型选择、历史记录、GCS 参考图上传和无密钥 Vercel 预览部署。
- **成果**：内容团队可独立生成并下载 AI 素材，无需工程师介入。

### [#6591](https://github.com/Vispie-AI/VisPie_backend/pull/6591) feat(reelcraft): delete and restore asset versions
- **日期**：2026-08-04 | **状态**：🔀 待合并
- **问题**：ReelCraft 缺少对生成和上传的参考图版本进行删除与还原的功能。
- **修复**：新增幂等版本级删除接口，已应用版本删除时自动晋升最新历史版本并保护最后一版。
- **成果**：用户可灵活删除资产历史版本，点击还原行为保持不变，媒体对象保持不可变。

### [#6573](https://github.com/Vispie-AI/VisPie_backend/pull/6573) feat(reelcraft): let creators replace reference assets
- **日期**：2026-08-03 | **状态**：✅ 已合并
- **问题**：创作者无法在不改变引用稳定 ID 的情况下替换角色、场景或道具等参考素材图片。
- **修复**：新增上传接口允许创作者替换选定引用的图片，替换记录纳入历史可回溯，新 URL 同步流入后续帧重生成与直接引用到视频流程。
- **成果**：后端 145 个测试、前端 103 个测试全部通过，TypeScript 构建、ESLint 及 i18n 检查均无误。
### [#6520](https://github.com/Vispie-AI/VisPie_backend/pull/6520) feat(studio): add project soft delete
- **日期**：2026-07-30 | **状态**：✅ 已合并
- **问题**：ReelCraft 项目删除为硬删除，存在误删数据丢失风险且缺乏用户侧确认流程。
- **修复**：将 DELETE 端点改为软删除（deleted_at 墓碑），并在项目网格中增加带确认的删除按钮。
- **成果**：后端 167 个测试及前端 1970 个测试全部通过，项目被安全隐藏而非永久销毁。
### [#6437](https://github.com/Vispie-AI/VisPie_backend/pull/6437) feat(storage): record slow queries application-side — there is no pg_stat_statements to use
- **日期**：2026-07-27 | **状态**：✅ 已合并
- **问题**：ReelCraft 完全缺乏慢查询可见性，且 `pg_stat_statements` 需重启共享实例，风险等同于引发锁风暴的操作本身。
- **修复**：在 `_PGCursor.execute` 和 `connect()` 两个必经点埋入计时器，超阈值（200ms/1000ms）输出含调用位置与端点的结构化 JSON 日志。
- **成果**：Cloud Run 自动将 JSON 提升为 `jsonPayload`，可直接在 Cloud Logging 查询和配置告警，无需新增基础设施。

### [#6426](https://github.com/Vispie-AI/VisPie_backend/pull/6426) feat(engine): stage tier — Langfuse traces group by creative phase
- **日期**：2026-07-27 | **状态**：✅ 已合并
- **问题**：Langfuse 会话中 200+ 个 span 完全扁平无层级，无法区分 Pitch/Script/Assets 等创作阶段，故障排查极为困难。
- **修复**：引入 `stage_span()` 在生产链的 9 个调用点包裹各 G-stage，利用 OTel 上下文传播将子 span 自动嵌套至阶段节点，无需修改任何叶节点。
- **成果**：Langfuse 轨迹呈现 `engine.run → G0~G7 → 叶节点` 三层结构，失败阶段标记 ERROR，恢复运行仅展示实际执行的阶段。
### [#6357](https://github.com/Vispie-AI/VisPie_backend/pull/6357) feat(e2e-card): session link opens the full session (chat + storyboard + clips) on the e2e viewer
- **日期**：2026-07-25 | **状态**：✅ 已合并
- **问题**：E2E 卡片中的 session 链接指向 GCS 原始文件夹，评审者无法查看完整对话流程与故事板。
- **修复**：将链接改为指向 e2e 查看器服务，同时保留绿色会话数据供事后审阅。
- **成果**：评审者可直接从卡片链接查看完整会话（对话 + 故事板 + 片段），审核效率显著提升。
### [#6333](https://github.com/Vispie-AI/VisPie_backend/pull/6333) feat(e2e-card): session id on the E2E lane links to the run's rendered clips
- **日期**：2026-07-24 | **状态**：🚫 已关闭
- **问题**：E2E lane中的session ID只显示为纯文字，无法从卡片追踪对应的渲染结果。
- **修复**：将session ID改为指向GCS控制台的可点击链接，并将卡片详情字符上限从160扩展至300。
- **成果**：用户可从提交卡片直接点击查看E2E冒烟产生的渲染片段，便于快速验证。

### [#6331](https://github.com/Vispie-AI/VisPie_backend/pull/6331) feat(ci-cards): staging broadcast headlines the PR number, not the commit SHA
- **日期**：2026-07-24 | **状态**：🚫 已关闭
- **问题**：Staging部署广播标题显示的是无意义的commit SHA，难以快速识别对应版本。
- **修复**：将广播标题改为PR编号（带链接），SHA降为次要信息，查找失败时自动回退至SHA。
- **成果**：部署广播与Bitable记录保持一致，一眼即可确认staging当前对应哪个PR。

### [#6275](https://github.com/Vispie-AI/VisPie_backend/pull/6275) feat(ci-cards): auto-rollback staging to last-green on confirmed E2E regression (P1a)
- **日期**：2026-07-23 | **状态**：✅ 已合并
- **问题**：E2E 确认回归时，Staging 持续对外提供有缺陷版本，团队无法快速恢复到稳定状态。
- **修复**：在确认回归后自动将 Staging 流量切回上一个 E2E 通过的修订版本，并通过广播卡片通知团队。
- **成果**：Staging 可在 E2E 回归确认后自动恢复，通过环境变量控制武装或干跑，默认不影响生产。

### [#6273](https://github.com/Vispie-AI/VisPie_backend/pull/6273) feat(ci-cards): staging deploy → @all broadcast naming the SHA (P1b)
- **日期**：2026-07-23 | **状态**：✅ 已合并
- **问题**：Staging 成功部署后团队无法即时得知当前版本的确切 SHA，版本信息依赖人工通报。
- **修复**：新增 staging-announce 端点，每次 Staging 成功部署后向 PR 群组发送@全员广播卡片并注明 SHA。
- **成果**：团队可在每次 Staging 部署后立即通过 Lark 群组消息获知当前服务的精确版本号。

### [#6271](https://github.com/Vispie-AI/VisPie_backend/pull/6271) feat(ci-cards): card colour is the end-to-end verdict — white until E2E passes (P0)
- **日期**：2026-07-23 | **状态**：✅ 已合并
- **问题**：提交卡片在 CI 通过后立即变绿，E2E 尚未运行，形成"假绿"误导团队认为版本已端到端验证。
- **修复**：重构卡片聚合逻辑，仅在 E2E 通过后显示绿色，CI 通过但无 E2E 结果时保持白色待定状态。
- **成果**：绿色卡片现在真正代表"端到端验证通过、可安全推广"，消除了误导性假绿信号。

### [#6175](https://github.com/Vispie-AI/VisPie_backend/pull/6175) feat(reelcraft): developer-debug section on the pipeline health report
- **日期**：2026-07-22 | **状态**：✅ 已合并
- **问题**：每日流水线健康卡缺少研发排查信息，难以快速定位失败根因。
- **修复**：在健康报告卡片中新增"🔧 研发排查"区块，展示最近5条失败用例（含用户邮件、错误摘要及调试深链）。
- **成果**：运维人员可通过卡片直接跳转 studio 编辑器和 ops 时间线进行故障排查，效率显著提升。
### [#6153](https://github.com/Vispie-AI/VisPie_backend/pull/6153) feat(reelcraft): daily pipeline health report — per-step success rate + durations to Lark
- **日期**：2026-07-21 | **状态**：✅ 已合并
- **问题**：ReelCraft 缺少每日流水线健康监控，无法快速发现各步骤成功率下降或耗时异常。
- **修复**：新增 GitHub Actions 定时任务，每日查询过去 24 小时各步骤成功率与 p50/p95 耗时，并以 Lark 卡片推送到 Alarms 群组。
- **成果**：每天北京时间 10:05 自动发送流水线健康报告，包含与 7 日基准对比的成功率及失败归因榜单。

### [#6047](https://github.com/Vispie-AI/VisPie_backend/pull/6047) feat(studio): Stop + 移除规划板
- **日期**：2026-07-20 | **状态**：🔀 待合并
- **问题**：生成中按钮失效，Pitch 自动生成无用规划板图。
- **修复**：Stop 中止 SSE 和后台任务；移除规划板前后端逻辑。
- **成果**：可随时停止，Pitch 仅显文字卡，无图片调用。

### [#6042](https://github.com/Vispie-AI/VisPie_backend/pull/6042) feat(studio): 专家卡计时 + 超时固化
- **日期**：2026-07-20 | **状态**：✅ 已合并
- **问题**：专家卡长任务仅显加载圈，超时参数每次部署被重置。
- **修复**：新增 1s 计时；超时写入工作流 inputs 默认值。
- **成果**：卡片显灰色计时，超时不再被覆盖。

### [#5982](https://github.com/Vispie-AI/VisPie_backend/pull/5982) feat(amy-monitor): daily Amy reliability health card (Hatchet + Langfuse)
- **日期**：2026-07-19 | **状态**：🔀 待合并
- **问题**：Amy 可靠性评审为一次性手动脚本，无法持续监控执行质量与延迟。
- **修复**：将单次评审改造为每日定时健康卡片，整合 Hatchet 执行成功率与 Langfuse 工具错误率，按颜色编码阈值告警。
- **成果**：已在 web_dev 部署并验证，每日 10:00（上海时间）自动发送健康卡片至运营群。
### [#5822](https://github.com/Vispie-AI/VisPie_backend/pull/5822) feat(reelcraft-daily-report): snapshot the public /stories hub
- **日期**：2026-07-18 | **状态**：✅ 已合并
- **问题**：ReelCraft 每日截图报告未覆盖公开的 /stories 故事中心页面。
- **修复**：在 paths.json 中新增 /stories 路径，双视口截图并屏蔽图片与视频内容。
- **成果**：截图覆盖提升至 12/12，故事中心页面（hero + 分类卡片）完整呈现。

### [#5820](https://github.com/Vispie-AI/VisPie_backend/pull/5820) feat(reelcraft-daily-report): studio (login-gated) snapshots with graceful skip
- **日期**：2026-07-18 | **状态**：🚫 已关闭
- **问题**：每日截图报告未覆盖需要登录的 Studio 页面（/create 系列，仅桌面端）。
- **修复**：新增三条 auth:true 路径，通过真实 UI 登录流程获取会话，凭证缺失时自动跳过。
- **成果**：设计支持凭证缺失时安全降级，10/13 截图成功，3 条 Studio 路径干净跳过不影响流程。

### [#5798](https://github.com/Vispie-AI/VisPie_backend/pull/5798) feat(reelcraft): daily change report — Lark card with PR digest + staging visual diff
- **日期**：2026-07-17 | **状态**：✅ 已合并
- **问题**：团队缺乏自动化机制了解 ReelCraft 每日合并变更和视觉差异，需人工追踪 PR 动态。
- **修复**：新增定时工作流 `reelcraft-daily-report.yml`（北京时间每日 10:00），通过 Claude API 汇总合并 PR，并用 Playwright 截图对比暂存与生产的视觉差异，结果发送到 Lark 卡片。
- **成果**：团队每日自动收到包含中文摘要和页面视觉对比的 Lark 卡片，变更可见性显著提升。

### [#5694](https://github.com/Vispie-AI/VisPie_backend/pull/5694) feat(studio): manual subtitle-cue editor in the node Script tab
- **日期**：2026-07-15 | **状态**：✅ 已合并
- **问题**：Studio 替换 /create 入口后图形编辑器不可达，创作者无法手动编辑视频字幕，发布时仅能自动从对话推导字幕。
- **修复**：在 Studio 节点编辑器 Script 标签页新增字幕卡片（en/zh 国际化），支持添加/删除带时间戳字幕行，并扩展 POST /sessions/{sid}/script/update 接口接收 captions 字段存入故事板与决策树。
- **成果**：发布优先级改为手动字幕 > clips_bundle > 对话推导，vitest 1172 条全通过，变基合并到 master（取代 #5693）。

### [#5693](https://github.com/Vispie-AI/VisPie_backend/pull/5693) feat(studio): manual subtitle-cue editor in the node Script tab
- **日期**：2026-07-15 | **状态**：🚫 已关闭
- **问题**：Studio 上线后字幕编辑入口完全缺失，用户无法控制视频字幕内容与时间节点。
- **修复**：在 Script 标签页添加字幕卡片，支持手动定义带时间戳字幕行并通过 Save script 保存，后端同步扩展 captions 字段校验与存储逻辑。
- **成果**：vitest 930 条通过，但因 #5694（含 i18n 及变基）发布后此 PR 被关闭取代。
### [#5505](https://github.com/Vispie-AI/VisPie_backend/pull/5505) feat(reelcraft): auto-fill timed captions from dialogue on studio publish
- **日期**：2026-07-12 | **状态**：✅ 已合并
- **问题**：v0.3.54 上线后禁止字幕烧录，但 AI 发布流水线从未设置 meta.captions，导致 Studio 发布的所有游戏完全无字幕显示。
- **修复**：在 studio/publishing.py 新增 _dialogue_to_cues 等辅助函数，发布时从已有对话数据自动生成字符加权定时字幕，并优先保留手动编辑的字幕。
- **成果**：Studio AI 游戏发布后可正常显示整句切换的定时字幕，手动字幕不受影响，静默片段字幕为空，无前端改动。

### [#5426](https://github.com/Vispie-AI/VisPie_backend/pull/5426) feat(reelcraft): timed subtitle cues + manual caption editor (V1)
- **日期**：2026-07-11 | **状态**：🚫 已关闭
- **问题**：字幕来源分散（视频模型烧录、ASR 轨道、LLM 脚本），无法统一控制，导致字幕跳字或整段丢失。
- **修复**：引入带时间戳的字幕 cue 系统，并新增前端手动字幕编辑器（V1）。
- **成果**：用户可精确控制每条字幕的出现时机，解决"间谍"和"Blood Money"反馈的字幕错乱问题。

### [#5421](https://github.com/Vispie-AI/VisPie_backend/pull/5421) feat(ci): monitor + nightly TTL cleanup for personal dev envs (viral-to-game-dev-*)
- **日期**：2026-07-11 | **状态**：🚫 已关闭
- **问题**：个人云端 Dev 环境（viral-to-game-dev-*）无监控、无 TTL 清理，长期占用 Cloud Run 资源。
- **修复**：添加 CI 监控流水线和每晚定时清理任务，自动回收超期个人 Dev 环境。
- **成果**：团队云端 Dev 环境资源使用可见并受控，避免资源浪费。
### [#5396](https://github.com/Vispie-AI/VisPie_backend/pull/5396) feat(amy): 💬 Comment to Amy works on any record status
- **日期**：2026-07-10 | **状态**：✅ 已合并
- **问题**：监听器仅轮询"待验证/PR审查"状态，其他状态的评论指令被静默忽略。
- **修复**：监听器改为响应所有状态，非验证场景走通用指令流程并归档到 Brief。
- **成果**：任意状态记录均可通过"💬 Comment to Amy"字段发送指令，Amy 正确响应。

### [#5365](https://github.com/Vispie-AI/VisPie_backend/pull/5365) feat(amy): feedback field renamed to '💬 Comment to Amy' + pm-routine schema refresh
- **日期**：2026-07-09 | **状态**：✅ 已合并
- **问题**：团队希望看板反馈体验接近评论，但原生 Bitable 评论对机器人不可见（三次实验验证），需通过字段改名提升易用性。
- **修复**：将 `Verify Feedback` 字段重命名为 `💬 Comment to Amy`，Watcher 兼容新旧名称，并同步刷新 pm-routine 技能文档及看板字段结构。
- **成果**：Amy 可正常读取并清除 `💬 Comment to Amy` 字段内容，零停机切换，合并后 amy-nanobot 自动重部署生效。

### [#5311](https://github.com/Vispie-AI/VisPie_backend/pull/5311) feat(reelcraft-dashboard): show clip captions in review playtest player
- **日期**：2026-07-07 | **状态**：✅ 已合并
- **问题**：评审仪表盘的 MiniPlayer 播放器未显示字幕，审核人员在回放预览中看不到任何字幕内容。
- **修复**：为 `clipMediaFor`/`legacyClipMedia` 补充 `caption` 字段，并在 MiniPlayer 中添加底部居中的字幕覆盖层。
- **成果**：审核人员现可在回放测试时看到视频字幕，与发布版本的 GamePlayer 展示效果保持一致。

### [#5297](https://github.com/Vispie-AI/VisPie_backend/pull/5297) feat(backend): read-only creator-earnings passthrough for Amy
- **日期**：2026-07-07 | **状态**：✅ 已合并
- **问题**：Amy 智能体需要读取创作者提现/收益数据，但直接注入 Supabase service-role key 会使 LLM 获得全库读写权限。
- **修复**：新增两个只读透传接口（表白名单限制），token 鉴权留存于后端，Amy 通过 `X-Creator-Earnings-Token` 发起查询。
- **成果**：Amy 可安全读取提现及收益数据，密钥不暴露于 LLM 上下文，且可随时撤销访问权限。
### [#5270](https://github.com/Vispie-AI/VisPie_backend/pull/5270) feat(amy): verify-feedback via the Requests table — field watcher + pm-routine routine
- **日期**：2026-07-06 | **状态**：✅ 已合并
- **问题**：核查人员在 Requests 表"Verify Feedback"字段填写意见后，Amy 无法自动感知并触发后续处理流程。
- **修复**：新增服务端字段监听器（≤3 分钟轮询），检测到反馈后触发 pm-routine 分类处理（反馈→Brand Reply）。
- **成果**：核查反馈流程实现闭环自动化，减少人工通知环节，提升工单处理效率。

### [#5252](https://github.com/Vispie-AI/VisPie_backend/pull/5252) feat(nanobot-server): wire CronService so the cron tool + scheduler actually run
- **日期**：2026-07-05 | **状态**：✅ 已合并
- **问题**：自定义 nanobot_server.py 从未初始化 CronService，cron 工具未注册、定时任务从未执行，Amy 日报任务创建 9 天后仍无一次触发。
- **修复**：仿照官方 CLI 接线方式将 CronService 集成进服务器启动流程，触发消息通过 Hatchet→Lark 通道回传至原始对话。
- **成果**：全舰队 nanobot 获得可用的定时调度能力，Amy pm-routine 日报任务在下次部署后自动生效。

### [#5248](https://github.com/Vispie-AI/VisPie_backend/pull/5248) feat(reelcraft): clip subtitle/caption overlay
- **日期**：2026-07-05 | **状态**：✅ 已合并
- **问题**：ReelCraft 视频 clip 节点缺少字幕功能，GamePlayer 无字幕图层，schema 也无 caption 字段。
- **修复**：在类型定义、图编辑器预览、发布接口及 GamePlayer 播放器中新增可选 caption 字段，决策弹层出现时字幕自动隐藏。
- **成果**：用户可在 clip 节点配置字幕，播放时底部居中展示，不干扰交互决策按钮操作。

### [#5197](https://github.com/Vispie-AI/VisPie_backend/pull/5197) feat(reelcraft): full-graph JSON replace — edit any field, not just 5
- **日期**：2026-07-03 | **状态**：✅ 已合并
- **问题**：图编辑器"Edit → Apply"流程仅持久化 5 个字段，`source_video`/`sheet`/`scene_snap` 等顶层字段无法通过手动编辑保存。
- **修复**：后端新增 `PUT /api/sessions/{id}/decision-graph` 实现全量替换，前端 `applyGraphJson` 改为提交完整 JSON 对象，`session_id` 由服务端强制覆盖。
- **成果**：渲染图 JSON 中所有字段均可手动编辑并持久化，所见即所得，同时兼容图未持久化场景（无 404）。

### [#5194](https://github.com/Vispie-AI/VisPie_backend/pull/5194) feat(reelcraft): editable Rendered-graph JSON (edit + apply, not just copy)
- **日期**：2026-07-03 | **状态**：✅ 已合并
- **问题**：图编辑器的"渲染图"JSON 面板为只读，用户无法直接修改，需借助 AI 助手操作，体验繁琐。
- **修复**：新增"Edit → 文本框 → Apply"流程，本地校验 JSON 格式（必须含 `nodes` 数组），复用已有 PATCH 端点提交全量更新，无需后端改动。
- **成果**：用户可直接手动编辑渲染图 JSON 并即时刷新画布，不再依赖 AI 助手；Schema 视图保持只读，错误 JSON 显示行内提示不提交请求。

### [#5160](https://github.com/Vispie-AI/VisPie_backend/pull/5160) feat(reelcraft): focused start modal + find-able Close in the graph editor
- **日期**：2026-07-02 | **状态**：✅ 已合并
- **问题**：ReelCraft 启动引导选项与空白工作区同屏显示导致界面信息过载，预览面板的关闭按钮藏于工具栏末端难以发现。
- **修复**：将启动引导改为居中遮罩模态框，选择后再展示工作区；将关闭按钮移至预览面板右上角并添加文字标签和边框。
- **成果**：P1 首屏专注度与 P0 关闭可见性均已修复，仅改动前端两个文件，构建通过无回归。
### [#5117](https://github.com/Vispie-AI/VisPie_backend/pull/5117) feat(reelcraft): make legacy decision-tree games playable on the Feed
- **日期**：2026-07-01 | **状态**：✅ 已合并
- **问题**：Feed 可玩性校验仅支持 decision_graph，Studio 流水线生成的 decision_tree 游戏发布后无法在 Feed 播放。
- **修复**：扩展 `storage/games.py` 和前端 `playable.ts` 的可玩性判断逻辑，兼容含合法 decisions 数组的传统树形游戏。
- **成果**：White Wolf Alpha 等 decision_tree 游戏现可在 Feed 正常显示并播放，互动视频发布链路打通。

### [#5116](https://github.com/Vispie-AI/VisPie_backend/pull/5116) feat(reelcraft): make Studio the default create surface (matches demo)
- **日期**：2026-07-01 | **状态**：✅ 已合并
- **问题**：`/create` 路由默认落到图形编辑器，与互动 Agent Demo 的引导式 Studio 界面不一致。
- **修复**：将 `/create` 默认视图从 graph 改回 studio，图形编辑器保留为一键切换选项，单行改动。
- **成果**：新用户访问 `/create` 直接进入引导式 Studio，与 Demo 展示效果一致。

### [#5115](https://github.com/Vispie-AI/VisPie_backend/pull/5115) feat(reelcraft): reshape Studio create surface toward the interactive-agent demo
- **日期**：2026-07-01 | **状态**：✅ 已合并
- **问题**：Studio 创建界面风格与互动 Agent Demo 存在差异，缺少引导式起始选项和阶段标题。
- **修复**：改造 `Studio.tsx`，添加上传视频 / 上传脚本 / 从零开始三种引导入口，并在右侧各阶段面板上方加入 Demo 风格标题。
- **成果**：Studio 界面外观与交互流程与 Demo 保持一致，纯前端改动，构建通过。

### [#5109](https://github.com/Vispie-AI/VisPie_backend/pull/5109) feat(reelcraft): OpenRouter fallback for video AND image when fal.ai fails
- **日期**：2026-07-01 | **状态**：✅ 已合并
- **问题**：fal.ai 余额耗尽（403）或发生 5xx 错误时，视频渲染直接失败，缺乏自动降级机制。
- **修复**：新增 `integrations/openrouter_video.py`，fal.ai 失败时自动切换至 OpenRouter → Seedance 2.0 重渲染，支持音频审核失败自动重试。
- **成果**：视频渲染链路实现自愈，端到端验证生成 1.19MB MP4，5 项单测全部通过。

### [#5088](https://github.com/Vispie-AI/VisPie_backend/pull/5088) feat(reelcraft): interactive game player + publish in the Studio Video stage
- **日期**：2026-06-29 | **状态**：✅ 已合并
- **问题**：Studio 的 Video 阶段缺乏可交互的游戏预览，用户无法在发布前体验分支决策流程。
- **修复**：在 Video 阶段引入与图编辑器相同的 GamePlayer 组件，通过新增 studioGame.ts 从会话数据构建 GameFull 并支持点击决策分支。
- **成果**：用户可在 Studio 内即时预览多结局交互游戏并一键发布至 Feed，纯前端改动无需后端变更。

### [#5081](https://github.com/Vispie-AI/VisPie_backend/pull/5081) feat(reelcraft): restore source-video analysis via Vertex (inline ingestion)
- **日期**：2026-06-29 | **状态**：✅ 已合并
- **问题**：Studio 临时切换为 Claude 文本通道，无法对 TikTok/Reel 源视频进行多模态分析，故事解析仅依赖字幕文字。
- **修复**：切换至 Vertex AI 并新增内联摄取路径（Part.from_bytes），为视频分析恢复多模态能力，超限视频通过 ffmpeg 降采样后内联传输。
- **成果**：Studio 可真实"观看"源视频生成风格手册和旁白档案，Staging 部署后验证即生效，Prod 在下次 v* 标签推送时同步。

### [#5069](https://github.com/Vispie-AI/VisPie_backend/pull/5069) feat(reelcraft): Decision Path stage + path-layered Video (remix Studio)
- **日期**：2026-06-29 | **状态**：✅ 已合并
- **问题**：Studio 工作流缺少分支决策可视化，Video 阶段以平铺网格展示片段，无法直观体现多结局游戏的路径结构。
- **修复**：新增 Decision Path 阶段以 DAG 展示开局→决策→胜利/失败分支，并将 Video 阶段改为按决策路径分泳道排列，纯前端改动复用现有 /storyboard 和 /clips 端点。
- **成果**：用户可清晰看到完整分支路径结构，Studio 正式定位为 TikTok 混剪交互视频工具，8 项单元测试全部通过。

### [#5060](https://github.com/Vispie-AI/VisPie_backend/pull/5060) feat(reelcraft): temporary Claude fallback for text LLM (Gemini/Vertex billing blocked)
- **日期**：2026-06-28 | **状态**：✅ 已合并
- **问题**：Gemini API Key 项目计费禁用、Vertex 计费拖欠，两条文本生成通道均不可用。
- **修复**：新增 GEMINI_CLIENT_MODE=anthropic 配置，将文本 LLM 调用临时路由至 Claude（Anthropic SDK）。
- **成果**：文字故事流水线端到端可运行，待 Gemini 计费恢复后一键切回，无需代码回滚。

### [#5059](https://github.com/Vispie-AI/VisPie_backend/pull/5059) feat(reelcraft): "+ New project" sidebar button (oiioii-style)
- **日期**：2026-06-28 | **状态**：✅ 已合并
- **问题**：侧边栏缺少新建项目入口，用户只能通过外部表单或直接访问 URL 才能创建新项目。
- **修复**：在 Logo 下方添加"+ New project"按钮，点击后自动创建会话并跳转至 Studio 编辑器，失败时降级至 /create。
- **成果**：用户可在应用内一键新建项目，Recents 列表随之刷新，体验与 oiioii 侧边栏一致。

### [#5057](https://github.com/Vispie-AI/VisPie_backend/pull/5057) feat(reelcraft): oiioii-style Studio — left agent chat + right staged workflow
- **日期**：2026-06-27 | **状态**：✅ 已合并
- **问题**：Reelcraft 使用决策图画布作为创作界面，缺乏类似 oiioii 的分阶段可视化工作流和对话式 AI 引导，用户无法直观了解生产进度。
- **修复**：新增 `Studio.tsx` 组件为默认创作界面，左侧为 Reelcraft Agent 对话区，右侧为脚本→角色→场景→分镜→视频五阶段面板，并新增后端 `/api/sessions/{id}/script` 接口。
- **成果**：用户可通过单一界面完成全流程创作，决策图编辑器保留切换入口，tsc strict + vite 构建通过。

### [#5056](https://github.com/Vispie-AI/VisPie_backend/pull/5056) feat(reelcraft): state-aware primary CTA (kill Publish redundancy + blank-canvas misleading)
- **日期**：2026-06-27 | **状态**：🔀 待合并
- **问题**：#5053 新增的"Make the full video"按钮在空白画布时误导用户点击空占位符，在已发布状态下又与 Publish 功能重复，体验不佳。
- **修复**：将主 CTA 改为状态感知，空白画布时禁用并提示粘贴链接，有图无片段时触发渲染+发布，已渲染时显示"Publish & play"，已发布时显示"Republish update"。
- **成果**：主按钮始终指向用户当前真实的下一步操作，消除了误导与冗余，tsc strict + vite 构建通过。

### [#5053](https://github.com/Vispie-AI/VisPie_backend/pull/5053) feat(reelcraft): one-click "Make the full video" + visible chain (GraphWorkspace)
- **日期**：2026-06-27 | **状态**：✅ 已合并
- **问题**：#5042 的一键生成功能错误添加到未生效的代码分支，真正的创作入口 `GraphWorkspace` 仍缺乏一键完成和链路可视化功能。
- **修复**：回退 #5042 并在 `GraphWorkspace.tsx` 中重新实现，添加"Make the full video"按钮和脚本·图片·视频·发布四阶段进度条，复用现有处理器和接口无需后端改动。
- **成果**：用户在真实创作界面可一键完成渲染和发布，生产链状态实时可见，tsc strict + vite 构建通过。

### [#5042](https://github.com/Vispie-AI/VisPie_backend/pull/5042) feat(reelcraft): one-click Start + visible script→images→videos chain
- **日期**：2026-06-27 | **状态**：✅ 已合并
- **问题**：Reelcraft 缺少端到端的一键启动入口，默认 CONFIRM 模式需多次确认，且进度条仅有 9 个点状指示，用户无法看到脚本、图片、视频的生产过程。
- **修复**：在 `Create.tsx` 新增显眼的"Start"主按钮（强制 AUTO 模式全流程执行），并添加 `ProductionChain` 组件展示脚本摘要、参考图缩略图和视频切片预览，不改动现有 `PipelineStepBar`。
- **成果**：用户可一键启动完整视频生产流程，生产链三阶段可视，前端仅读取现有接口无需后端变更，tsc strict + vite 构建通过。
### [#4925](https://github.com/Vispie-AI/VisPie_backend/pull/4925) feat(reelcraft): condition generate_missing_clips on locked visual references
- **日期**：2026-06-24 | **状态**：✅ 已合并
- **问题**：`generate_missing_clips` 仅依赖提示文本合成开场帧，导致跨分支角色外貌漂移，已锁定的 Cast & Sets 参考图从未被读取。
- **修复**：检测到 `visual_references` artifact 时，将角色与场景参考图注入开场帧生成（nano-banana）及 Kling 的 `elements` 参数，无参考时回退原有流程。
- **成果**：手动图谱路径实现"锁参考→帧以参考为条件→视频保持角色一致"全链路机制，现有流程无回归。

### [#4924](https://github.com/Vispie-AI/VisPie_backend/pull/4924) feat(reelcraft): manual visual-reference lock endpoint (Gemini-free) → Cast & Sets
- **日期**：2026-06-24 | **状态**：✅ 已合并
- **问题**：现有 `lock_visual_references` 依赖已禁用的 Gemini 接口且写入随机 art_id，导致 Cast & Sets 面板通过固定 id 查询时找不到任何参考图。
- **修复**：新增 `POST /sessions/{id}/visual-references` 端点，不依赖 Gemini，基于锚节点帧生成角色与场景参考图，并以固定 id `visual_references` 写入 artifact。
- **成果**：手动构建的游戏可通过该接口生成并在 Cast & Sets 面板展示参考图，为片段生成提供视觉一致性基础。

### [#4923](https://github.com/Vispie-AI/VisPie_backend/pull/4923) feat(reelcraft): Cast & Sets reference-image panel + Storyboard crash fix
- **日期**：2026-06-24 | **状态**：✅ 已合并
- **问题**：Canvas 编辑器中角色/场景参考图不可见，且 `/storyboard/{id}` 在无 `*_refs` 字段时抛出 `TypeError: s.character_refs is not iterable` 白屏崩溃。
- **修复**：新增 `CastSetsPanel.tsx` 展示角色与场景参考缩略图，`Storyboard.tsx` 增加空值守卫，`lib/visualRefs.ts` 提供防御性 normalizer（含 6 个单测）。
- **成果**：故事板页面不再崩溃，Cast & Sets 选项卡可展示参考图，空状态有明确提示。

### [#4428](https://github.com/Vispie-AI/VisPie_backend/pull/4428) feat(eva-nanobot): wire eva into self-hosted Langfuse
- **日期**：2026-06-11 | **状态**：✅ 已合并
- **问题**：eva-nanobot 未接入 Langfuse，导致 ClickHouse 中无任何 eva-lark-message 追踪记录，监控存在盲区。
- **修复**：在 eva 部署工作流中注入3个 Langfuse 环境变量，复用现有 AMY_LANGFUSE_* 仓库密钥，连接同一自托管 Langfuse 项目。
- **成果**：eva 容器启动后自动开启 Langfuse 客户端，后续 Lark 消息均以 eva-lark-message 为名称记录追踪，与 amy-nanobot 实现清晰分离。

### [#4275](https://github.com/Vispie-AI/VisPie_backend/pull/4275) feat: user_dissatisfaction LLM-as-judge for Amy fleet
- **日期**：2026-06-07 | **状态**：✅ 已合并
- **问题**：Amy 对话无法自动识别用户不满信号。
- **修复**：Langfuse 新增 LLM-as-judge 评估器，对 trace 打分 0–1。
- **成果**：回测 30 条全部通过，精确率 100%，阈值 0.5。
### [#4189](https://github.com/Vispie-AI/VisPie_backend/pull/4189) feat(creative-agent): Part 2 paid competitor-ad intelligence — backend endpoint repair + paid pipeline + gate mode
- **日期**：2026-06-03 | **状态**：✅ 已合并
- **问题**：Amy付费创作方案只读HTML广告文案未逐帧分析视频；后端API路径和参数与Provider不符导致404或参数被静默忽略。
- **修复**：修复广告客户端路径和参数命名，新增pull-competitor-ads.py付费广告拉取脚本，self-check.js支持--mode paid，SKILL.md新增有机/付费意图分叉逻辑。
- **成果**：付费模式测试14/14通过，有机模式回归不变，每个Format现包含广告库链接和Why top证明及帧分析。

### [#4185](https://github.com/Vispie-AI/VisPie_backend/pull/4185) feat(creative-agent): pipeline-driven gameplan grounding — entry pipeline + publish gate
- **日期**：2026-06-03 | **状态**：✅ 已合并
- **问题**：Amy生成的创作方案使用通用知识而非实际视频分析，两个生产日志证明doc-only方式双向失效。
- **修复**：新增pull-viral-videos.py入口pipeline和publish-gameplan.sh发布门禁脚本，改写SKILL.md为157行操作卡，强制正确路径最短、错误路径硬退出。
- **成果**：self-check测试13/13通过，发布门禁拦截不达标内容，实测从67s/2工具提升至331s/30工具的完整分析。
### [#4050](https://github.com/Vispie-AI/VisPie_backend/pull/4050) feat(amy): cut Multica skill friction — one-shot recipe + anti-detour rules
- **日期**：2026-05-31 | **状态**：✅ 已合并
- **问题**：Amy 创建单个 Multica issue 需 15 次工具调用，技能文档引导不足导致反复绕路。
- **修复**：将技能文档重写为行动优先，提供直接可用的 curl 示例，并明确列出禁止绕路规则。
- **成果**：显式覆盖常见误操作路径，LLM 绕路概率降低，单次创建工单所需调用数大幅减少。

### [#4045](https://github.com/Vispie-AI/VisPie_backend/pull/4045) feat(amy): give Amy a Multica issue-creation skill + token
- **日期**：2026-05-31 | **状态**：✅ 已合并
- **问题**：Amy 缺少 Multica API 令牌和技能文档，无法自主在 vizzy 工作区创建任务工单。
- **修复**：注入 `MULTICA_API_TOKEN` 至部署流程，并新增 multica 技能描述 API 合约与字段枚举。
- **成果**：Amy 可用现有 shell/web_fetch 操作 Multica，技能通过环境变量门控，令牌缺失时自动隐藏。
### [#3940](https://github.com/Vispie-AI/VisPie_backend/pull/3940) feat(amy-codex): auto-reset codex session after 30min of chat idle
- **日期**：2026-05-28 | **状态**：✅ 已合并
- **问题**：PR #3931 引入会话续连后，空闲数小时的对话仍会恢复旧线程，导致模型携带过期上下文污染。
- **修复**：为 `chat_id → thread_id` 映射增加 30 分钟空闲过期机制，超时后自动冷启动新 Codex 会话。
- **成果**：用户重返时获得全新会话，消除陈旧上下文污染，同时正常连续多轮对话体验不受影响。
### [#3887](https://github.com/Vispie-AI/VisPie_backend/pull/3887) Pet-nutrition video agent (hackathon demo)
- **日期**：2026-05-27 | **状态**：🔀 待合并
- **问题**：需要一个能将品牌 URL 转换为 30–60s 竖版付费社媒视频的端到端演示 Pipeline。
- **修复**：实现五阶段流水线（策略师→导演→生成→剪辑→评审），前端通过 SSE 实时驱动各面板，QC 由 Gemini 多模态打分。
- **成果**：Hackathon 演示可运行，Demo Stub 模式下无需 API Key 即可在约 30 秒内完成全流程。
### [#3876](https://github.com/Vispie-AI/VisPie_backend/pull/3876) feat(amy-codex): expose lark-messages skill to fix reply-to drift
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：Amy-Codex 容器工具面仅有文件系统工具，引用回复时无法获取父消息内容，Codex 误用 /workspace 残留文件产生严重上下文漂移，输出了与实际任务毫不相关的 Manus Canvas 分析。
- **修复**：在 Dockerfile 中 COPY lark-messages 技能并安装依赖，在提示词头部注入可用技能清单，引导 Codex 优先调用 `lark-messages --message_id` 获取引用上下文。
- **成果**：Amy-Codex 容器具备主动查询 Lark 历史消息的能力，为服务端进一步加固（#3877）提供工具基础。

### [#3875](https://github.com/Vispie-AI/VisPie_backend/pull/3875) feat(amy-codex): resolve Lark open_id to display name in Langfuse traces
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：amy-codex Langfuse 追踪的 `user_id` 字段显示原始 `ou_…` open_id，导致 Langfuse Users/Sessions 面板完全不可读。
- **修复**：在 `lark_client.py` 中新增带 1 小时 TTL 缓存的异步 `resolve_user_display_name`，调用飞书 Contact API 将 open_id 解析为显示名，失败时兜底返回原始 open_id 确保不阻断追踪。
- **成果**：Langfuse 用户列表显示可读的姓名，open_id 仍保存在 metadata 中供精确查询，与 nanobot 路径行为对齐。

### [#3864](https://github.com/Vispie-AI/VisPie_backend/pull/3864) feat(vio): langfuse-tracer hook for StudyX + SheSaid observability
- **日期**：2026-05-26 | **状态**：✅ 已合并
- **问题**：Vio 租户（StudyX、SheSaid）缺乏对话级可观测性，无法在 Langfuse 中追踪用户消息和工具调用链路，影响问题排查和效果分析。
- **修复**：新增 OpenClaw `langfuse-tracer` 钩子，监听 agent:bootstrap/notification/tool 事件，每条用户消息生成一条 Langfuse trace（工具调用为子 span），通过白名单仅对 studyx 和 shesaid 生效，fire-and-forget 设计不影响代理性能。
- **成果**：StudyX 和 SheSaid 对话数据可在 Langfuse 实时可视化，支持按 agent_slug/platform/chat_id 过滤分析。

### [#3832](https://github.com/Vispie-AI/VisPie_backend/pull/3832) feat: Langfuse agent eval P0
- **日期**：2026-05-25 | **状态**：✅ 已合并
- **问题**：fleet 缺 Langfuse 集成，用户反馈无法转为 trace 评分。
- **修复**：注入密钥，trace_id 串联反馈按钮，新增 DB 字段。
- **成果**：11 个机器人接入，反馈自动写分，历史数据可回填。
### [#3779](https://github.com/Vispie-AI/VisPie_backend/pull/3779) feat(amy-codex): pilot switch buttons (codex ⇄ nanobot, runtime opt-in/opt-out)
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：飞行员用户在 codex 与 nanobot 之间切换需要修改 fleet.json 并等待 PR 合并，无法实时操作。
- **修复**：在 amy-codex 和 nanobot 卡片上为飞行员添加切换按钮，通过容器间 HTTP 转发实现运行时路由切换。
- **成果**：飞行员可一键切换 AI 框架，下条消息立即生效，大幅降低 A/B 测试调试成本。

### [#3774](https://github.com/Vispie-AI/VisPie_backend/pull/3774) feat(amy-codex): expand pilot — add George Gui + Zane Wang to codex bucket
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：codex 飞行员仅 Zuocan Ying 一人，端到端测试覆盖面不足。
- **修复**：在 `fleet.json` 的 `sender_overrides` 中新增 George Gui 和 Zane Wang 的 open_id，路由至 amy-codex 容器。
- **成果**：codex 飞行员扩展至 3 人，ab_split.percent 保持为 0，其余用户不受影响。

### [#3764](https://github.com/Vispie-AI/VisPie_backend/pull/3764) feat(amy-codex): stability tuning — high effort, 300s timeout, collapsible Activity
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：飞行员首次测试"写飞书文档"时，因 180s 超时加 `xhigh` 推理耗尽预算，导致 0 次工具调用即结束。
- **修复**：将默认推理强度从 `xhigh` 改为 `high`，超时提升至 300s，Activity 区域改为可折叠面板。
- **成果**：飞书文档等多步任务可在约 60s 内完成，卡片 UX 与 nanobot 保持一致。

### [#3747](https://github.com/Vispie-AI/VisPie_backend/pull/3747) feat(amy-codex): pilot routing — Zuocan Ying → codex bucket via sender_overrides
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：ab_split.percent 设为 0 后，无法在保持其余用户走 nanobot 的同时对 codex 进行端到端测试。
- **修复**：在 `fleet.json` 的 `sender_overrides` 中添加 Zuocan Ying 的 open_id，使其绕过 ab_split 直接路由到 amy-codex。
- **成果**：飞行员可独立验证反馈按钮、Doctor 链接、飞书文档技能等所有 codex 功能，不影响生产流量。

### [#3743](https://github.com/Vispie-AI/VisPie_backend/pull/3743) feat(amy-codex): feedback buttons + Doctor link + feishu-doc skill (parity gaps 1-3)
- **日期**：2026-05-22 | **状态**：✅ 已合并
- **问题**：30% A/B 测试期间发现 codex 分桶缺少反馈按钮、Activity Doctor 链接和飞书文档技能，与 nanobot 存在明显功能差距。
- **修复**：移植 `build_feedback_buttons`、`build_trace_debug_footer`，并在 Dockerfile 中集成 feishu-doc Node 技能及对应环境变量。
- **成果**：codex 分桶与 nanobot 卡片功能达到同等水平，具备重新启动 A/B 测试的前置条件。
### [#3725](https://github.com/Vispie-AI/VisPie_backend/pull/3725) feat(amy-codex): Day 6 — 30% A/B cutover + post-verify + RUNBOOK
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：Day 1-5管道全部合并部署后，需正式开启A/B流量并建立观测与回滚机制。
- **修复**：将ab_split.percent从0调整为30，新增后验证脚本amy_codex_post_verify.py与运维手册RUNBOOK.md。
- **成果**：30%真实Amy流量路由至codex桶，A/B实验正式启动，具备一键回滚能力。

### [#3724](https://github.com/Vispie-AI/VisPie_backend/pull/3724) feat(amy-codex): Day 5 — daily judge + followup detector + dashboard doc
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：A/B两桶的回复质量缺乏自动化评判与用户跟进行为检测，无法支撑SPEC D.2/D.3层评估。
- **修复**：新增独立可cron运行的每日Gemini评判脚本、5分钟跟进检测脚本及Langfuse仪表盘文档。
- **成果**：评估管道Layer 2/3就绪，可按天积累judge数据对比两桶回复质量。

### [#3722](https://github.com/Vispie-AI/VisPie_backend/pull/3722) feat(amy-codex): Day 4 — Langfuse tracing on both buckets
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：A/B两桶缺乏统一的可观测性，无法在同一Langfuse实例中对比延迟、成本与错误率。
- **修复**：amy-codex新增langfuse_client封装及webhook追踪，amy-nanobot的LangfuseHook增加桶参数，均向同一自托管Langfuse v3写入追踪数据。
- **成果**：两桶Trace同步上报，运维可在Langfuse中进行并排对比分析。

### [#3720](https://github.com/Vispie-AI/VisPie_backend/pull/3720) feat(amy-codex): Day 3 — amy-gateway ab_split + nanobot bucket footer
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：A/B路由逻辑尚未在网关实现，nanobot桶也缺少桶标签，无法对用户透明展示所在桶。
- **修复**：amy-gateway基于SHA1哈希实现确定性A/B分桶路由，nanobot回复卡片渲染桶Footer（开关默认关闭）。
- **成果**：Day 3管道就绪，ab_split开关可一行配置切换，两桶均有可视化桶标签。

### [#3718](https://github.com/Vispie-AI/VisPie_backend/pull/3718) feat(amy-codex): Day 2 — MCP memory_search + Amy workspace + identity context
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：amy-codex缺少记忆检索能力、Amy工作区文件访问及身份上下文注入，无法复现nanobot的核心对话能力。
- **修复**：通过官方Python SDK接入MCP memory_search，只读挂载Amy工作区至/amy-workspace，并将SOUL/USER/DAO等身份上下文注入到codex提示词前缀。
- **成果**：codex桶具备记忆、工作区访问与身份感知能力，Day 2里程碑完成。

### [#3691](https://github.com/Vispie-AI/VisPie_backend/pull/3691) feat(amy-codex): Day 1 — /lark/webhook A/B bucket target
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：amy-codex容器尚不具备接收Lark Webhook事件的能力，无法作为A/B实验的目标端点。
- **修复**：新增POST /lark/webhook端点，立即ACK后通过BackgroundTask异步处理，含bot自循环过滤、幂等消息ID检测及桶Footer标注。
- **成果**：amy-codex可独立接收并处理Lark事件，Day 1零流量安全就绪，经代码审查后加固7项问题。
### [#3595](https://github.com/Vispie-AI/VisPie_backend/pull/3595) feat(amy-codex): show reasoning effort in shadow panel label
- **日期**：2026-05-20 | **状态**：✅ 已合并
- **问题**：操作人员无法从Lark卡片直观看出Amy Codex影子回答使用了哪个推理强度档位。
- **修复**：在Lark影子卡片标签中展示当前`reasoning_effort`档位（如xhigh/high/medium等）。
- **成果**：操作人员可一眼判断Codex影子答案的推理强度来源，提升问题排查效率。

### [#3594](https://github.com/Vispie-AI/VisPie_backend/pull/3594) feat(amy-codex): expose reasoning_effort env, default xhigh
- **日期**：2026-05-20 | **状态**：✅ 已合并
- **问题**：Amy Codex缺少推理强度开关，无法灵活控制Codex CLI在框架对比阶段的推理深度。
- **修复**：新增`AMY_CODEX_REASONING_EFFORT`环境变量，支持six档位（none到xhigh），默认值为xhigh。
- **成果**：Codex CLI代理可以最高推理强度运行Phase 1对比，操作人员也可按需降低档位节省资源。

### [#3559](https://github.com/Vispie-AI/VisPie_backend/pull/3559) feat(amy-codex): reuse nanobot's Codex OAuth token via on-disk translation
- **日期**：2026-05-19 | **状态**：✅ 已合并
- **问题**：amy-codex 需要独立的 device-auth 流程，且两端共享刷新令牌存在 OAuth 竞争导致 401 错误。
- **修复**：容器启动及每次 /run 调用时自动将 nanobot 的 OAuth 格式转换为 Codex CLI 原生格式，并将 last_refresh 置为当前时间阻止 CLI 自行刷新。
- **成果**：amy-codex 复用 nanobot 的已刷新令牌，端到端 smoke test 首次成功返回真实模型响应。

### [#3545](https://github.com/Vispie-AI/VisPie_backend/pull/3545) feat(amy-codex): Codex CLI framework shadow alongside DeepSeek
- **日期**：2026-05-19 | **状态**：✅ 已合并
- **问题**：现有 shadow 仅替换 LLM 提供商，无法对比 Codex CLI 框架本身的 agent 行为与 nanobot 框架的差异。
- **修复**：新增 amy-codex sidecar 容器（FastAPI + codex exec），并在 nanobot_server.py 中接入独立 shadow 触发门，支持与 DeepSeek shadow 并行运行。
- **成果**：可在相同用户消息下同时运行 Codex CLI 与 nanobot 框架的 shadow 对比，Lark 卡片展示双路 shadow 面板。
### [#3450](https://github.com/Vispie-AI/VisPie_backend/pull/3450) feat(amy): Lark open_id 解析为显示名
- **日期**：2026-05-18 | **状态**：✅ 已合并
- **问题**：Langfuse User 标签显示原始 open_id，无法识别具体用户。
- **修复**：新增含 TTL 缓存的解析器，将 open_id 映射为「姓名(ou_短码)」，失败回退原值。
- **成果**：Langfuse 用户标签变为可读，API 故障时追踪写入不中断。

### [#3429](https://github.com/Vispie-AI/VisPie_backend/pull/3429) feat(amy): wire LangfuseHook into nanobot agent loop + fix pkg install
- **日期**：2026-05-17 | **状态**：✅ 已合并
- **问题**：第一阶段仅添加脚手架，Langfuse 未接入 agent 循环，且 Dockerfile 缺少依赖包。
- **修复**：新增 LangfuseHook 并接入 Lark 消息处理器，修复 Dockerfile 中 langfuse 包未安装问题。
- **成果**：每次 LLM 调用均生成含 user_id/session_id 的 trace，设置三个环境变量即可启用，不影响其余 12 个 bot。

### [#3428](https://github.com/Vispie-AI/VisPie_backend/pull/3428) feat(amy): add Langfuse v2 self-host scaffold for LLM observability
- **日期**：2026-05-17 | **状态**：✅ 已合并
- **问题**：Amy nanobot 缺乏 LLM 调用可观测性，无法追踪 Prompt 数据与 token 成本。
- **修复**：引入 Langfuse v2 自托管 scaffold，部署双容器服务栈并添加无副作用初始化模块。
- **成果**：未配置环境变量时完全无操作，合并至主线不影响生产，为第二阶段埋点奠定基础。

### [#3122](https://github.com/Vispie-AI/VisPie_backend/pull/3122) feat(vio-gateway): auto-register chat_route on first ISV cross-app webhook
- **日期**：2026-05-09 | **状态**：✅ 已合并
- **问题**：ISV 机器人可加入任意群组，运营无法提前在 `chat_routes` 中枚举所有 `chat_id`，首条消息因无路由而静默丢弃。
- **修复**：首次收到未知 `chat_id` 的 ISV webhook 时，根据 `app_id` 自动匹配代理并 UPSERT 路由记录，成功后热更新内存缓存。
- **成果**：ISV 新群组无需手动 SQL，机器人邀入后首条 @消息即可自动触发回复，10 项新测试全部通过。

### [#3046](https://github.com/Vispie-AI/VisPie_backend/pull/3046) feat(auto-amy): FallbackLLMProvider Lark alert + cost-report fallback row
- **日期**：2026-05-07 | **状态**：✅ 已合并
- **问题**：`FallbackLLMProvider` 切换至 Bedrock 备用路径时无任何实时告警，每日约 28 次降级调用（~$15/天）完全不可见。
- **修复**：新增每主模型 30 分钟冷却期 Lark 告警，并在 `usage_events` 中标记 `triggered_by=primary_failure` 以供成本报告统计。
- **成果**：降级事件实时可见，成本报告新增 Fallback 行，12 项新单元测试全部通过。

### [#3041](https://github.com/Vispie-AI/VisPie_backend/pull/3041) feat(auto-amy): wire UsageMeter for Codex OAuth — token usage only
- **日期**：2026-05-07 | **状态**：✅ 已合并
- **问题**：`OpenAICodexProvider` 缺少用量上报链路，每日 1500+ 次 Codex 调用在 `usage_events` 中完全不可见，成本报告严重低估。
- **修复**：`consume_sse` 解析 usage 字段，`_emit_codex_usage()` 以 `provider=openai_codex_oauth` 写入用量事件，成本报告新增 Codex token 明细行。
- **成果**：Codex 调用量数据入库，成本卡显示真实 token 用量，54 项现有测试全部通过。

### [#2964](https://github.com/Vispie-AI/VisPie_backend/pull/2964) feat(nanobot): session-aware memory tier loading (DM/group isolation, P1)
- **日期**：2026-05-06 | **状态**：✅ 已合并
- **问题**：nanobot 在 group 会话冷启动时也加载 `MEMORY.md` 等 DM-only 私有 memory，曾导致私人信息泄漏到群（三类 memory 污染案例之一）。
- **修复**：新增 `system_context.py`，按 channel type 选择 tier —— DM 加载 base+MEMORY.md+USER_MEMORY，group 仅 base，unknown 失败关闭；与 OpenClaw `session-memory-isolation` hook 对齐。
- **成果**：DM/group memory 结构性隔离，关闭一例 memory 污染来源；附 reset_caches 支持单测。

### [#2961](https://github.com/Vispie-AI/VisPie_backend/pull/2961) feat(nanobot): active memory_search tool with chat scope (P0 follow-up to #2741)
- **日期**：2026-05-06 | **状态**：✅ 已合并
- **问题**：PR #2741 关掉 passive RAG memory injection 后 nanobot 失去语义召回能力，只能 grep 做精确匹配，老的"active search tool to follow"承诺一直没兑现。
- **修复**：新增 `memory_search(query, scope, limit)` 工具调 Insforge pgvector，默认 `scope="current_chat"` 用 chat_id 过滤，`"all"` 显式跨 chat；agent loop 通过 `_set_tool_context` 注入 channel/chat_id。
- **成果**：agent 重获语义 memory 召回且默认按 chat 隔离，SKILL.md 教学何时用 memory_search vs grep；保留写侧 namespace 隔离与 hybrid 检索作为后续工作。

### [#2735](https://github.com/Vispie-AI/VisPie_backend/pull/2735) feat(shadow-judge): upgrade judge model to gemini-3-pro-preview
- **日期**：2026-05-01 | **状态**：✅ 已合并
- **问题**：Shadow Arena使用gemini-2.5-flash评判，频繁产生winner:error，判决质量低。
- **修复**：将公平裁判模型从gemini-2.5-flash升级为gemini-3-pro-preview。
- **成果**：判决质量提升，error率降低，A/B对比结果更具参考价值。

### [#2657](https://github.com/Vispie-AI/VisPie_backend/pull/2657) feat(vio-gateway): app_ticket fan-out for ISV nanobot tenants (vio-isv-lark PR3/3)
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：gateway `parseLarkWebhook` 无 chat_id 时把 `app_ticket` 事件落入 unknown 分支静默丢弃，ISV token chain 断裂。
- **修复**：新增 app_ticket 识别分支，按 `app_id` 扇出到所有匹配的 ISV nanobot 租户容器；ticket 由 PR1 在容器侧原子持久化。
- **成果**：cli_a939bf store app + 未来 ISV 安装企业的 token chain 解锁，gateway 9/9 node:test 通过。

### [#2653](https://github.com/Vispie-AI/VisPie_backend/pull/2653) feat(vio-gateway): Lark raw-body + sig header passthrough (vio-isv-lark PR2/2)
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：gateway `JSON.stringify(body)` 重序列化破坏 `sha256(timestamp+nonce+verification_token+body)` 校验，ISV nanobot 无法验签；"未配置"兜底回复会污染不属于本网关的 ISV 群。
- **修复**：Lark 路径改用 `incomingRawBody` 原字节转发并强制要求；passthrough `x-lark-request-timestamp/-nonce/-signature` headers；兜底回复加 `body.header.app_id === LARK_APP_ID` 守卫；重构 `proxyToAgent` 到 `lib/proxy.js` 工厂方便单测。
- **成果**：cli_a939bf store-app webhook 可在 ISV 容器完成 HMAC 校验；老 OpenClaw vizzy-lark + manus-nanobot 零回归（无 `LARK_VERIFICATION_TOKEN` 时跳过验签）。

### [#2648](https://github.com/Vispie-AI/VisPie_backend/pull/2648) feat(lark): ISV mode for store-app token chain (vio-isv-lark PR1/2)
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：Vio 要接 Lark store app（cli_a939bf）做 ISV 多租户分发，缺 `app_id+secret+app_ticket → app_access_token → tenant_access_token` 的 token chain。
- **修复**：`lark/client.py` 新增 `LARK_APP_TYPE=isv` 路径，`app_ticket` 原子写入 `/data/state/lark_app_ticket.json` 防容器重启锁死；`tenant_key` 通过 ContextVar 流转保持 caller 签名不变；`/webhook` 加 app_ticket 事件 + tenant_key 注入 shim；`LARK_DOMAIN` env 驱动。
- **成果**：mitchell+amy+eva+11 skin-bots+manus-nanobot SelfBuild 零回归；store-app ISV 接入容器侧 token chain 完成，配合 PR #2653 完成端到端；SPEC 经 Codex 4 轮 review 抓出 14 个真 bug。

### [#2634](https://github.com/Vispie-AI/VisPie_backend/pull/2634) feat(shadow): Gemini 2.5 Flash judge + DeepSeek shadow A/B
- **日期**：2026-04-29 | **状态**：✅ 已合并
- **问题**：原公平评判器使用 DeepSeek-chat 能力有限，需切换至更强模型并恢复 DeepSeek shadow 流。
- **修复**：将评判器切换为 Gemini 2.5 Flash，并将 DeepSeek shadow 接入 A/B 评判管道。
- **成果**：评判质量提升，DeepSeek shadow A/B 测试机制完善，多模型对比能力增强。

### [#2587](https://github.com/Vispie-AI/VisPie_backend/pull/2587) feat(github-webhook): PR group commit cards — replace Zapier
- **日期**：2026-04-28 | **状态**：✅ 已合并
- **问题**：Zapier 试用到期不续，每次 master squash-merge 给 PR group 发"Back-end Prod New Commit"卡片这条能力要内置替换。
- **修复**：复用 `/api/v1/webhooks/github/push` 端点新增 `_send_pr_group_commit_cards`，从 `INTERN_MAP` 解析 author 做 `<at>` mention，按 `PR_NOTIFY_BRANCH` 白名单触发，失败兜底不重抛防 GitHub 重试双写 Bitable。
- **成果**：master 每个 squash 合并自动发 commit 卡片到 PR group `oc_05471855...`，完全脱离 Zapier；同时新增 4 个环境变量配置入口。

### [#2566](https://github.com/Vispie-AI/VisPie_backend/pull/2566) feat(amy): show trace_id in shadow panels for log correlation
- **日期**：2026-04-28 | **状态**：✅ 已合并
- **问题**：禁用 OpenClaw shadow (#2527) 后 DeepSeek shadow panel 不显示 trace_id，运维只能靠时间戳猜 trace 来 `docker logs amy-nanobot | grep <trace>` 做关联。
- **修复**：`auto-amy/lark/cards.py::_append_shadow` 在 panel content 开头 prepend `` `trace={trace_id}` ``，仅当 `shadow.get("trace_id")` 有值时加，缺失 silent fallthrough。
- **成果**：DeepSeek + 未来任何 shadow source 自动显示 trace_id，跟老 OpenClaw shadow panel 风格一致；93 个相关测试 pass。

### [#2522](https://github.com/Vispie-AI/VisPie_backend/pull/2522) feat(amy): DeepSeek shadow v2 — full sandboxed AgentLoop with tools
- **日期**：2026-04-26 | **状态**：✅ 已合并
- **问题**：v1 的 DeepSeek shadow 是单轮对话且无工具调用，与 Bedrock AgentLoop 的对比不公平。
- **修复**：v2 为 DeepSeek 提供与 Bedrock 相同工具集的沙箱 AgentLoop，使用独立临时目录和独立 MessageBus 屏蔽对外输出。
- **成果**：82 个测试通过，DeepSeek shadow 现可进行多轮工具调用，费用自动计入每日/周/月报告。

### [#2514](https://github.com/Vispie-AI/VisPie_backend/pull/2514) feat(amy): DeepSeek V4-Pro shadow panel — v1 single-turn
- **日期**：2026-04-26 | **状态**：✅ 已合并
- **问题**：要在 Amy 主答之外影子运行 DeepSeek V4-Pro 做 A/B 对比，并把 cost 接入日/周/月报表。
- **修复**：新增 `🔬 Shadow: deepseek-v4-pro` collapsible panel，in-process 同步调 DeepSeek，结果走老 `/shadow-result/{trace_id}` 管线无需改卡片渲染；`track_llm_call(provider="deepseek", metadata.is_shadow=True)` 自动拆 shadow vs primary 花费；默认 OFF，仅 amy-nanobot 通过 `DEEPSEEK_SHADOW=true` 开启。
- **成果**：v1 single-turn 验证端到端管线；13 fleet 共用镜像但其他 12 个容器短路；7 新+70 老测试全过；v2 sandboxed AgentLoop 留作 follow-up。

### [#2500](https://github.com/Vispie-AI/VisPie_backend/pull/2500) feat(auto-amy): weekly + monthly cost reports
- **日期**：2026-04-26 | **状态**：✅ 已合并
- **问题**：cost report 只有日报（#2355），缺乏 7d/30d 周月汇总，用户与运维要靠人工跑 SQL 估算。
- **修复**：CLI 新增 `--report-type {daily,weekly,monthly}`，`REPORT_TYPE_DEFAULTS` 表驱动 since_hours/template/chart 可见性，新增 `_render_daily_bar_chart` 与 `_window_label` 显示 "Today"/"Last 7 days"/"Last 30 days"，30d projection 通用化。
- **成果**：周报蓝（5/9 deploy）/月报绿同管线产出，daily 行为零变化；README 列三套 cron + 故障排查；新增 21 测试。

### [#2395](https://github.com/Vispie-AI/VisPie_backend/pull/2395) feat(monitoring): extend liveness monitoring to Vio (dynamic + rollup)
- **日期**：2026-04-23 | **状态**：✅ 已合并
- **问题**：存活监控仅覆盖 Amy 服务，Vio 多租户平台（22+ 容器）缺乏监控保障。
- **修复**：将存活监控扩展至 Vio，新增 vio-gateway 及所有租户容器的动态检测。
- **成果**：Amy 和 Vio 均纳入统一存活监控，多服务健康状态汇总可见。

### [#2379](https://github.com/Vispie-AI/VisPie_backend/pull/2379) feat(auto-amy): track Gemini + Nova Micro + embedding costs
- **日期**：2026-04-22 | **状态**：✅ 已合并
- **问题**：Bedrock已追踪费用，但Gemini、Nova Micro、嵌入模型三条调用路径的成本未统计。
- **修复**：为Gemini视频分析、Nova Micro视频理解及Titan嵌入模型分别接入费用追踪。
- **成果**：LLM全链路成本实现完整监控，不再存在未追踪的模型调用盲区。

### [#2355](https://github.com/Vispie-AI/VisPie_backend/pull/2355) feat(auto-amy): daily API cost report → Lark webhook
- **日期**：2026-04-21 | **状态**：✅ 已合并
- **问题**：Amy 成本追踪管道已具备数据采集能力，但缺乏自动汇总与推送机制，团队无法及时感知 API 费用。
- **修复**：新增定时任务聚合 usage_events 中过去 24h 及 7d 数据，渲染为 Lark 卡片并推送至运营 webhook。
- **成果**：团队每日自动收到全舰队 API 成本报告，成本追踪反馈闭环正式形成。

### [#2354](https://github.com/Vispie-AI/VisPie_backend/pull/2354) feat(auto-amy): extend UsageMeter to full fleet (13 agents + amy + eva)
- **日期**：2026-04-21 | **状态**：✅ 已合并
- **问题**：Mitchell 成本追踪验证通过后，其余 13 个 fleet agent 及 amy、eva 仍未接入 UsageMeter。
- **修复**：将相同的 LLM 调用采集管道扩展至全部 fleet agent，统一上报至 usage_events 表。
- **成果**：全舰队所有 LLM 调用均被记录，为每日成本报告提供完整数据来源。

### [#2351](https://github.com/Vispie-AI/VisPie_backend/pull/2351) feat(auto-amy): wire Mitchell Bedrock calls into UsageMeter
- **日期**：2026-04-21 | **状态**：✅ 已合并
- **问题**：UsageMeter、usage_events schema 及 POST 事件接口均已就绪，但 Mitchell 的 Bedrock 调用从未向其发送事件。
- **修复**：在 Mitchell 的 Bedrock 调用路径中接入 UsageMeter，实现 LLM 用量事件的自动上报。
- **成果**：Mitchell 生产环境 LLM 调用开始产生 usage_events 记录，成本追踪管道正式打通。

### [#2241](https://github.com/Vispie-AI/VisPie_backend/pull/2241) feat(daily-report): 将 Amy Liveness 集成至 George AI 日报卡片
- **日期**：2026-04-18 | **状态**：✅ 已合并
- **问题**：日报卡片仅有应用层指标（技能调用、会话健康），无法反映 Amy 容器本身的存活状态，导致低流量误读。
- **根因**：`amy-liveness.sh` 每 5 分钟探测一次，数据已入库，但日报渲染层未消费。
- **修复**：新增独立模块 `infra_health.py`，查询 `monitoring_probe_results` 并在卡片顶部渲染 `🛡️ Infra` 块；健康时单行展示，发生故障时自动展开事件详情；通过环境变量 `REPORT_INFRA_HEALTH=1` 暗启动。加权可用率 `(healthy + 0.5×degraded) / total`，≥2 连续异常才判定事件。
- **成果**：19 个单元测试全通过；日报卡片可一眼区分"业务平静"与"容器宕机"，信息误导率显著降低。

### [#2227](https://github.com/Vispie-AI/VisPie_backend/pull/2227) feat(monitoring): 基于 liveness 的告警器 + 持久化去重
- **日期**：2026-04-17 | **状态**：✅ 已合并
- **问题**：旧 e2e 合成探针设计缺陷导致 99.97% 误报（7002 次超时 / 2 次健康）；模块级 `_dedup` dict 在 Prefect 每次 tick 进程重启后清空，30 分钟冷却从未生效，每 15 分钟发 5 张告警卡片造成告警风暴。
- **根因**：探针信号不可靠；告警去重依赖内存状态，无法跨进程持久化。
- **修复**：重写为基于 liveness 探针的 4 条规则（R1 infra_down、R2 process_missing、R3 high_error_rate、R4 liveness_silent）；去重改用数据库 UPSERT（依赖 #2226 的 `monitoring_alert_dedup` 表）。27/27 单元测试通过。
- **成果**：告警误报率大幅降低，冷却窗口跨进程生效，监控可靠性质的提升。

### [#2226](https://github.com/Vispie-AI/VisPie_backend/pull/2226) feat(monitoring): 新增 monitoring_alert_dedup 表（迁移）
- **日期**：2026-04-17 | **状态**：⚠️ 已关闭（未合并）
- **内容**：为持久化告警去重状态创建 `monitoring_alert_dedup` 表，作为 #2227 的前置依赖。复合主键 `(agent_name, platform, rule)` 使 UPSERT 语义简洁。
- **备注**：该 PR 已关闭，相关功能通过 #2227/2228 等后续 PR 覆盖。

### [#2177](https://github.com/Vispie-AI/VisPie_backend/pull/2177) feat(alerter): 每 15 分钟合成健康检查告警流
- **日期**：2026-04-16 | **状态**：✅ 已合并
- **内容**：新增 `flows/synthetic_health_alert/` Prefect 流，基于 `monitoring_probe_results` 表监控 Amy/Eva 端到端可用性，通过 Lark webhook 向 ops 群发告警卡片。3 条告警规则（连续超时、writer_dead、高超时率）+ 30 分钟内存去重（后由 #2227 升级为持久化）。23/23 单元测试通过。
- **成果**：建立系统健康自动监控基础设施。

### [#2174](https://github.com/Vispie-AI/VisPie_backend/pull/2174) feat(monitoring): 新增 error_reason 字段 + 删除无用索引
- **日期**：2026-04-16 | **状态**：✅ 已合并
- **内容**：删除 `monitoring_probe_results` 上两个零扫描无用索引（共节省约 1 GB 存储）；新增 `error_reason TEXT`、`error_code INT`、`error_category VARCHAR(50)` 三个可选字段，全链路透传。5 个单元测试通过。
- **成果**：监控数据具备错误溯源能力，数据库存储优化约 1 GB。

### [#2056](https://github.com/Vispie-AI/VisPie_backend/pull/2056) feat(monitoring): SLA 探针新增结构化 error_reason 追踪
- **日期**：2026-04-13 | **状态**：🔄 待合并（Open）
- **内容**：为 SLA 报告页添加错误原因上下文，让 "Amy 24h: 87%" 不再只显示数字，而是能区分 47× HTTP 503 vs 6× timeout 等具体原因。涵盖 DB 层、API 层、前端展示层完整改动。
- **备注**：PR 开放中，待审核合并。

---

## 三、文档建设（docs:）

### [#20871](https://github.com/Vispie-AI/VisPie_backend/pull/20871) style(admin): brighten the CI cost page's light-theme chart colours
- **日期**：2026-12-31 | **状态**：✅ 已合并
- **问题**：CI 成本页面在浅色主题下图表颜色偏暗，对比度不足，影响辨识度。
- **修复**：调亮浅色主题下的图表配色方案，提升视觉对比度。
- **成果**：CI 成本图表在浅色模式下更清晰易读，用户体验改善。

### [#20868](https://github.com/Vispie-AI/VisPie_backend/pull/20868) style(taplot-admin): brighter palette for GCP 费用 V2 on white
- **日期**：2026-12-31 | **状态**：✅ 已合并
- **问题**：GCP 费用 V2 页面在白色背景下配色偏暗，图表难以区分。
- **修复**：为 GCP 费用 V2 页面在白色背景下换用更明亮的调色板。
- **成果**：GCP 费用图表在白色背景下视觉层次清晰，整体美观度提升。

### [#20662](https://github.com/Vispie-AI/VisPie_backend/pull/20662) chore(monitoring): check three core entries every 5 minutes
- **日期**：2026-12-31 | **状态**：✅ 已合并
- **问题**：三个核心服务入口缺乏定期监控，异常无法及时发现。
- **修复**：新增每 5 分钟一次的核心入口健康检查配置。
- **成果**：核心服务监控频率提升，故障发现时间大幅缩短。

### [#18840](https://github.com/Vispie-AI/VisPie_backend/pull/18840) ci(devbox): run the shared account sign-in and renewal tests
- **日期**：2026-12-23 | **状态**：✅ 已合并
- **问题**：续登改动 #18797 带来 12 条测试，但测试清单未列入且 CI 环境缺少登录库，测试从未运行。
- **修复**：在现有 dsh 检查任务中新增步骤，安装登录库并运行账号保存、续登及 quota-pool 相关测试。
- **成果**：合计新增 50+ 条测试进入 CI，续登改动今后无法在绿灯下悄悄引入回归。

### [#18335](https://github.com/Vispie-AI/VisPie_backend/pull/18335) ci: 补齐 #17991 的 GKE 正式开关，分批接入 15 项只读 PR 检查
- **日期**：2026-12-20 | **状态**：🔀 待合并
- **问题**：现有 GKE 开关只支持单个 PR 编号，无法按组启用新增的 15 项只读 PR 检查。
- **修复**：在 #17991 基础上补充分组开关配置，将 14 项普通检查与后端镜像构建分开控制，默认关闭不影响发布。
- **成果**：草稿已提交待限定试跑，正式开关均需手动启用，不自动合并。

### [#18331](https://github.com/Vispie-AI/VisPie_backend/pull/18331) test(ci): isolated Taplot and Devbox queue comparison (do not merge)
- **日期**：2026-12-20 | **状态**：🚫 已关闭
- **问题**：需要对比普通 PR 检查与有界队列在 Taplot 和 Devbox 中的执行差异。
- **修复**：创建临时测量 PR，验证只读保护扫描和预览构建输入，不申请审批、不发布生产。
- **成果**：测量完成后 PR 已关闭，试验数据仅供参考，无任何生产改动。

### [#18328](https://github.com/Vispie-AI/VisPie_backend/pull/18328) ci: isolate P0 cost trials and preflight P1 review and release work
- **日期**：2026-12-20 | **状态**：🔀 待合并
- **问题**：CI 存在无效运行消耗计费分钟，包括重复拉取代码、等待过期审批等问题。
- **修复**：隔离 P0 成本试验，预备 P1 评审与发布流程，三项按需启用，默认保持原路径不变。
- **成果**：通过 535 项工作流测试，预计可节省约 $21-25/月，仍需完整账单验证后确认。

### [#17991](https://github.com/Vispie-AI/VisPie_backend/pull/17991) ci: pilot GKE scope and verdict jobs, guard temporary macOS pushes on demand
- **日期**：2026-12-17 | **状态**：🔀 待合并
- **问题**：现有CI大量使用GitHub托管运行器，macOS分钟费用较高，Linux汇总作业调度存在Pod翻倍问题。
- **修复**：试点GKE运行器承接Linux选测，新增macOS单次推送检查门卫，将汇总队列移至独立命名空间并限制运行器对象。
- **成果**：两条GKE选测均已通过，删除试跑变量后现有配置不变，估算每月可节省约32美元，暂缓扩大等待进一步验证。
### [#17429](https://github.com/Vispie-AI/VisPie_backend/pull/17429) perf(ci): parallelize devbox web-gateway & roster-db jobs and skip roster-db for isolated admin_qa changes
- **日期**：2026-12-14 | **状态**：🔀 待合并
- **问题**：Devbox PR CI 串行执行 roster-db 任务（约 12 分钟）和 3 个 web-gateway 分片，导致整体 CI 耗时过长。
- **修复**：roster-db 拆为 3 个并行 matrix 任务，web-gateway -race 分片从 3 增至 6，仅改 admin_qa 文件的 PR 跳过 roster-db。
- **成果**：CI 单次运行耗时显著缩短，测试覆盖率保持不变，新增 unittest 确保 admin_qa 文件不触碰 Postgres。

### [#17356](https://github.com/Vispie-AI/VisPie_backend/pull/17356) refactor(taplot-admin): declutter Quality › Model eval UI — runs first, collapsible launch bar, compact 5-col watch queue with search & top-8 cap
- **日期**：2026-12-12 | **状态**：✅ 已合并
- **问题**：模型评测页内容密集，历史评测结果被目录行推挤到屏幕下方，操作流程不直观。
- **修复**：将已有评测记录提至页首，启动栏改为可折叠抽屉，新模型监控队列压缩为 5 列并限制初始显示 Top 8。
- **成果**：核心评测工作流在首屏即可完整浏览，页面信息密度显著降低，扫描效率提升。
### [#16331](https://github.com/Vispie-AI/VisPie_backend/pull/16331) perf(game-teardown-eval): parallelize GCS collection with versioned object cache
- **日期**：2026-12-03 | **状态**：✅ 已合并
- **问题**：超 25 款游戏时拆解看板频繁超时，多章节 GCS 包因字母截断丢失超 10 个档案文件。
- **修复**：引入版本键 GCS 对象缓存、有界线程池（6 游戏并行），并将 `MAX_GCS_DOSSIERS` 从 10 升至 24。
- **成果**：热缓存运行降至 16s，29 款纯 GCS 游戏全部评分 100.0% A 级，零采集失败。
### [#14710](https://github.com/Vispie-AI/VisPie_backend/pull/14710) One card a day for the deploy-started Taplot patrols, and only for product changes
- **日期**：2026-11-24 | **状态**：✅ 已合并
- **问题**：Taplot 部署巡检每次触发都发一张 Lark 卡片，两天半内累计 43 条消息，绝大多数显示无异常，严重干扰群组信息。
- **修复**：新增每日单卡机制，同一天的巡检结果追加到同一张卡片；仅在发现问题且非重复时单独告警；并对部署工作流增加路径过滤，仅针对影响用户的代码变更触发巡检。
- **成果**：巡检消息量从每次部署一条降为每天一张汇总卡片，信噪比显著提升，真正有问题时仍及时告警。
### [#14551](https://github.com/Vispie-AI/VisPie_backend/pull/14551) Stop false alarms from the deploy-started Taplot patrol
- **日期**：2026-11-22 | **状态**：✅ 已合并
- **问题**：部署后巡检误报剧目失败。
- **修复**：各环境用自身 catalog 选剧，媒体错误仅计本剧，交互改坐标点击。
- **成果**：Staging/Prod 均通过，虚假告警清零。

### [#14333](https://github.com/Vispie-AI/VisPie_backend/pull/14333) Tell the patrol group what a deploy-started patrol found
- **日期**：2026-11-20 | **状态**：✅ 已合并
- **问题**：部署触发的巡检结果只写入了主机日志，团队无法在 Lark 群里实时看到。
- **修复**：新增 `notice.py`，在每次巡检结束后构建并发送摘要消息到巡检群，支持幂等去重。
- **成果**：团队可在 Lark 群实时收到每次部署后的巡检报告，已通过 14 个单元测试验证。

### [#14331](https://github.com/Vispie-AI/VisPie_backend/pull/14331) Start the Taplot patrol from a deploy
- **日期**：2026-11-20 | **状态**：✅ 已合并
- **问题**：Taplot 部署成功后只能等待定时调度，无法立即对当次构建执行巡检。
- **修复**：在 staging 与 prod 的部署 workflow 中添加 `notify-patrol` 任务，通过 Pub/Sub 在部署后触发巡检脚本。
- **成果**：巡检现在随每次 Taplot 部署自动启动，实测 5 个剧本全部通过，首帧时间 1.7–2.6 秒。
### [#14095](https://github.com/Vispie-AI/VisPie_backend/pull/14095) docs(devbox): record devbox-zuocan as e2-standard-8
- **日期**：2026-11-19 | **状态**：🔀 待合并
- **问题**：devbox-zuocan 机型记录未更新，不反映实例已扩容的实际规格。
- **修复**：更新 Devbox 名册，将 devbox-zuocan 记录为 e2-standard-8，与 devbox-george 保持一致。
- **成果**：文档与实际配置一致，8 核 31GB 可满足 Taplot 三浏览器并行巡检需求，避免伪失败误报。

### [#13948](https://github.com/Vispie-AI/VisPie_backend/pull/13948) Qualify Taplot patrol on the owner's Devbox
- **日期**：2026-11-19 | **状态**：🔀 待合并
- **问题**：Taplot 巡检任务需在指定 Devbox 上使用专属 GKE 和 Device Farm 权限进行资质验证。
- **修复**：新增 owner-access/run-qualification.sh，配置 GKE 联合认证和独立 Device Farm 角色，限定资源访问范围。
- **成果**：devbox-zuocan 完成三端巡检资质验证，并发布含失败截图的独立 Lark 报告。
### [#13631](https://github.com/Vispie-AI/VisPie_backend/pull/13631) test(taplot): recognize both iOS scrubber layouts in the patrol
- **日期**：2026-11-18 | **状态**：✅ 已合并
- **问题**：iOS 巡检进度条读取器无法识别播放器嵌入展开剧集信息时的全屏与浮窗两种布局。
- **修复**：通过截图几何兼容两种布局，并在缩略图不可读时回退到无障碍时钟作为测量依据。
- **成果**：iPhone App 巡检支持全屏和浮窗两种播放器布局，各阶段截图均用一致的百分比单位记录。

### [#13624](https://github.com/Vispie-AI/VisPie_backend/pull/13624) test(taplot): check timeline rewind in the daily mobile patrol
- **日期**：2026-11-18 | **状态**：✅ 已合并
- **问题**：每日手机巡检缺少对进度条回退续播的覆盖，无法自动验证拖回时间轴后能否继续正常播放。
- **修复**：新增回退续播用例，覆盖手机 Chromium、Android App 和 iOS App，并将前中后三张截图存入证据台账。
- **成果**：日报新增进度条回退检查项，巡检结果和截图链接自动写入对应日期的 Lark 文档。
### [#13601](https://github.com/Vispie-AI/VisPie_backend/pull/13601) Publish one Taplot mobile playtest document per day
- **日期**：2026-11-17 | **状态**：✅ 已合并
- **问题**：Taplot 移动端每日巡检结果缺少按北京日期独立的飞书文档，历史报告难以按日期查阅。
- **修复**：由机主 Devbox 负责创建当日独立飞书文档，测试主机记录批次完成并移除握手块；支持重放不重复发布。
- **成果**：实现按日期独立归档的巡检报告文档，全部 60 个测试通过，历史批次可溯源查看。

### [#13577](https://github.com/Vispie-AI/VisPie_backend/pull/13577) Add the store-1 Android App case to Taplot daily playtest
- **日期**：2026-11-17 | **状态**：✅ 已合并
- **问题**：Taplot 每日巡检未覆盖 Android 原生 App 在真机前台冷启动播放的验证场景。
- **修复**：在 store-1 设备上新增 Android App 冷启动巡检阶段，检查《Do Not Check Out》能否正常播到第一道题。
- **成果**：Android App 巡检结果与截图自动写入台账并归入飞书日报，全部 57 个测试通过，三端覆盖完成。

### [#13431](https://github.com/Vispie-AI/VisPie_backend/pull/13431) Publish Taplot mobile playtest daily reports to Lark
- **日期**：2026-11-17 | **状态**：✅ 已合并
- **问题**：Taplot 手机网页、Android App 和 iOS App 三端巡检结果分散，缺少统一的每日飞书日报汇总。
- **修复**：新增每日自动发布飞书日报，将三端覆盖情况、疑似问题、未完成执行和证据链接整合到同一份报告中。
- **成果**：巡检负责人可在飞书查看统一日报，重放同一日期仅保留一份，全部 46 个测试通过。

### [#13426](https://github.com/Vispie-AI/VisPie_backend/pull/13426) Add Taplot iPhone App cases to the daily playtest
- **日期**：2026-11-17 | **状态**：✅ 已合并
- **问题**：George Devbox 每日巡检未覆盖 Device Farm 真机 iPhone 上 Taplot iOS App 的核心功能验证。
- **修复**：新增 iOS App 巡检阶段，验证搜索、暂停恢复、剧情分支选择及低电量模式下的正常运行，结果写入飞书台账。
- **成果**：iOS App 巡检与截图自动归档，39 个测试全部通过，低电量模式完成后设置自动恢复。
### [#13421](https://github.com/Vispie-AI/VisPie_backend/pull/13421) ci: use ubuntu-slim for Taplot and Devbox PR scope and gates
- **日期**：2026-11-16 | **状态**：🚫 已关闭
- **问题**：Taplot 和 Devbox PR 工作流的 scope 计算及 gate 任务使用昂贵的标准 runner，GitHub Actions 费用偏高。
- **修复**：将受影响的 7 个 job 迁移至 ubuntu-slim runner，保留原有触发器、检查名称、依赖关系和 gate 断言不变。
- **成果**：每分钟费用从 $0.006 降至 $0.002，CI runner 费用降低约 67%，PR 关闭未合并。

### [#13419](https://github.com/Vispie-AI/VisPie_backend/pull/13419) docs(taplot-mobile): regress account needs OS Admin Login on the runner instance
- **日期**：2026-11-16 | **状态**：🔀 待合并
- **问题**：taplot-android-release.yml 回归测试因服务账号缺少实例级 osAdminLogin 权限，SSH 连接持续被拒绝，v1.1.0–v1.1.2 均以 skip_regression 跳过。
- **修复**：为回归服务账号在 taplot-regress-runner 实例上直接添加无条件 roles/compute.osAdminLogin 绑定，并在 README 中记录为前置条件。
- **成果**：Policy Troubleshooter 确认权限从 UNKNOWN_CONDITIONAL 变为 GRANTED，为后续完整回归测试扫清权限障碍。
### [#12844](https://github.com/Vispie-AI/VisPie_backend/pull/12844) Verify covers and actual story playback in the guest patrol
- **日期**：2026-11-12 | **状态**：✅ 已合并
- **问题**：访客巡检未对封面展示及实际 Story 播放进行验证。
- **修复**：在访客巡检中新增封面与 Story 实际播放的校验。
- **成果**：媒体播放质量纳入巡检，核心体验缺陷可被发现。

### [#12717](https://github.com/Vispie-AI/VisPie_backend/pull/12717) Verify the current Feed player as selection settles
- **日期**：2026-11-12 | **状态**：✅ 已合并
- **问题**：Feed 播放器在选中状态稳定后未进行验证。
- **修复**：在选中状态稳定后对当前 Feed 播放器执行验证。
- **成果**：播放器状态验证完善，时序相关缺陷可被捕获。

### [#12716](https://github.com/Vispie-AI/VisPie_backend/pull/12716) Check unobscured public pages in Taplot patrol
- **日期**：2026-11-12 | **状态**：✅ 已合并
- **问题**：Taplot 巡检未对无遮挡的公开页面进行检测。
- **修复**：在 Taplot 巡检中新增无遮挡公开页面的检测步骤。
- **成果**：公开页面渲染质量纳入巡检，遮挡类问题可被检出。

### [#12712](https://github.com/Vispie-AI/VisPie_backend/pull/12712) Fix guest patrol Feed and story navigation qualification
- **日期**：2026-11-12 | **状态**：✅ 已合并
- **问题**：访客巡检中 Feed 和 Story 导航判断逻辑存在缺陷。
- **修复**：修复访客巡检 Feed 与 Story 导航的资格校验逻辑。
- **成果**：导航判断准确，访客巡检结果可信度提升。

### [#12685](https://github.com/Vispie-AI/VisPie_backend/pull/12685) Cover public search and story opening in Taplot patrol
- **日期**：2026-11-11 | **状态**：✅ 已合并
- **问题**：Taplot 巡检未覆盖公开搜索及 Story 打开场景。
- **修复**：在 Taplot 巡检中新增公开搜索和 Story 打开的覆盖。
- **成果**：公开核心流程纳入巡检，回归风险进一步降低。

### [#12677](https://github.com/Vispie-AI/VisPie_backend/pull/12677) Publish scheduled Taplot patrol results through the existing Lark reporter
- **日期**：2026-11-11 | **状态**：✅ 已合并
- **问题**：Taplot 定时巡检结果未通过现有渠道发布。
- **修复**：通过现有发布渠道推送 Taplot 定时巡检结果。
- **成果**：巡检结果可统一汇聚，团队可按时获取巡检报告。

### [#12498](https://github.com/Vispie-AI/VisPie_backend/pull/12498) Alert on failed Taplot patrol executions
- **日期**：2026-11-10 | **状态**：🚫 已关闭
- **问题**：Taplot 巡检任务执行失败时缺少告警机制。
- **修复**：实现 Taplot 巡检失败时的自动告警通知。
- **成果**：失败告警上线，巡检异常可及时触达相关人员。

### [#12496](https://github.com/Vispie-AI/VisPie_backend/pull/12496) Run the existing Taplot reviewer daily as a guest
- **日期**：2026-11-10 | **状态**：✅ 已合并
- **问题**：Taplot reviewer 未以访客身份进行每日例行执行。
- **修复**：配置 Taplot reviewer 以访客身份每日自动运行。
- **成果**：访客视角巡检覆盖，潜在权限问题可被及早发现。

### [#12493](https://github.com/Vispie-AI/VisPie_backend/pull/12493) Give Taplot E2E worker a short-lived test session
- **日期**：2026-11-13 | **状态**：✅ 已合并
- **问题**：Taplot E2E worker 缺少短期测试会话，影响测试执行。
- **修复**：为 Taplot E2E worker 配置短期测试会话。
- **成果**：测试会话就绪，E2E 任务可正常运行。

### [#12489](https://github.com/Vispie-AI/VisPie_backend/pull/12489) Report Infra Amy quota and terminal failure causes accurately
- **日期**：2026-11-10 | **状态**：✅ 已合并
- **问题**：Infra Amy 配额用尽及终止失败原因上报不准确。
- **修复**：修正 Infra Amy 配额和终止失败原因的上报逻辑。
- **成果**：错误信息上报准确，运维排查效率提升。

### [#12486](https://github.com/Vispie-AI/VisPie_backend/pull/12486) Fit Infra Amy fallback requests to the backup model window
- **日期**：2026-11-10 | **状态**：✅ 已合并
- **问题**：Infra Amy 备用模型请求未对齐备用模型的可用时间窗口。
- **修复**：调整 Infra Amy fallback 请求以匹配备用模型时间窗口。
- **成果**：备用模型调用成功率提升，降级链路更加可靠。

### [#12422](https://github.com/Vispie-AI/VisPie_backend/pull/12422) Renew dedicated Taplot browser sessions
- **日期**：2026-11-10 | **状态**：🔀 待合并
- **问题**：Taplot 专属浏览器会话过期，需定期续期。
- **修复**：实现 Taplot 专属浏览器会话的自动续期机制。
- **成果**：会话持续有效，Taplot 自动化任务可稳定执行。

### [#12411](https://github.com/Vispie-AI/VisPie_backend/pull/12411) CI verification: sidebar-only change after #12409
- **日期**：2026-11-10 | **状态**：🚫 已关闭
- **问题**：#12409 合并后需对仅侧边栏改动进行 CI 验证。
- **修复**：针对仅侧边栏变更执行 CI 校验，确认流程正常。
- **成果**：CI 验证通过，侧边栏独立变更的流水线行为确认。

### [#12409](https://github.com/Vispie-AI/VisPie_backend/pull/12409) CI: skip Harness worker deployment checks for owner chat edits
- **日期**：2026-11-10 | **状态**：✅ 已合并
- **问题**：Owner 聊天相关改动触发不必要的 Harness worker 部署检查。
- **修复**：CI 配置中对 owner 聊天改动跳过 Harness worker 部署校验。
- **成果**：CI 流程精简，无关检查不再阻塞 owner 聊天类 PR。

### [#12402](https://github.com/Vispie-AI/VisPie_backend/pull/12402) Allow cloud delivery to the numbered R-007 Lark master
- **日期**：2026-11-10 | **状态**：🔀 待合并
- **问题**：云端交付无法发布到编号为 R-007 的 Lark 主文档。
- **修复**：开放云端交付对 R-007 Lark 主文档的写入权限。
- **成果**：云端交付链路打通，R-007 文档可正常接收更新。

### [#12244](https://github.com/Vispie-AI/VisPie_backend/pull/12244) Test Taplot company sessions, chat and external links
- **日期**：2026-11-08 | **状态**：🔀 待合并
- **问题**：Taplot 功能缺少公司会话、聊天及外部链接的测试覆盖。
- **修复**：Taplot 公司会话、聊天及外链功能添加端到端测试。
- **成果**：测试覆盖率提升，核心功能回归风险降低。
### [#12225](https://github.com/Vispie-AI/VisPie_backend/pull/12225) Complete cloud story source package and paired-link delivery
- **日期**：2026-11-07 | **状态**：✅ 已合并
- **问题**：云故事交付无法上传原始 ZIP 文件，且索引行仅支持写入单条来源链接，不满足源资料合同要求。
- **修复**：新增可选原始 ZIP 附件与 Door 哈希校验绑定，并允许新索引行携带两条独立来源标签及幂等令牌。
- **成果**：635 个节点套件测试全部通过，28 个文档/索引/源包专项测试通过，云故事交付链路趋于完整。

### [#12216](https://github.com/Vispie-AI/VisPie_backend/pull/12216) Use the qualified cloud document lane for unattended stories
- **日期**：2026-11-07 | **状态**：✅ 已合并
- **问题**：云故事工人在无人值守模式下无法复用已通过资质验证的文档通道进行稿件交付。
- **修复**：引入 `--story-lane` 选项，让无人值守交付复用经验证的云门身份与文档授权，默认传输保持不变。
- **成果**：628 个 Infra Amy 测试全部通过，无人值守云故事文档交付能力正式就绪。

### [#12164](https://github.com/Vispie-AI/VisPie_backend/pull/12164) Add cloud manuscript readback and append-only index receipts
- **日期**：2026-11-07 | **状态**：✅ 已合并
- **问题**：云故事任务发布稿件后，缺少全文验证及六列目录自动注册能力，需人工中继完成。
- **修复**：新增分页回读与 NFC/去空白哈希校验，支持仅追加的 Chapters/Choices 行写入及幂等重试检测。
- **成果**：625 个 Infra Amy 测试全部通过，云文档发布的可靠性与可审计性显著提升。
### [#11428](https://github.com/Vispie-AI/VisPie_backend/pull/11428) infra: prepare isolated R007 workspace without touching operations
- **日期**：2026-10-31 | **状态**：🔀 待合并
- **问题**：R007 导出与文件处理共享 Infra Amy 运营 Hand 及持久磁盘，缺乏独立隔离的工作区。
- **修复**：在不变更运行中 Hand、原生任务历史或 Android 设备的前提下，规划并生成独立的 R007 工作区提案。
- **成果**：离线规划器通过 kubectl 客户端 dry-run 验证，部署副本为零，未产生云资源费用，为后续迁移打下基础。

### [#10535](https://github.com/Vispie-AI/VisPie_backend/pull/10535) docs(amy): mark qualified meeting batch credential active
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：会议批次凭证完成资质验证后文档未及时更新，团队协作中存在信息滞后。
- **修复**：在文档中将会议批次凭证状态标记为"已激活"，同步最新验证结论。
- **成果**：文档与实际凭证状态保持一致，降低团队误操作风险。

### [#10534](https://github.com/Vispie-AI/VisPie_backend/pull/10534) ops(amy): preserve final legacy aliases on GCP tunnel
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：GCP 隧道迁移后最终遗留别名未被保留，可能导致依赖方访问中断。
- **修复**：在 GCP 隧道上保留所有最终遗留别名，确保迁移期间访问连续性。
- **成果**：遗留别名平稳过渡，依赖方无感知切换，迁移风险降低。

### [#10531](https://github.com/Vispie-AI/VisPie_backend/pull/10531) ops(amy): move the meeting batch off the retired nanobot runtime
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：会议批次任务仍运行在已退役的 nanobot runtime 上，存在稳定性隐患。
- **修复**：将会议批次任务从退役 nanobot runtime 迁移至新运行时环境。
- **成果**：会议批次任务在新运行时稳定运行，退役运行时依赖清理完成。

### [#10529](https://github.com/Vispie-AI/VisPie_backend/pull/10529) ops(amy): prepare GCP shared gateway and cron handoff
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：GCP 共享网关和 cron 任务交接准备工作尚未到位，影响后续迁移计划。
- **修复**：完成 GCP 共享网关配置和 cron 任务交接的准备工作，为正式切换奠定基础。
- **成果**：GCP 共享网关和 cron 交接就绪，基础设施迁移路径清晰。

### [#10466](https://github.com/Vispie-AI/VisPie_backend/pull/10466) ops(amy): verify legacy data recovery in isolated GCP builds
- **日期**：2026-10-21 | **状态**：✅ 已合并
- **问题**：隔离 GCP 构建环境中遗留数据恢复能力未经验证，迁移可靠性存疑。
- **修复**：在隔离 GCP 构建中执行遗留数据恢复验证，确认数据完整性和恢复可行性。
- **成果**：遗留数据恢复能力在 GCP 隔离环境中验证通过，迁移置信度提升。

### [#10356](https://github.com/Vispie-AI/VisPie_backend/pull/10356) docs(amy): document explicit native reviewer bundle activation
- **日期**：2026-10-20 | **状态**：✅ 已合并
- **问题**：安装 CI 审查依赖后还需在 Amy 配置文件中显式注册 bundle，但该步骤在发布说明中缺失。
- **修复**：在 `project_amy/amy-dsh/README.md` 补充显式 bundle 注册步骤，保留原有空闲检查和预设实例化等验证门控。
- **成果**：发布流程文档完整覆盖 bundle 注册，diff 空白检查通过，不涉及运行时代码或凭据变更。

### [#10352](https://github.com/Vispie-AI/VisPie_backend/pull/10352) docs(rea): prioritize structural adaptation and human slice testing
- **日期**：2026-10-20 | **状态**：🔀 待合并
- **问题**：REA 原流程侧重压缩比和连贯性，缺少对结构改编效果和玩家真实体验的早期验证。
- **修复**：按 R-007 将结构改编和真人切片快测置于扩量前，更新 taplot-rea 技能说明并附两部完整第一章审阅稿。
- **成果**：技能文档和参考文件同步更新，飞书审阅稿已发布，供团队在扩量前进行结构与体验验证。

### [#10082](https://github.com/Vispie-AI/VisPie_backend/pull/10082) docs(r007): persist the complete ten-minute adaptation pacing contract
- **日期**：2026-10-17 | **状态**：✅ 已合并
- **问题**：R-007批次缺少独立的改编节奏合约，用户提供的30-40分钟基准时间未被正式记录为规划输入。
- **修复**：新增独立改编节奏合约文档，规定约600秒覆盖完整改编体验，禁止提前倒计时或强制进度以达标。
- **成果**：仅两个提取指南文件变更，引擎代码、源JSON及活跃会话保持不变，Markdown检查与保护哈希均通过验证。

### [#9930](https://github.com/Vispie-AI/VisPie_backend/pull/9930) docs(amy): record completed ordinary Lark DSH cutover
- **日期**：2026-10-15 | **状态**：✅ 已合并
- **问题**：Amy 普通 Lark 入口切换至 DSH 门后，文档仍停留在仅准备阶段的旧结论。
- **修复**：将文档更新为已上线路由、不可变镜像、原始消息回复及同会话跟进的完整切换记录。
- **成果**：指南升至第 31 版并附新截图，运行时已由 PR #9928 验证，此 PR 无部署代码变更。
### [#9479](https://github.com/Vispie-AI/VisPie_backend/pull/9479) docs(amy-hub): record shared media and routine acceptance
- **日期**：2026-10-12 | **状态**：🔀 待合并
- **问题**：#9471 Hub 共享发布及验收测试缺乏正式记录。
- **修复**：补录发布详情及十项原生模型测量，完成 Hub 会话与 QA 回读验证。
- **成果**：8 个叠加文件已验证；MP4 播放问题待跟进，无产品代码变更。

### [#9471](https://github.com/Vispie-AI/VisPie_backend/pull/9471) Amy Hub: add media generation and native request routines
- **日期**：2026-10-11 | **状态**：✅ 已合并
- **问题**：Hub缺少托管媒体生成路径，PM/日常程序仍描述已废弃的nanobot watcher和固定收件人。
- **修复**：新增单次提交的图片/视频工作流、保留原始请求的任务状态检查记录及来源范围内的原生摘要。
- **成果**：真实生成Gemini图片和Veo 4秒720p视频，原生PM创建任务清单并保留原始请求，API调用减少至2次/47861输入token。

### [#9468](https://github.com/Vispie-AI/VisPie_backend/pull/9468) docs(amy-hub): finalize common capability release evidence
- **日期**：2026-10-11 | **状态**：✅ 已合并
- **问题**：Mentor的常用能力报告仍显示消息/摘要未验收且候选未部署的旧状态。
- **修复**：更新为PR #9462合并、精确候选镜像部署及用户57秒页面验收的实际结果，补充独立读回记录。
- **成果**：11个基准报告测试通过，完整记录消息线程、合并转发、容器附件及两次有界Base摘要的验收结果。

### [#9446](https://github.com/Vispie-AI/VisPie_backend/pull/9446) docs(amy): deliver mentor capability inventory and nanobot comparison
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：需要为 Amy AGImy Hub 交付导师报告，包括技能能力清单和与旧 nanobot 的延迟对比分析。
- **修复**：梳理 153 项旧技能条目、53 个当前 Hub 技能文件，完成能力清单和 8 组 10 题延迟测量报告。
- **成果**：能力清单来源全部核查，修复前后各轮 20/20 来源审查通过，私密问答数据保留在本地。

### [#9407](https://github.com/Vispie-AI/VisPie_backend/pull/9407) Add PostHog readers while preserving the incumbent Door runtime
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：生产 Door 未注册 PostHog 和第一方游戏事件读取器，直接重建会删除 Hand 仍在使用的 7 个现有读取器。
- **修复**：以最小化 Docker 分层在不可变生产 Door 镜像上叠加两个新读取器，验证文件系统哈希后仅修改必要导入。
- **成果**：498 项 Node 检查通过，7 个原有读取器保留，候选镜像浏览器安全验证通过。

### [#9401](https://github.com/Vispie-AI/VisPie_backend/pull/9401) Pin qualified PostHog first-party Hand layer
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：需要将第一方游戏事件读取器叠加层固定到 Hand，同时保留现有 DSH、依赖项和遗留工具。
- **修复**：将 Hand 固定到在服务中的 9499 镜像上的最小第一方叠加层，添加 game-events CLI 和更新后的 PostHog 验证技能。
- **成果**：402 个会话保留完好，原生技能/读写及 game-events CLI 验证通过，隔离集群 QA 完成。

### [#9389](https://github.com/Vispie-AI/VisPie_backend/pull/9389) docs(amy-dsh): record completed shared capability acceptance
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：需要将 Amy 公共能力向共享原生 AGImy Hub 迁移的验收结果写入文档，取代原有待定状态的描述。
- **修复**：将已部署的各组件摘要、真实签名内存及 Base 写入结果、恢复的资格门控和延迟限制等信息记录至验收文档。
- **成果**：两轮各 20 题问答均通过来源审查，原生文档/评论、Base/附件和一次性计划操作验证通过。

### [#9387](https://github.com/Vispie-AI/VisPie_backend/pull/9387) build(posthog): add first-party evidence to the verified Hand
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：已验证的 Hand 需要集成第一方游戏事件读取器和原生 CLI 以支持 PostHog 数据交叉验证，但直接复制主分支会删除现有遗留读取器。
- **修复**：在精确的 9499 服务镜像上构建最小化叠加层，仅在必要锚点处扩展代理/配置文件/CLI，验证所有现有源码哈希后再修改。
- **成果**：Shell/Python 解析通过，运行时 UID、9 个读取器 Schema、遗留生命周期和缺失凭证边界均得到验证。

### [#9346](https://github.com/Vispie-AI/VisPie_backend/pull/9346) build(infra-amy): roll verified PostHog reporting skill into Hand
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：PR #9340 合并后 Hand 仍加载旧版 PostHog 技能，需要将修订后的报告技能叠加到当前服务的 Hand 镜像。
- **修复**：在精确的 9499 镜像摘要上构建小型叠加层，安装修订后的技能文件，保留现有 DSH、依赖项和遗留工具目录不变。
- **成果**：Cloud Build 成功，402 个历史会话保留，原生技能写/读及不支持结论拒绝验证通过，生产切换完成。

### [#9340](https://github.com/Vispie-AI/VisPie_backend/pull/9340) docs(infra-amy): verify Replay Vision citations before reporting
- **日期**：2026-10-10 | **状态**：✅ 已合并
- **问题**：PostHog 返回的高置信度摘要包含错误游戏引用、未解析的时间戳和不一致的录像声明。
- **修复**：更新 Infra Amy 的 PostHog 技能，在报告前暂停并验证引用场景，区分视频/录像/事件时钟，隔离不支持的声明。
- **成果**：3 项 PostHog Replay 工具测试通过，同步累计 165 积分上限，保留两个冻结队列不做替换或重跑。
### [#9127](https://github.com/Vispie-AI/VisPie_backend/pull/9127) docs(replay): cover live published package bridge upgrades
- **日期**：2026-10-08 | **状态**：✅ 已合并
- **问题**：Rockstar线上动态登记仍指向不含录屏SDK的旧版本，导致新真实回放持续为空iframe。
- **修复**：基于当前作者版本重新生成包，211个对象逐一核对仅bridge字节改变，并补充动态登记优先级和generation条件更新步骤文档。
- **成果**：211个对象MD5核对和公开index/bridge读回验证通过，合并后按授权范围切换线上登记。

### [#9125](https://github.com/Vispie-AI/VisPie_backend/pull/9125) chore(infra-amy): roll qualified PostHog Hand image
- **日期**：2026-10-08 | **状态**：✅ 已合并
- **问题**：需要将包含PostHog Replay Vision技能和135积分上限的已验证Hand镜像固定到部署清单。
- **修复**：仅更新运行时清单中的镜像摘要，保留现有环境配置、订阅默认值和单例设置。
- **成果**：Hand镜像资格验证通过，实际候选Pod列出365个历史会话并读取历史页面，135积分技能挂载验证通过。

### [#9118](https://github.com/Vispie-AI/VisPie_backend/pull/9118) docs(posthog): align pilot with approved 135-credit acceptance budget
- **日期**：2026-10-08 | **状态**：✅ 已合并
- **问题**：Replay Vision试点预算已由用户批准从120积分提升至135积分，但Amy技能和操作文档未同步更新。
- **修复**：更新Amy技能及操作/验收文档以匹配已保存的PostHog配置，采样率设为最低0.1%保持自动扫描禁用。
- **成果**：PostHog读回确认35/135积分使用情况，4个文件的纯文档变更差异审查通过。
### [#8824](https://github.com/Vispie-AI/VisPie_backend/pull/8824) Infra Amy: prepare bounded multi-platform permission delegation
- **日期**：2026-10-04 | **状态**：✅ 已合并
- **问题**：Infra Amy 缺乏多平台权限委托能力，George 无法通过自然语言向同事授予 GCP、AWS SSO、GitHub、Lark 等平台的受限权限。
- **修复**：新增多平台权限委托框架，涵盖 GCP 项目、AWS SSO、GitHub 仓库及 Lark 文档/邮箱等范围，实现发送方身份验证、角色执行、权限持久化和增量撤销。
- **成果**：通过 516 项 Door 测试、171 项 harness 测试和 118 项 CLI 桥接测试，预验证九个员工身份，未执行任何实际权限分配或付费调用。
### [#8817](https://github.com/Vispie-AI/VisPie_backend/pull/8817) chore(infra-amy): pin qualified Vercel delegation Hand
- **日期**：2026-10-03 | **状态**：✅ 已合并
- **问题**：Infra Amy 的 Hand 容器镜像未锁定到含 Vercel 委托能力的合格版本，重建后能力可能丢失。
- **修复**：将 Hand 镜像固定到 Cloud Build 产出的合格摘要，并完成 Pod 滚动更新。
- **成果**：新 Pod 以合格摘要 Running/Ready 启动，挂载技能与源哈希一致，Vercel 委托能力得以保留。
### [#8807](https://github.com/Vispie-AI/VisPie_backend/pull/8807) deploy(infra-amy): pin Hand for natural-language access requests
- **日期**：2026-10-02 | **状态**：✅ 已合并
- **问题**：#8806 合并后 Hand 镜像未更新，权限申请技能无法解析自然语言措辞。
- **修复**：将 infra-amy Hand 固定至含 permission-access 技能的新镜像摘要并验证就绪。
- **成果**：Hand 已部署并通过 13/13 自然语言场景测试，实际 George 申请待完成。

### [#8805](https://github.com/Vispie-AI/VisPie_backend/pull/8805) deploy(infra-amy): pin the access pilot Hand image
- **日期**：2026-10-02 | **状态**：✅ 已合并
- **问题**：访问 pilot 合并后 Hand 镜像未与最新权限源码保持同步。
- **修复**：将 infra-amy Hand 固定至通过 Cloud Build 验证的新镜像摘要，沙箱配置完整保留。
- **成果**：Hand 镜像已匹配访问 pilot 源码，为真实 George→Zuocan 一次性申请做好准备。
### [#8696](https://github.com/Vispie-AI/VisPie_backend/pull/8696) Remove E2E results from the ReelCraft daily report
- **日期**：2026-10-01 | **状态**：✅ 已合并
- **问题**：每日健康报告仍包含已废弃的 E2E 评估模块，报告执行时会拉取评估对象并影响卡片颜色判断。
- **修复**：移除 E2E 评估区块、已下线的 viewer 链接及相关数据来源声明，不再执行评估对象获取逻辑。
- **成果**：252 项报告测试和 19 项部署契约通过，Prefect 部署验证确认生成卡片不含 E2E 内容。
### [#8678](https://github.com/Vispie-AI/VisPie_backend/pull/8678) Retire InsForge auth bindings from Supabase deployments and protect V3 rollback
- **日期**：2026-09-30 | **状态**：✅ 已合并
- **问题**：Supabase部署仍保留InsForge认证URL并挂载其匿名密钥，同时缺乏对V3回滚到Engine V2退役前旧版镜像的防护。
- **修复**：停止在auth_provider=supabase时授予或挂载InsForge密钥及URL，并阻止生产回滚到含退役引擎的旧版提交。
- **成果**：493个部署与发布测试全部通过，Supabase部署与InsForge认证完全解耦，V3回滚安全边界得到加固。

### [#8566](https://github.com/Vispie-AI/VisPie_backend/pull/8566) Rearm deployment env guard after Engine V2 retirement
- **日期**：2026-09-30 | **状态**：✅ 已合并
- **问题**：Engine V2环境变量退役后，两个部署调用方临时开放了降级确认，需恢复安全守卫以防止未来密钥被意外移除。
- **修复**：在Staging和Prod两个部署调用方恢复confirm_env_downgrade: false配置，使未经审查的密钥移除重新失败闭合。
- **成果**：34个部署合约测试通过，环境密钥移除的失败闭合保护已全面重新启用。

### [#8564](https://github.com/Vispie-AI/VisPie_backend/pull/8564) Allow one-time removal of retired Engine V2 deployment keys
- **日期**：2026-09-30 | **状态**：✅ 已合并
- **问题**：PR #8561移除Engine V2配置后Staging部署失败，原因是现役版本仍含ENGINE_V2_*变量导致降级守卫拒绝其移除。
- **修复**：在Staging和Prod调用方明确确认此次一次性密钥移除，其余密钥移除仍受守卫保护，两端恢复false后生效。
- **成果**：34个部署合约测试通过，三个Engine V2环境变量已从Staging与Prod部署中顺利清除。

### [#8561](https://github.com/Vispie-AI/VisPie_backend/pull/8561) Retire external ReelCraft V2 Engine and legacy E2E
- **日期**：2026-09-30 | **状态**：✅ 已合并
- **问题**：V3会话仍持久化agent_core=v2元数据，新建对话可能调用已退役的外部Engine V2服务，遗留E2E工作流也在持续自动触发。
- **修复**：将V3首轮对话直接路由到Sandbox主机，跳过Engine投影读取，并移除Preview/Staging/Prod部署中所有Engine URL与token配置。
- **成果**：363个V3/E2E/部署测试及645个发布/Cloud SQL测试通过，ReelCraft V2 Engine及所有旧版E2E工作流全部退役。
### [#8404](https://github.com/Vispie-AI/VisPie_backend/pull/8404) docs(reelcraft): correct the render-capacity root-cause narrative
- **日期**：2026-09-24 | **状态**：✅ 已合并
- **问题**：运营手册错误地将视频渲染席位泄漏归因于 fal.ai 422 错误返回，与实际根因不符。
- **修复**：纠正根因描述，明确席位泄漏由"已完成但未释放"及"结果未知的渲染"两类场景造成。
- **成果**：运营文档与实际生产发现一致，准确反映两类席位泄漏场景及后续修复方向。
### [#8306](https://github.com/Vispie-AI/VisPie_backend/pull/8306) chore(reelcraft): prepare guarded Prod Cloud SQL migration (no cutover)
- **日期**：2026-09-23 | **状态**：✅ 已合并
- **问题**：ReelCraft 生产数据库需迁移至 Cloud SQL，但必须在不执行实际切换的前提下完成准备工作。
- **修复**：新增离线 Prod 部署合约、只读预检、沙箱迁移彩排适配器及三张受管证据控制表，切换门控明确拒绝首次 Prod 切换。
- **成果**：Staging 完成三张证据表迁移验证（54→57 表），Prod 迁移代码准备就绪，实际切换仍需独立满足多项门控条件。
### [#8087](https://github.com/Vispie-AI/VisPie_backend/pull/8087) [codex] Package ReelCraft V3 local development with Supabase and Preview Cloud SQL
- **日期**：2026-09-18 | **状态**：🔀 待合并
- **问题**：ReelCraft V3本地开发环境缺乏统一可复现的启动方式，各开发者需自行完成机器配置。
- **修复**：打包含Supabase认证适配器、Preview Cloud SQL启动脚本、配置模板及团队使用手册的本地开发套件。
- **成果**：开发者可通过标准化流程启动本地V3环境，113个后端及75个前端测试通过，PR草稿待团队评审合并。
### [#7939](https://github.com/Vispie-AI/VisPie_backend/pull/7939) chore(adsignal): keep retired ES runtime disabled
- **日期**：2026-09-16 | **状态**：🔀 待合并
- **问题**：生产已切换至 PostgreSQL 读取 AdSignal，但四个 ES 读取标志未默认关闭，后续部署可能意外恢复已退役的 OpenSearch 连接。
- **修复**：将四个 AdSignal ES 读取标志默认设为 false，并在所有标志禁用时从 EC2、Cloud Run、ECS 各运行入口移除 Elasticsearch 相关环境变量。
- **成果**：防止已退役 OpenSearch 域被意外重连，保留显式回滚路径，并新增 ECS 任务定义回归测试覆盖（6 项通过）。

### [#7845](https://github.com/Vispie-AI/VisPie_backend/pull/7845) [codex] Preserve Amy reminder immutable image digest
- **日期**：2026-09-14 | **状态**：✅ 已合并
- **问题**：Prefect 3.4.6将@sha256摘要解析为tag，导致云端部署注册了无效的:sha256引用而失败。
- **修复**：改用to_deployment().apply(image=...)保留预构建镜像引用原文，并在部署前校验摘要语法。
- **成果**：Amy提醒云端部署可正确使用不可变镜像摘要，保障每次发布的一致性。

### [#7837](https://github.com/Vispie-AI/VisPie_backend/pull/7837) [codex] Fix Prefect reminder credential bootstrap order
- **日期**：2026-09-14 | **状态**：✅ 已合并
- **问题**：Prefect在模块导入时缓存设置，导致Secret Manager token加载前SDK已初始化并失败。
- **修复**：将SDK/flow导入延迟至凭证引导完成后，修正credential bootstrap顺序。
- **成果**：Prefect云端认证正常，Amy需求提醒云端部署可成功注册并运行，完成已授权的云端发布。

### [#7836](https://github.com/Vispie-AI/VisPie_backend/pull/7836) [codex] Run Amy requirement reminders on Prefect Cloud
- **日期**：2026-09-14 | **状态**：✅ 已合并
- **问题**：Amy需求提醒依赖本地调度，缺乏云端持久化运行、幂等性保障和可靠的投递回执机制。
- **修复**：将任务迁移至Prefect Cloud Run V2独立部署，每日08:40上海时区执行，唯一幂等创建。
- **成果**：Amy需求提醒具备云端持久调度，31个单元测试覆盖，完整受众验证和投递回执。
### [#7585](https://github.com/Vispie-AI/VisPie_backend/pull/7585) chore(infra-amy): roll the hand manifest to 378a185b8 (door evidence bridge)
- **日期**：2026-09-06 | **状态**：🔀 待合并
- **问题**：hand manifest 镜像版本（27bf0b832）落后于线上实际版本（378a185b8），存在 HAND.md 明确禁止的环境组合。
- **修复**：将 sandbox.yaml 中 hand 镜像 tag 更新为 378a185b864256b23cb3e6c55005e1afe2c2ce24，恢复与线上 Sandbox 的一致性。
- **成果**：manifest 与线上镜像对齐，270 项 DSH 测试全部通过，回滚仅需 revert 本 PR 且不影响线上状态。

### [#7584](https://github.com/Vispie-AI/VisPie_backend/pull/7584) docs(infra-amy): record completed native retry-evidence acceptance
- **日期**：2026-09-06 | **状态**：✅ 已合并
- **问题**：PR #7582 发布后，TASK-019 双语记录未包含原生 DSH turn 验收结果及遗留问题说明。
- **修复**：在 TASK-019 中补录 PR #7582 发布记录、第 3 轮原生 DSH 会话验收详情及独立 Incident 摘要选择缺口。
- **成果**：双语验收记录完整归档，部署与监听器状态均有据可查，纯文档变更无需额外部署。
### [#7529](https://github.com/Vispie-AI/VisPie_backend/pull/7529) docs(infra-amy): qualify dedicated staging trace evidence end to end
- **日期**：2026-09-05 | **状态**：✅ 已合并
- **问题**：原生 Infra Amy/DSH 缺少 Staging Langfuse Trace 来源配置，无法区分执行错误与产品故障。
- **修复**：接入 reelcraft-staging Langfuse 项目，通过 GCP Secret 注入密钥，完成端到端 Staging Trace 读取验证。
- **成果**：30 项 JS 回归测试通过，原生调查 inc_a0edd775 完整输出中文直因解释，Staging 证据链路打通。

### [#7503](https://github.com/Vispie-AI/VisPie_backend/pull/7503) docs(infra-amy): record verified native root-cause investigation
- **日期**：2026-09-05 | **状态**：✅ 已合并
- **问题**：需记录 TASK-017 完整验收过程，涵盖 Door/Hand 上线、中断恢复及原生根因调查的全部证据。
- **修复**：发布双语 TASK-017 验收文档，记录精确事件 ID、镜像 Digest、失败历程与 258 项 DSH 测试结果。
- **成果**：原生调查产出中文直因解释，工作台与 DSH 原生界面均完成可视化验证，合规限制明确记录。

### [#7257](https://github.com/Vispie-AI/VisPie_backend/pull/7257) perf(reelcraft): fix Projects and attachment latency
- **日期**：2026-08-29 | **状态**：✅ 已合并
- **问题**：Projects 列表页面需串行 5 次分页请求（中位 2.4s），附件文件在浏览器端需两分钟以上才完成加载。
- **修复**：先返回 Mine 卡片再后台水化状态，直传附件增加字节进度条、15s 卡顿 UI 和中止传播，添加 Grafana 监控行。
- **成果**：前端 3928 个测试、后端 239 个测试均通过，Projects 列表和附件上传路径延迟问题修复。
### [#7069](https://github.com/Vispie-AI/VisPie_backend/pull/7069) docs(infra-amy): record TASK-016 production acceptance
- **日期**：2026-08-25 | **状态**：✅ 已合并
- **问题**：TASK-016 生产验收完成后缺少正式文档记录，验收证据未归档。
- **修复**：新增中英双语验收记录文件，包含 DSH 会话、批准信息、部署版本和清理证据。
- **成果**：JSON 格式校验通过，文档已合并，草稿 PR #7068 保持未合并状态。
### [#7013](https://github.com/Vispie-AI/VisPie_backend/pull/7013) docs(infra-amy): record TASK-012 cloud acceptance
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：TASK-012 云端验收结果缺乏正式的文档记录。
- **修复**：补充 TASK-012 云端验收的详细文档，记录验收过程和结果。
- **成果**：TASK-012 云端验收结果有据可查，便于后续追踪和审计。

### [#7008](https://github.com/Vispie-AI/VisPie_backend/pull/7008) test(reelcraft): restore test-master suite
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：ReelCraft 测试主套件丢失或损坏，影响持续集成验证流程。
- **修复**：恢复 ReelCraft 的 test-master 测试套件，确保测试覆盖完整。
- **成果**：ReelCraft 测试主套件恢复正常，CI 验证流程稳定运行。

### [#7005](https://github.com/Vispie-AI/VisPie_backend/pull/7005) docs(infra-amy): specify TASK-002 read-only diagnosis
- **日期**：2026-08-23 | **状态**：✅ 已合并
- **问题**：TASK-002 只读诊断任务缺乏明确的规格说明文档。
- **修复**：编写 TASK-002 只读诊断任务的详细规格说明文档。
- **成果**：TASK-002 任务规格清晰，为实施工作提供了明确参考依据。

### [#6991](https://github.com/Vispie-AI/VisPie_backend/pull/6991) docs(infra-amy): add concise ReelCraft incident copilot spec
- **日期**：2026-08-22 | **状态**：🔀 待合并
- **问题**：缺少 Infra Amy × ReelCraft 事故副驾驶双语规范文档及架构图。
- **修复**：新增英中对照规范文档与可编辑 Excalidraw 架构图，涵盖产品目标、架构与实施阶段。
- **成果**：文档结构清晰完整，不涉及任何运行时代码或部署变更。

### [#6901](https://github.com/Vispie-AI/VisPie_backend/pull/6901) ci(gateway): configure production daily report
- **日期**：2026-08-19 | **状态**：✅ 已合并
- **问题**：Gateway Panel 每日报告所需的 cron 密钥未同步到 Vercel 生产环境，定时任务无法鉴权执行。
- **修复**：从 AWS SSM 同步密钥到 Vercel 生产，授予 GitHub OIDC 角色精确 SSM/KMS 读取权限，通过 master workflow dispatch 触发部署。
- **成果**：11 个测试全部通过，密钥以 SecureString 加密存储，生产环境每日报告正常运行。

### [#6557](https://github.com/Vispie-AI/VisPie_backend/pull/6557) ci(reelcraft): announce concise production release highlights
- **日期**：2026-08-01 | **状态**：✅ 已合并
- **问题**：staging 有部署通知卡片，但生产发布成功后完全静默，团队无法及时了解发布情况。
- **修复**：复用现有 HMAC 端点和 George 机器人，在生产 deploy job 成功后发送一张简洁的发布通知卡片。
- **成果**：生产发布后团队自动收到含版本、SHA 及最多五条核心亮点的 Lark 卡片，且不阻塞发布主流程。
### [#6404](https://github.com/Vispie-AI/VisPie_backend/pull/6404) chore(studio): drop the retired v2.reelcraft.art domain from shell comments
- **日期**：2026-07-27 | **状态**：✅ 已合并
- **问题**：2026-07-22 单域名切换后 `v2.reelcraft.art` 已退役，但代码中 4 处注释仍声称 studio2 运行于该独立域名，误导开发者和 AI Agent。
- **修复**：仅修改注释，更正为真实的服务端 `shell_selector.serves_v2_shell` 选择机制，并将 station 入口标记为 RETIRED，纯注释改动不涉及任何逻辑。
- **成果**：代码库中不再有注释声称 v2 域名存活，消除架构误解风险，4 个文件共 +25/-14 行均为注释。
### [#6269](https://github.com/Vispie-AI/VisPie_backend/pull/6269) ci(e2e): trustworthy verdict — exit-code classification + confirmed-red retry (PR0)
- **日期**：2026-07-23 | **状态**：✅ 已合并
- **问题**：E2E 检测器约三分之一概率误报红色，将容器崩溃（exit 2）误判为代码回归（exit 1），触发假回滚和错误二分归因。
- **修复**：通过退出码分类区分真实回归与检测器错误，并对孤立红色结果最多重试三次以确认真正回归。
- **成果**：E2E 判定结果现在可靠可信，消除了假红触发回滚和二分法误归咎无辜提交的问题。

### [#6184](https://github.com/Vispie-AI/VisPie_backend/pull/6184) refactor(reelcraft): move the pipeline health report from GitHub Actions cron to Prefect
- **日期**：2026-07-22 | **状态**：✅ 已合并
- **问题**：ReelCraft 流水线健康报告运行于 GitHub Actions Cron，存在时间漂移且不符合团队"报告走 Prefect"的规范。
- **修复**：将报告逻辑迁移至 Prefect Cloud（`flows/reelcraft_pipeline_report/`），配置 09:05（北京时间）CronSchedule，并移除 GitHub Actions 中对应的 cron 工作流。
- **成果**：每日报告定时精准、与 Prefect 统一管理，合并后工作流自动注册部署并可通过 `workflow_dispatch` 触发验证运行。
### [#5718](https://github.com/Vispie-AI/VisPie_backend/pull/5718) test(studio): re-pin script-template assertions after three-direction rewrite
- **日期**：2026-07-16 | **状态**：✅ 已合并
- **问题**：PR #5717 重写 `_SCRIPT_TEMPLATE` 后，旧测试固定值与新步骤列表不符，主 CI 出现 1 个用例失败。
- **修复**：更新测试固定值以匹配新流水线步骤，并新增 `test_script_template_demands_three_directions` 固定三方向评审需求。
- **成果**：本地 41/41 测试全部通过，主分支 CI 恢复绿色。

### [#5550](https://github.com/Vispie-AI/VisPie_backend/pull/5550) ci(reelcraft-careers): smoke-test /career without trailing slash
- **日期**：2026-07-13 | **状态**：✅ 已合并
- **问题**：部署工作流烟雾测试断言 `/career/`，FastAPI 返回 308 重定向导致测试失败。
- **修复**：将断言路径改为 `/career`，与 FastAPI 路由行为一致。
- **成果**：烟雾测试通过，新版服务正常部署上线。

### [#5549](https://github.com/Vispie-AI/VisPie_backend/pull/5549) ci(reelcraft-careers): add Cloud Run deploy workflow so agents can ship it
- **日期**：2026-07-13 | **状态**：✅ 已合并
- **问题**：reelcraft-careers 仅支持手动 gcloud 部署，Amy 缺少工具和权限无法自动发布内容。
- **修复**：新增 GitHub Actions 工作流，基于 Workload Identity Federation 支持 push 触发与手动调度，无需新增密钥。
- **成果**：Amy 可通过 workflow_dispatch 自主部署 reelcraft.art/career，代理发布闭环打通。

### [#5444](https://github.com/Vispie-AI/VisPie_backend/pull/5444) ci(amy-codex): run rev-parse as ubuntu too (dubious-ownership guard)
- **日期**：2026-07-11 | **状态**：🚫 已关闭
- **问题**：SSM 部署迁移第三层：git rev-parse 以 root 身份运行触发 dubious ownership 报错，部署失败。
- **修复**：将 rev-parse 步骤也切换为 ubuntu 用户执行，消除 Git 目录所有权校验失败。
- **成果**：SSM 部署链路（#5442→#5443→本 PR）三层全部打通，amy-codex 部署流程恢复正常。

### [#5443](https://github.com/Vispie-AI/VisPie_backend/pull/5443) ci(amy-codex): fetch repo over HTTPS with github.token (host has no SSH key)
- **日期**：2026-07-11 | **状态**：🚫 已关闭
- **问题**：SSM 传输成功后，宿主机缺少 SSH 密钥导致 git pull 走 git@github.com 失败。
- **修复**：将仓库拉取方式从 SSH 改为 HTTPS 并注入 github.token 鉴权。
- **成果**：消除 SSH 密钥依赖，amy-codex 部署的仓库同步步骤成功通过。

### [#5442](https://github.com/Vispie-AI/VisPie_backend/pull/5442) ci(amy-codex): migrate deploy transport from SSH to SSM send-command
- **日期**：2026-07-11 | **状态**：🚫 已关闭
- **问题**：vizbot-deploy-amy-codex.yml 通过 EC2 Instance Connect + SSH 22 端口部署，安全组于 2026-06-17 关闭 22 端口后每次部署均失败。
- **修复**：将部署传输从 SSH 迁移至 AWS SSM send-command，绕过端口 22 限制。
- **成果**：amy-codex 自动化部署通道重新通畅，不再依赖开放 22 端口。
### [#4919](https://github.com/Vispie-AI/VisPie_backend/pull/4919) ci(amy-nanobot): inject Supabase creds for creator CPM billing
- **日期**：2026-06-24 | **状态**：🔀 待合并
- **问题**：Amy 无 Supabase 凭据，无法获取 Creatify 视频/CPM 数据，37 次工具迭代后因无数据可用而输出空响应。
- **修复**：在部署 workflow heredoc 中注入移动端与提交同步两个 Supabase 项目的 4 个 service_role 环境变量。
- **成果**：部署后 Amy 可连接 Creatify 数据源解锁数据连通性，业务账单逻辑另行跟进；secrets 尚未设置时注入空值，无副作用。

### [#4747](https://github.com/Vispie-AI/VisPie_backend/pull/4747) ci(amy): use OIDC role for skills-sync AWS auth
- **日期**：2026-06-20 | **状态**：✅ 已合并
- **问题**：`vizbot-sync-amy-skills.yml`的AWS认证步骤误用已弃用的静态密钥，导致CI运行时报"security token invalid"错误。
- **修复**：将AWS认证改为OIDC角色假设（`role-to-assume`），并添加`id-token: write`权限，与`vizbot-sync-amy-host-scripts.yml`保持一致。
- **成果**：skills-sync工作流AWS认证恢复正常，CI可成功推送技能文件至S3。
### [#4699](https://github.com/Vispie-AI/VisPie_backend/pull/4699) ci(amy): sync shared/skills via SSM instead of SSH-broken deploy
- **日期**：2026-06-18 | **状态**：🔀 待合并
- **问题**：Amy EC2 安全组封锁 SSH:22，`vizbot-deploy-amy.yml` 的技能同步步骤自 2026-06-17 起全部超时失败，已合并的技能变更悄然未到达机器人。
- **修复**：新增 `vizbot-sync-amy-skills.yml`，改用 SSM + S3 中转方案打包并 rsync 同步 `shared/skills`，支持 `dry_run` 模式预览变更。
- **成果**：技能同步不再依赖 SSH，可在任意时间通过 workflow_dispatch 安全执行，已有 rsync/SSM 方案可作参照。

### [#4580](https://github.com/Vispie-AI/VisPie_backend/pull/4580) test: eva merge capability check (20260616-130018)
- **日期**：2026-06-16 | **状态**：🔀 待合并
- **问题**：EvaVizzylabs GitHub App 重建（app_id 4065336）后需验证 eva 合并能力是否正常恢复。
- **修复**：创建专用测试 PR，以新安装 ID（140586344）验证合并权限是否生效。
- **成果**：合并能力测试 PR 已就绪，验证通过后可安全合并或关闭，无业务代码变更。

### [#4425](https://github.com/Vispie-AI/VisPie_backend/pull/4425) docs(amy-framework-eval): audit table sync — negative tasks now aligned
- **日期**：2026-06-11 | **状态**：✅ 已合并
- **问题**：第3节审计表中，负样本任务（3任务×3轮）已于06-10上线，但表格仍显示为"未对齐"状态。
- **修复**：将负样本任务迁移至"已对齐"分区（14/5/2），同步更新标题摘要及数据集规模引用。
- **成果**：框架评估文档与实际代码实现保持一致，审计记录准确完整。

### [#4376](https://github.com/Vispie-AI/VisPie_backend/pull/4376) docs(amy-framework-eval): industry practice review x project audit (mid-term)
- **日期**：2026-06-09 | **状态**：🔀 待合并
- **问题**：Amy 框架评估规范（SPEC v0.5）缺乏与业界主流实践的系统性对比验证。
- **修复**：调研 8 个行业一手资料，逐条审计 SPEC v0.5 与 offline_runner 的设计与执行。
- **成果**：核心设计与 2026 年业界实践一致，明确标出评委标定集、负向任务等待补充的优先差距项。
### [#4134](https://github.com/Vispie-AI/VisPie_backend/pull/4134) docs(amy-framework-eval): framework A/B eval SPEC v0.3 + smoke runner
- **日期**：2026-06-02 | **状态**：🔀 待合并
- **问题**：缺少对 Amy 框架（codex CLI vs nanobot）A/B 评测方法论的系统文档，评测管道搭建缺乏依据。
- **修复**：沉淀 SPEC v0.3 方法论文档及 smoke_runner.py 参考脚本，明确离线沙盒台与在线 shadow 两条路径及三层判分逻辑。
- **成果**：评测方法论落地 git，为 20 任务数据集正式 runner 提供规范，无生产代码变更。

### [#3931](https://github.com/Vispie-AI/VisPie_backend/pull/3931) refactor(amy-codex): use Codex native session resume, drop Lark history fetch
- **日期**：2026-05-28 | **状态**：✅ 已合并
- **问题**：PR #3925 通过重新拉取 Lark 消息重建上下文，但 Codex CLI 已原生支持会话续连，属于重复造轮子。
- **修复**：改用 `codex exec resume <session_id>` 续接原生 Codex 会话，删除 Lark 历史拉取相关代码 127 行。
- **成果**：上下文保真度更高（含中间工具调用记录），代码量显著减少，整体架构更简洁。
### [#3669](https://github.com/Vispie-AI/VisPie_backend/pull/3669) docs(amy-codex): SPEC v2 — E2 use raw open_id, drop hashing
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：SPEC v1要求对open_id进行SHA256哈希存入Langfuse，但在私有部署环境下哈希增加了调试成本而无实际安全收益。
- **修复**：更新SPEC为v2，E2改为直接存储raw open_id，同步修正D.1字段名（user_id_hash→user_open_id）和会话聚合规则。
- **成果**：Langfuse用户追踪更便于运维debug，跨系统与nanobot日志的关联不再依赖反向哈希表。

### [#3668](https://github.com/Vispie-AI/VisPie_backend/pull/3668) docs(amy-codex): SPEC for A/B bucketing + evaluation framework
- **日期**：2026-05-21 | **状态**：✅ 已合并
- **问题**：amy-codex A/B实验技术方案经多轮对齐后需要一份完整SPEC文档锁定所有设计决策，避免后续实施时重复讨论。
- **修复**：新增SPEC文档，锁定P1-P4（工具/卡片/流量/对照桶）与E1-E3（评判模型/用户ID/每日judge量）共7项关键决策。
- **成果**：后续实施PR均可引用本SPEC的模块ID，4层评估管道（自动指标→用户信号→Gemini评判→人工标注）设计完整落地。
### [#3596](https://github.com/Vispie-AI/VisPie_backend/pull/3596) ci(amy-nanobot): include amy_codex_shadow.py in deploy path filter
- **日期**：2026-05-20 | **状态**：✅ 已合并
- **问题**：CI路径过滤器仅监听`deepseek_shadow.py`，`amy_codex_shadow.py`变更后nanobot镜像不会自动重建。
- **修复**：将`amy_codex_shadow.py`加入CI部署路径过滤器，确保影子客户端变更能触发自动重建流程。
- **成果**：Amy Codex相关改动现在能正确触发nanobot镜像自动构建，持续集成覆盖更加完整。

### [#3560](https://github.com/Vispie-AI/VisPie_backend/pull/3560) ci(amy-nanobot): inject AMY_CODEX_SHADOW + AMY_CODEX_URL env
- **日期**：2026-05-19 | **状态**：✅ 已合并
- **问题**：nanobot_server.py 中控制 amy-codex shadow 触发的环境变量未注入 CI 部署配置，功能无法在生产中启用。
- **修复**：在 amy-nanobot 的 CI 工作流中添加 AMY_CODEX_SHADOW=true 和 AMY_CODEX_URL 两个环境变量。
- **成果**：amy-nanobot 部署后自动开启 Codex shadow，Lark 消息可触发 🔬 Shadow: codex-cli 面板。

### [#3556](https://github.com/Vispie-AI/VisPie_backend/pull/3556) ci(amy-codex): dedicated deploy workflow
- **日期**：2026-05-19 | **状态**：✅ 已合并
- **问题**：amy-codex 相关源文件的变更未触发任何自动部署，EC2 宿主机长期停留在 #3545 的提交状态。
- **修复**：新增专用 GitHub Actions 工作流，监听 amy-codex 相关路径变更后 SSH 登录 EC2 执行构建和部署脚本。
- **成果**：amy-codex sidecar 可随代码变更自动部署，健康检查通过后完成持续交付闭环。
### [#3430](https://github.com/Vispie-AI/VisPie_backend/pull/3430) chore(amy-deploy): inject LANGFUSE_* env vars into amy-nanobot
- **日期**：2026-05-17 | **状态**：✅ 已合并
- **问题**：CI/CD 部署时 heredoc 覆盖手动注入的 LANGFUSE 环境变量，每次部署后链路追踪失效。
- **修复**：在部署 workflow 的 heredoc 中写入三个 LANGFUSE 变量，值来自 GitHub Repo 变量/密钥。
- **成果**：每次自动部署后 amy-nanobot 均持久读取 LANGFUSE 配置，其他 12 个 bot 不受影响。

### [#3312](https://github.com/Vispie-AI/VisPie_backend/pull/3312) ci(mitchell): inject AMY_COST_REPORT_WEBHOOK from repo Variable on every deploy
- **日期**：2026-05-14 | **状态**：✅ 已合并
- **问题**：PR #3288 修了脚本侧空 webhook 退出，但 EC2 上 `.env` 仍靠手动 SSM 注入，首次部署的 `.env` fallback 可能覆盖手编值且无审计记录。
- **修复**：deploy workflow 新增 `ensure_env_line` helper，每次 SSH 部署从 repo Variable 注入 `AMY_COST_REPORT_WEBHOOK` 写入 mitchell 容器 `.env`。
- **成果**：成本报表 webhook 通过 CI/CD 持久化为单一来源，部署日志可审计，再无手工注入风险。

### [#3250](https://github.com/Vispie-AI/VisPie_backend/pull/3250) test(pr-bot): smoke — verify PR group restoration
- **日期**：2026-05-13 | **状态**：✅ 已合并
- **问题**：PR #3141 把 `PR_GROUP_CHAT_ID` 默认值从硬编码改成 `""`，新 deploy 流没在 repo 配 vars，Cloud Run 上为空导致 PR 通知卡静默不发。
- **修复**：在 GitHub Actions repository variables 加 `PR_GROUP_CHAT_ID=oc_05471855...`，发本 smoke PR 验证恢复后 PR group 是否再收到 commit 卡片。
- **成果**：PR group 重新收卡片即代表 GitHub webhook → Lark 链路全恢复，同时排查同类 fallback 漏洞清单待跟进。

### [#3039](https://github.com/Vispie-AI/VisPie_backend/pull/3039) docs(amy): add 'Grep First' anti-speculation rule to AGENTS.md
- **日期**：2026-05-07 | **状态**：✅ 已合并
- **问题**：Amy 在被问及代码中标签或变量含义时常凭已有认知推测而非查阅源码，产生置信但错误的回答。
- **修复**：在 `AGENTS.md` Data Source Map 块后新增"Don't Speculate — Grep First"强制规则（3 句话，+4/-0 行）。
- **成果**：Amy 处理标签含义查询时须先 `rg` 定位源码，减少幻觉，规则随每次 nanobot 会话启动时加载。

### [#2967](https://github.com/Vispie-AI/VisPie_backend/pull/2967) docs(amy): add Data Source Map to AGENTS.md — fix H2 DB confusion
- **日期**：2026-05-06 | **状态**：✅ 已合并
- **问题**：用户反馈 Amy 长期分不清后台几个数据库，AGENTS.md/SOUL.md 都没指向 `.env` 里关于 6 个数据存储（4 Supabase + RDS MySQL + RDS Postgres）的注解。
- **修复**：在 `AGENTS.md` 新增 Data Source Map 章节，列出每个 store 的角色、schema 差异，并明确"重复信息"是不同 store 的不同模型表（auth.users / vispie.users / profiles）。
- **成果**：Amy 回答数据问题时有了数据库定位索引，关闭一例长期 H2 误判，知识缺口而非能力缺口被对齐。

### [#2956](https://github.com/Vispie-AI/VisPie_backend/pull/2956) ci: auto-sync /opt/amy/scripts/amy_cost_daily_report.py via SSM
- **日期**：2026-05-06 | **状态**：✅ 已合并
- **问题**：cost report 脚本住在 amy EC2 host 而非 mitchell 容器内，`vizbot-deploy-amy-nanobot.yml` 的 paths 过滤排除 `auto-amy/scripts/*.py`，git 修复完 host 文件依旧老版本（5/6 incident 险些回归）。
- **修复**：新增 `Deploy Amy Host Scripts` workflow，master push 触及该文件时 base64 + `aws ssm send-command` 同步到 `/opt/amy/scripts/`，保留 5 份备份并校验 md5。
- **成果**：cost report 脚本 source-of-truth 进入 CI 流，自动同步 host 文件，关闭 5/6 类回归路径；README 增加 Deploy + 手动回滚 SOP。

### [#2693](https://github.com/Vispie-AI/VisPie_backend/pull/2693) ci: split shared deploy group — give Amy/Eva nanobot priority queue
- **日期**：2026-04-30 | **状态**：✅ 已合并
- **问题**：4 个部署 workflow 共享并发组，Amy/Eva Nanobot 频繁被取消，最坏延迟达 13 分钟。
- **修复**：Amy/Eva Nanobot 单独划为优先并发组，其余迁入次级组，两组各自串行互不影响。
- **成果**：Amy/Eva Nanobot 部署不再被取消，用户侧延迟降至纯部署耗时。

### [#2589](https://github.com/Vispie-AI/VisPie_backend/pull/2589) test(pr-bot): smoke — verify PR group commit-cards
- **日期**：2026-04-28 | **状态**：✅ 已合并
- **问题**：需要验证 #2587 引入的 PR 分组提交卡片机器人功能是否正确运行。
- **修复**：添加仅含 `docs/changelog/` 文件变更的烟雾测试 PR，触发机器人验证流程。
- **成果**：PR 机器人功能验证通过，零代码变更确认新机器人行为符合预期。

### [#2527](https://github.com/Vispie-AI/VisPie_backend/pull/2527) chore(amy): disable OpenClaw Opus 4.6 shadow — keep DeepSeek shadow only
- **日期**：2026-04-27 | **状态**：✅ 已合并
- **问题**：OpenClaw shadow 存在 AsyncLocalStorage 上下文丢失导致双写 Lark 文档的隐患，mentor 决定暂时关闭。
- **修复**：将 fleet.json 中 amy 条目的 `shadow.enabled` 由 true 改为 false，一行配置翻转，不删除代码。
- **成果**：OpenClaw shadow 停止发送，双写风险在生产层面消除，回滚只需翻转同一行。

### [#2515](https://github.com/Vispie-AI/VisPie_backend/pull/2515) docs(amy): close DeepSeek shadow v1 SPEC — deployed + lessons learned
- **日期**：2026-04-26 | **状态**：✅ 已合并
- **问题**：PR #2514 已上线但 SPEC 仍标 Draft，六轮 codex review 的多层 deploy 踩坑（race、cold-start、镜像、env_file、并发部署）没沉淀。
- **修复**：状态 Draft → Implemented（2026-04-26 14:19 UTC, SHA `6e85d44`），§7 acceptance 勾选已验证项，新增 §11 Lessons Learned 总结代码/部署/并发/过程四象限。
- **成果**：v2 (full sandboxed AgentLoop) 与未来 Gemini judge / GPT 选手作者可直接复用经验单，节省下一轮 review；docs-only，git diff 仅 1 文件 +47/-13。

### [#2349](https://github.com/Vispie-AI/VisPie_backend/pull/2349) chore(ci): remove 4 dead/deprecated workflow files
- **日期**：2026-04-21 | **状态**：✅ 已合并
- **问题**：仓库中存在 4 个超过 1 年未成功运行或已明确标记废弃的 GitHub Actions workflow 文件，增加维护负担。
- **修复**：直接删除 deploy-dev_yluo.yml 等 4 个死亡/废弃 workflow，未触及任何活跃部署路径。
- **成果**：CI 配置更整洁，减少误触发风险，仓库维护成本降低。

### [#2027](https://github.com/Vispie-AI/VisPie_backend/pull/2027) docs: 新增 auto-amy 架构双语系统地图
- **日期**：2026-04-12 | **状态**：✅ 已合并
- **内容**：新增 4 部分架构文档（英文 `docs/system-map/` + 中文 `docs/system-map-cn/`），共 8 个文件，涵盖模块地图、数据流图、调用链、部署拓扑。
- **成果**：系统架构知识文档化，降低团队新成员理解成本。

---

## 四、总览

| # | 日期 | 类型 | 状态 | 标题 | 一句话总结 |
|---|---|---|---|---|---|
| [#3312](https://github.com/Vispie-AI/VisPie_backend/pull/3312) | 2026-05-14 | misc | ✅ | ci(mitchell): inject AMY_COST_REPORT_WEBHOOK from repo Variable on every deploy | 成本报表 webhook 通过 CI/CD 持久化为单一来源，部署日志可审计，再无手工注入风险 |
| [#3298](https://github.com/Vispie-AI/VisPie_backend/pull/3298) | 2026-05-14 | fix | ✅ | fix(vio): hide feedback buttons by default for ISV apps (avoids code:200340) | ISV 用户点击不再报错，amy/eva/skin-bots 行为保持原样；9/9 单元测试覆盖各 env 组合 |
| [#3288](https://github.com/Vispie-AI/VisPie_backend/pull/3288) | 2026-05-14 | fix | ✅ | fix(cost-report): empty webhook short-circuits with rc=6 (don't None-poison urllib) | cost report 失败可观测可告警，配合 PR #3312 的 CI 注入彻底关闭这条静默丢失通路 |
| [#3250](https://github.com/Vispie-AI/VisPie_backend/pull/3250) | 2026-05-13 | misc | ✅ | test(pr-bot): smoke — verify PR group restoration | PR group 重新收卡片即代表 GitHub webhook → Lark 链路全恢复，同时排查同类 fallback 漏洞清单待跟进 |
| [#3153](https://github.com/Vispie-AI/VisPie_backend/pull/3153) | 2026-05-10 | fix | ✅ | fix(monitoring): amy-liveness L3 — auto-discover gateway port | L3 探针恢复返回 200，R1 告警停止误报，监控状态恢复正常 |
| [#3137](https://github.com/Vispie-AI/VisPie_backend/pull/3137) | 2026-05-10 | fix | ✅ | fix(vio): Gemini API key runtime-exposure mitigation (URL→header + per-call read) | 密钥不再出现于日志 URL，轮换后无需重启即可生效，12 项安全单元测试全部通过 |
| [#3122](https://github.com/Vispie-AI/VisPie_backend/pull/3122) | 2026-05-09 | feat | ✅ | feat(vio-gateway): auto-register chat_route on first ISV cross-app webhook | ISV 新群组无需手动 SQL，机器人邀入后首条 @消息即可自动触发回复，10 项新测试全部通过 |
| [#3120](https://github.com/Vispie-AI/VisPie_backend/pull/3120) | 2026-05-09 | fix | ✅ | fix(deploy-vio-tenant): allow nanobot-only tenants (no OpenClaw workspace) | ISV nanobot 专属租户可正常部署，vio-test 租户阻塞问题解除 |
| [#3119](https://github.com/Vispie-AI/VisPie_backend/pull/3119) | 2026-05-09 | fix | ✅ | fix(nanobot/lark): bypass local mention gate for ISV apps (follow-up to #3117) | ISV 租户群组消息成功触发 Hatchet 任务，机器人可在群组中正常回复，7 项新测试通过 |
| [#3117](https://github.com/Vispie-AI/VisPie_backend/pull/3117) | 2026-05-09 | fix | ✅ | fix(vio-gateway): trust Lark scope filter for ISV-app group webhooks | ISV 群组 @mention 成功转发，8 项新单元测试全部通过，SelfBuild 路径无回归 |
| [#3046](https://github.com/Vispie-AI/VisPie_backend/pull/3046) | 2026-05-07 | feat | ✅ | feat(auto-amy): FallbackLLMProvider Lark alert + cost-report fallback row | 降级事件实时可见，成本报告新增 Fallback 行，12 项新单元测试全部通过 |
| [#3041](https://github.com/Vispie-AI/VisPie_backend/pull/3041) | 2026-05-07 | feat | ✅ | feat(auto-amy): wire UsageMeter for Codex OAuth — token usage only | Codex 调用量数据入库，成本卡显示真实 token 用量，54 项现有测试全部通过 |
| [#3039](https://github.com/Vispie-AI/VisPie_backend/pull/3039) | 2026-05-07 | misc | ✅ | docs(amy): add 'Grep First' anti-speculation rule to AGENTS.md | Amy 处理标签含义查询时须先 `rg` 定位源码，减少幻觉，规则随每次 nanobot 会话启动时加载 |
| [#3003](https://github.com/Vispie-AI/VisPie_backend/pull/3003) | 2026-05-07 | fix | ✅ | fix(alerter): R1 schema guard — stop false-positive Critical from foreign liveness probes | cloud-run-fastapi 误报 Critical 告警消除，新增 1 项测试，共 67 项通过 |
| [#2967](https://github.com/Vispie-AI/VisPie_backend/pull/2967) | 2026-05-06 | misc | ✅ | docs(amy): add Data Source Map to AGENTS.md — fix H2 DB confusion | Amy 回答数据问题时有了数据库定位索引，关闭一例长期 H2 误判，知识缺口而非能力缺口被对齐 |
| [#2964](https://github.com/Vispie-AI/VisPie_backend/pull/2964) | 2026-05-06 | feat | ✅ | feat(nanobot): session-aware memory tier loading (DM/group isolation, P1) | DM/group memory 结构性隔离，关闭一例 memory 污染来源；附 reset_caches 支持单测 |
| [#2961](https://github.com/Vispie-AI/VisPie_backend/pull/2961) | 2026-05-06 | feat | ✅ | feat(nanobot): active memory_search tool with chat scope (P0 follow-up to #2741) | agent 重获语义 memory 召回且默认按 chat 隔离，SKILL.md 教学何时用 memory_search vs grep；保留写侧 namespace 隔离与 hybrid 检索作为后续工作 |
| [#2956](https://github.com/Vispie-AI/VisPie_backend/pull/2956) | 2026-05-06 | misc | ✅ | ci: auto-sync /opt/amy/scripts/amy_cost_daily_report.py via SSM | cost report 脚本 source-of-truth 进入 CI 流，自动同步 host 文件，关闭 5/6 类回归路径；README 增加 Deploy + 手动回滚 SOP |
| [#2945](https://github.com/Vispie-AI/VisPie_backend/pull/2945) | 2026-05-06 | fix | ✅ | fix(auto-amy): cost report — detect Lark biz errors, retry on rate-limit | 限流自动重试成功，永久错误立即 fail loud；cron-storm 错开后再未观察到 5/6 类静默漏发 |
| [#2740](https://github.com/Vispie-AI/VisPie_backend/pull/2740) | 2026-05-01 | fix | ✅ | fix(shadow-judge): align GeminiJudge URL regex with gemini-3-pro-preview | gateway 62/62 测试通过，CI 恢复绿，可继续 dev → prod 部署 |
| [#2739](https://github.com/Vispie-AI/VisPie_backend/pull/2739) | 2026-05-01 | fix | ✅ | fix(auto-amy): DeepSeek cost — cache-hit + active promo pricing | DeepSeek 月报从 \$565 修正为 ~\$22 真实值；附 `test_pricing_v4_pro_real_world_overestimate_fix` 用 prod 数据做回归 sentinel |
| [#2738](https://github.com/Vispie-AI/VisPie_backend/pull/2738) | 2026-05-01 | fix | ✅ | fix(shadow-judge): align GeminiJudge test assertion with gemini-3-pro-preview | Gateway Router build+test 通过，可触发 amy-gateway-prod 镜像滚动 |
| [#2735](https://github.com/Vispie-AI/VisPie_backend/pull/2735) | 2026-05-01 | feat | ✅ | feat(shadow-judge): upgrade judge model to gemini-3-pro-preview | 判决质量提升，error率降低，A/B对比结果更具参考价值 |
| [#2697](https://github.com/Vispie-AI/VisPie_backend/pull/2697) | 2026-04-30 | fix | ✅ | fix(ci): repair jq filter quoting in Deploy Vio Nanobot workflow | 部署 workflow 恢复正常，合并后自动补齐了落下的镜像更新 |
| [#2693](https://github.com/Vispie-AI/VisPie_backend/pull/2693) | 2026-04-30 | misc | ✅ | ci: split shared deploy group — give Amy/Eva nanobot priority queue | Amy/Eva Nanobot 部署不再被取消，用户侧延迟降至纯部署耗时 |
| [#2692](https://github.com/Vispie-AI/VisPie_backend/pull/2692) | 2026-04-30 | fix | ✅ | fix(amy): bump primary timeout 600s→1500s, Hatchet 15m→30m | Amy 可完整执行复杂多源任务，根因技能发现优化跟进中 |
| [#2690](https://github.com/Vispie-AI/VisPie_backend/pull/2690) | 2026-04-30 | fix | ✅ | fix(alert-card): action items use Vio host paths for Vio agents | Vio 告警操作指引指向正确主机，新增 4 个回归测试 |
| [#2671](https://github.com/Vispie-AI/VisPie_backend/pull/2671) | 2026-04-29 | fix | ✅ | fix(monitoring): nanobot L2 pattern + de-Amyfy alert card title | nanobot 容器健康时不再触发误报，告警卡片准确显示受影响的 agent 名称 |
| [#2668](https://github.com/Vispie-AI/VisPie_backend/pull/2668) | 2026-04-29 | fix | ✅ | fix(amy): synthesize reasoning_content for seeded assistant turns (3rd attempt) | DeepSeek shadow 有种子时不再触发 4xx，回复类场景（"撤回/不对"）恢复正常响应 |
| [#2667](https://github.com/Vispie-AI/VisPie_backend/pull/2667) | 2026-04-29 | fix | 🚫 | fix(amy): synthesize reasoning_content for seeded assistant turns (3rd attempt) | 本 PR 已关闭，核心修复思路通过无冲突的 #2668 落地 |
| [#2662](https://github.com/Vispie-AI/VisPie_backend/pull/2662) | 2026-04-29 | fix | ✅ | fix(amy): strip Bedrock thinking artifacts at shadow seed boundary | 种子边界处理更精准，不影响 DeepSeek 正常 thinking 轮次，测试覆盖 22 个用例 |
| [#2658](https://github.com/Vispie-AI/VisPie_backend/pull/2658) | 2026-04-29 | fix | ✅ | fix(lark-isv): correct app_ticket schema (V1 event_callback wrapper) | 真实 Lark app_ticket 推送可被识别，gateway 9/9 + nanobot 18/19 测试通过 |
| [#2657](https://github.com/Vispie-AI/VisPie_backend/pull/2657) | 2026-04-29 | feat | ✅ | feat(vio-gateway): app_ticket fan-out for ISV nanobot tenants (vio-isv-lark PR3/3) | cli_a939bf store app + 未来 ISV 安装企业的 token chain 解锁，gateway 9/9 node:test 通过 |
| [#2656](https://github.com/Vispie-AI/VisPie_backend/pull/2656) | 2026-04-29 | fix | ✅ | fix(ci): recursive S3 sync for vio-gateway deploy (P0) | vio-gateway 恢复健康，所有租户 Lark webhook 通路恢复；约 10min 下线 |
| [#2653](https://github.com/Vispie-AI/VisPie_backend/pull/2653) | 2026-04-29 | feat | ✅ | feat(vio-gateway): Lark raw-body + sig header passthrough (vio-isv-lark PR2/2) | cli_a939bf store-app webhook 可在 ISV 容器完成 HMAC 校验；老 OpenClaw vizzy-lark + manus-nanobot 零回归（无 `LARK_VERIFICATION_TOKEN` 时跳过验签） |
| [#2648](https://github.com/Vispie-AI/VisPie_backend/pull/2648) | 2026-04-29 | feat | ✅ | feat(lark): ISV mode for store-app token chain (vio-isv-lark PR1/2) | mitchell+amy+eva+11 skin-bots+manus-nanobot SelfBuild 零回归；store-app ISV 接入容器侧 token chain 完成，配合 PR #2653 完成端到端；SPEC 经 Codex 4 轮 review 抓出 14 个真 bug |
| [#2636](https://github.com/Vispie-AI/VisPie_backend/pull/2636) | 2026-04-29 | fix | ✅ | fix(amy): seed DeepSeek shadow with primary's session history | shadow 回复质量与主模型对齐，多轮对话连贯性显著提升 |
| [#2634](https://github.com/Vispie-AI/VisPie_backend/pull/2634) | 2026-04-29 | feat | ✅ | feat(shadow): Gemini 2.5 Flash judge + DeepSeek shadow A/B | 评判质量提升，DeepSeek shadow A/B 测试机制完善，多模型对比能力增强 |
| [#2598](https://github.com/Vispie-AI/VisPie_backend/pull/2598) | 2026-04-28 | fix | ✅ | fix(amy): align DeepSeek shadow budget with primary Opus | A/B 对比面板在长复杂问题场景下可正常完成 DeepSeek 侧的完整推理 |
| [#2591](https://github.com/Vispie-AI/VisPie_backend/pull/2591) | 2026-04-28 | fix | ✅ | hotfix(env): drop PR_NOTIFY_TITLE — unblocks deploy-ec2 | 主分支 EC2 自动部署恢复正常，CI 流水线不再因含空格的环境变量报错 |
| [#2589](https://github.com/Vispie-AI/VisPie_backend/pull/2589) | 2026-04-28 | misc | ✅ | test(pr-bot): smoke — verify PR group commit-cards | PR 机器人功能验证通过，零代码变更确认新机器人行为符合预期 |
| [#2587](https://github.com/Vispie-AI/VisPie_backend/pull/2587) | 2026-04-28 | feat | ✅ | feat(github-webhook): PR group commit cards — replace Zapier | master 每个 squash 合并自动发 commit 卡片到 PR group `oc_05471855...`，完全脱离 Zapier；同时新增 4 个环境变量配置入口 |
| [#2566](https://github.com/Vispie-AI/VisPie_backend/pull/2566) | 2026-04-28 | feat | ✅ | feat(amy): show trace_id in shadow panels for log correlation | DeepSeek + 未来任何 shadow source 自动显示 trace_id，跟老 OpenClaw shadow panel 风格一致；93 个相关测试 pass |
| [#2527](https://github.com/Vispie-AI/VisPie_backend/pull/2527) | 2026-04-27 | misc | ✅ | chore(amy): disable OpenClaw Opus 4.6 shadow — keep DeepSeek shadow only | OpenClaw shadow 停止发送，双写风险在生产层面消除，回滚只需翻转同一行 |
| [#2524](https://github.com/Vispie-AI/VisPie_backend/pull/2524) | 2026-04-26 | fix | ✅ | fix(amy): v3 — explicit shadow tool deny-list (config gates bypassed in prod) | 89 个测试通过，pinning 测试确保危险工具不会被意外恢复到 shadow agent |
| [#2522](https://github.com/Vispie-AI/VisPie_backend/pull/2522) | 2026-04-26 | feat | ✅ | feat(amy): DeepSeek shadow v2 — full sandboxed AgentLoop with tools | 82 个测试通过，DeepSeek shadow 现可进行多轮工具调用，费用自动计入每日/周/月报告 |
| [#2515](https://github.com/Vispie-AI/VisPie_backend/pull/2515) | 2026-04-26 | misc | ✅ | docs(amy): close DeepSeek shadow v1 SPEC — deployed + lessons learned | v2 (full sandboxed AgentLoop) 与未来 Gemini judge / GPT 选手作者可直接复用经验单，节省下一轮 review；docs-only，git diff 仅 1 文件 +47/-13 |
| [#2514](https://github.com/Vispie-AI/VisPie_backend/pull/2514) | 2026-04-26 | feat | ✅ | feat(amy): DeepSeek V4-Pro shadow panel — v1 single-turn | v1 single-turn 验证端到端管线；13 fleet 共用镜像但其他 12 个容器短路；7 新+70 老测试全过；v2 sandboxed AgentLoop 留作 follow-up |
| [#2506](https://github.com/Vispie-AI/VisPie_backend/pull/2506) | 2026-04-26 | fix | ✅ | fix(auto-amy): switch weekly cost card to purple | daily 靛/weekly 紫/monthly 绿三档颜色清晰可分；41/41 测试通过；立即热修 prod `/opt/amy/scripts` 让用户当天看到效果 |
| [#2500](https://github.com/Vispie-AI/VisPie_backend/pull/2500) | 2026-04-26 | feat | ✅ | feat(auto-amy): weekly + monthly cost reports | 周报蓝（5/9 deploy）/月报绿同管线产出，daily 行为零变化；README 列三套 cron + 故障排查；新增 21 测试 |
| [#2396](https://github.com/Vispie-AI/VisPie_backend/pull/2396) | 2026-04-23 | fix | ✅ | fix(vio-liveness): match plain 'node index.js' for vio-gateway L2 check | vio-gateway 存活监控准确率恢复正常，误报问题消除 |
| [#2395](https://github.com/Vispie-AI/VisPie_backend/pull/2395) | 2026-04-23 | feat | ✅ | feat(monitoring): extend liveness monitoring to Vio (dynamic + rollup) | Amy 和 Vio 均纳入统一存活监控，多服务健康状态汇总可见 |
| [#2379](https://github.com/Vispie-AI/VisPie_backend/pull/2379) | 2026-04-22 | feat | ✅ | feat(auto-amy): track Gemini + Nova Micro + embedding costs | LLM全链路成本实现完整监控，不再存在未追踪的模型调用盲区 |
| [#2376](https://github.com/Vispie-AI/VisPie_backend/pull/2376) | 2026-04-22 | fix | ✅ | fix(auto-amy): apply 1.1x US inference-profile multiplier | 成本追踪数据与实际AWS账单对齐，提升计费准确性 |
| [#2356](https://github.com/Vispie-AI/VisPie_backend/pull/2356) | 2026-04-21 | fix | ✅ | fix(auto-amy): correct Bedrock pricing — Opus was 3x too high | 每日 API 成本报告数据准确，不再虚报使用费用 |
| [#2355](https://github.com/Vispie-AI/VisPie_backend/pull/2355) | 2026-04-21 | feat | ✅ | feat(auto-amy): daily API cost report → Lark webhook | 团队每日自动收到全舰队 API 成本报告，成本追踪反馈闭环正式形成 |
| [#2354](https://github.com/Vispie-AI/VisPie_backend/pull/2354) | 2026-04-21 | feat | ✅ | feat(auto-amy): extend UsageMeter to full fleet (13 agents + amy + eva) | 全舰队所有 LLM 调用均被记录，为每日成本报告提供完整数据来源 |
| [#2353](https://github.com/Vispie-AI/VisPie_backend/pull/2353) | 2026-04-21 | fix | ✅ | fix(auto-amy): hook streaming path + cache-aware pricing | Mitchell 生产环境 LLM 调用被正确记录，成本追踪管道正常运行 |
| [#2352](https://github.com/Vispie-AI/VisPie_backend/pull/2352) | 2026-04-21 | fix | 🚫 | fix(auto-amy): hook streaming path + cache-aware pricing | 此 PR 已关闭，相关修复由 #2353 最终落地 |
| [#2351](https://github.com/Vispie-AI/VisPie_backend/pull/2351) | 2026-04-21 | feat | ✅ | feat(auto-amy): wire Mitchell Bedrock calls into UsageMeter | Mitchell 生产环境 LLM 调用开始产生 usage_events 记录，成本追踪管道正式打通 |
| [#2350](https://github.com/Vispie-AI/VisPie_backend/pull/2350) | 2026-04-21 | fix | ✅ | fix(deploy): poll FastAPI healthcheck instead of racing 15s sleep | 消除部署竞态条件，Unified Deployment CI 稳定通过 |
| [#2349](https://github.com/Vispie-AI/VisPie_backend/pull/2349) | 2026-04-21 | misc | ✅ | chore(ci): remove 4 dead/deprecated workflow files | CI 配置更整洁，减少误触发风险，仓库维护成本降低 |
| [#2282](https://github.com/Vispie-AI/VisPie_backend/pull/2282) | 2026-04-20 | fix | 🚫 | fix(daily-report): retry once on HTTP 4xx from Lark send_lark_card | 最小化改动，消除瞬时 4xx 导致日报丢失的场景；PR 关闭未合并，待后续决策 |
| [#2241](https://github.com/Vispie-AI/VisPie_backend/pull/2241) | 2026-04-18 | feat | ✅ | feat(daily-report): integrate Amy liveness into George AI daily card | 19 个单元测试全通过；日报卡片可一眼区分"业务平静"与"容器宕机"，信息误导率显著降低 |
| [#2228](https://github.com/Vispie-AI/VisPie_backend/pull/2228) | 2026-04-17 | fix | ✅ | fix(monitoring): add 'liveness' probe_type + correct L2 process check | liveness 探针数据正常入库，L2 进程检测 100% 可靠 |
| [#2227](https://github.com/Vispie-AI/VisPie_backend/pull/2227) | 2026-04-17 | feat | ✅ | feat(monitoring): liveness-based alerter + persistent dedup | 告警误报率大幅降低，冷却窗口跨进程生效，监控可靠性质的提升 |
| [#2226](https://github.com/Vispie-AI/VisPie_backend/pull/2226) | 2026-04-17 | feat | 🚫 | feat(monitoring): add monitoring_alert_dedup table (migration) | feat(monitoring): add monitoring_alert_dedup table (migration) |
| [#2225](https://github.com/Vispie-AI/VisPie_backend/pull/2225) | 2026-04-17 | fix | ✅ | fix(vizzy-lark): render headings & tables inside collapsible panels | 13 个单元测试全通过；折叠面板内容可读性大幅提升 |
| [#2224](https://github.com/Vispie-AI/VisPie_backend/pull/2224) | 2026-04-17 | fix | ✅ | fix(nanobot/feishu): render tables & headings in final streamed card | nanobot 最终回复卡片渲染效果与 amy-prod/eva-prod 一致 |
| [#2177](https://github.com/Vispie-AI/VisPie_backend/pull/2177) | 2026-04-16 | feat | ✅ | feat(alerter): Synthetic Health Alerter — every-15-min bot availability monitoring | 建立系统健康自动监控基础设施 |
| [#2176](https://github.com/Vispie-AI/VisPie_backend/pull/2176) | 2026-04-16 | fix | ✅ | fix(migration): correct down_revision for error_reason migration | 数据库迁移链恢复正常，无多头分叉 |
| [#2175](https://github.com/Vispie-AI/VisPie_backend/pull/2175) | 2026-04-16 | fix | ✅ | fix(shadow): notify OpenClaw on error/cancel + extend cardCache TTL | 所有路径下 shadow 面板均能正确更新，消除永久卡死问题 |
| [#2174](https://github.com/Vispie-AI/VisPie_backend/pull/2174) | 2026-04-16 | feat | ✅ | feat(monitoring): add error_reason fields and drop unused indexes (PR #1) | 监控数据具备错误溯源能力，数据库存储优化约 1 GB |
| [#2143](https://github.com/Vispie-AI/VisPie_backend/pull/2143) | 2026-04-15 | fix | ✅ | fix(shadow): preserve trace_id across queue drain for shadow-done fan-out | 多消息并发场景下所有 shadow 面板均能正常解锁 |
| [#2140](https://github.com/Vispie-AI/VisPie_backend/pull/2140) | 2026-04-15 | fix | ✅ | fix(shadow): raise shadow response display cap 1500 → 4000 chars | shadow 面板完整展示，用户体验显著改善 |
| [#2056](https://github.com/Vispie-AI/VisPie_backend/pull/2056) | 2026-04-13 | feat | 🔀 | feat(monitoring): add error_reason tracking to SLA probes | feat(monitoring): add error_reason tracking to SLA probes |
| [#2027](https://github.com/Vispie-AI/VisPie_backend/pull/2027) | 2026-04-12 | misc | ✅ | docs: add bilingual system map for auto-amy architecture | 系统架构知识文档化，降低团队新成员理解成本 |
| [#2024](https://github.com/Vispie-AI/VisPie_backend/pull/2024) | 2026-04-11 | fix | ✅ | fix(vizzy-lark): align elapsed_sec timing with nanobot for fair shadow A/B | A/B 性能对比数据更客观准确 |
| [#2023](https://github.com/Vispie-AI/VisPie_backend/pull/2023) | 2026-04-11 | fix | ✅ | fix(nanobot): align context window and max output tokens with OpenClaw | 消除 A/B 比较中最大的两项系统性偏差 |
| [#2017](https://github.com/Vispie-AI/VisPie_backend/pull/2017) | 2026-04-11 | fix | ✅ | fix(nanobot): use env var for bot_name in feedback — fixes stale card data | feedback 记录 bot_name 完全准确，旧卡片不再污染数据 |
| [#1969](https://github.com/Vispie-AI/VisPie_backend/pull/1969) | 2026-04-11 | fix | ✅ | fix(nanobot): use AGENT_NAME as bot_name fallback in feedback records | feedback 数据中 agent 归因准确，支持后续分析 |
