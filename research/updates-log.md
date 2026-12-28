# research updates-log · 每周增量日志

> 倒序追加；执行字段与成功水位按[AUTOMATION](../AUTOMATION.md)。纠错记录与定时扫描分开，初始盘点不计完整扫描。

---

## 2026-12-28 · AIC 学术工程侧每周扫描第十二次运行（定时任务·v9 隔周专题 12-28 轮「追验证与反例」）

- 运行：开始 **2026-12-28T10:06:06+0900**（任务触发时间戳）；首次联网时刻未记钟（采集期窗口内，10:06–10:14）；写入开始 **2026-12-28T10:14:11+0900**（.weekly-write.lock/owner.txt stat 实测）；Git 提交时间戳 **2026-12-28T10:18:10+0900**（666ae12，git log %cI 实测，7 文件 +88/−6，推送 origin main fff3a1b→666ae12 无分叉）。
- 采集窗口：**2026-11-28～2026-12-28 10:06**（上轮部分完成同起点补扫口径）；成功水位：**不推进（部分完成）**——主任务"跨家庭研究精读"未命中对象（检索三通道访问失败＋EPMC 命中无相关）、arXiv 子类窗口增量连续两轮未覆盖，按"部分扫描不推进水位"，下轮窗口起点维持 **2026-11-28**。
- 轮换主题：**v9 隔周专题 12-28 轮「追验证与反例」**（v0 三类方法对照＋许可核对为主任务；主问题同市场侧）；上轮结转补查：arXiv 子类换通道、mem0 delete 现存性、AVSAB 深查、Takeuchi/Herron 引用追溯。
- 必查项（逐项，禁止先写"全部完成"再列失败）：
  1. v0 三类方法文献与工件对照（指标/数据/权利条件）＋代码/数据/权重许可核对 — **完成** — AVS2 HF 卡直读＋unilm LICENSE 直读＋BEATs README 直读＋FilterNet EPMC core 摘要直读；对照表类一/类三行更新＋[交付页](12-28轮-追验证与反例对照.md)落盘
  2. 跨家庭研究检索（发现则优先精读切分与误报口径）— **部分完成（未命中）** — WebSearch（503）、S2 search API（429）、arXiv API（301→解析 0 entries）三通道**访问失败**；Europe PMC（`"dog" AND "home alone" AND (monitoring OR detection) AND (accelerometer OR wearable OR camera)`，hitCount 37）命中全为无关（1 条硬货 FilterNet 为生产验证非跨家庭切分）——**"未检索到≠不存在"**，不外推
  3. arXiv 子类补查换通道（上轮待办②）— **访问失败** — 三通道（WebSearch/S2/arXiv API）全败，窗口增量（wearable/separation/activity recognition 子类）连续两轮未覆盖；按 AUTOMATION 连续两周条款**缩减计划：改随主任务月度轻查**，不再单独挂账
  4. mem0 delete API 现存性＋历史清理行为（上轮待办④）— **完成（代码级直读，未实跑不称复现）** — main 分支 `mem0/memory/main.py`：update/delete/delete_all/history 全部现存（:1829/:1883/:1904/:1960＋async 版）；`_delete_memory`（:2116–2134）＝向量库物理删除＋history 表写 'DELETE' 事件**保留 prev_value 原文**——**12-14"ADD-only（no UPDATE/DELETE）"表述过宽已纠**（ADD-only 系提取算法层口径；API 层删除一直存在），已回写 [12-14 交付页](12-14轮-方法依据与修订对照.md)
  5. AVSAB position statement 深查（上轮待办③）— **完成** — [2021 人道犬训练立场声明 PDF](https://avsab.org/wp-content/uploads/2021/08/AVSAB-Humane-Dog-Training-Position-Statement-2021.pdf) 4 页全文直读（pypdf 提取）：无证据表明厌恶训练必要、厌恶方法不应用于犬训练或行为障碍治疗
  6. Takeuchi/Herron 引用追溯择值（上轮待办⑤）— **部分** — Takeuchi：S2 citations 端点 12 条命中，头位 **JVEB 2026 SA 治疗成功因素**（10.1016/j.jveb.2026.10.004）——元数据级记线索未入库（未读摘要不升格）；Herron 引用追溯本轮未做（预算）
- 预算顺序自检：必查是否全部完成 **否**（6 项中 4 完成＋2 部分）；读原文方法节／表格的条目数 **无**（AVSAB 为立场声明全文级非研究方法节；FilterNet 止于摘要级——按"未读方法不升级结论"执行）；深查 **4**/上限5（AVSAB PDF、mem0 main.py、esp-aves2 HF 卡、unilm LICENSE）
- 入库 **2**/上限6（只设上限，未凑数）：
  1. [犬行为穿戴加速度计深度学习分类：生产规模真实世界验证（FilterNet，Animals 2021 11(6):1549）](https://doi.org/10.3390/ani11061549)（✅论文报告 gold OA；Europe PMC core 摘要直读，核查2026-12-28；窗口外补入——12-28 轮 v0 对照生产级参照，EPMC 检索命中；许可＝EPMC license 字段 cc by 单源双源待核）— 数字口径：**训练库 5,000+ 视频/2,500+ 犬（原始）／生产 1,100 万+ 设备天／验证调查 10,550 犬主 163,110 事件响应**；吃喝 sens/spec 0.988/0.983、0.949/0.999，其余行为 0.305–0.870/0.968–0.997（摘要级待方法节复核）；生产用户自报真阳率进食 95.3%（n=1,514 用户）/喝水 94.9%（n=1,491 用户）**自报层与算法层分列** — 证据层级：**摘要级** — 为何有价值：跨犬跨家庭生产级真实世界验证的文献级先例（v0 口径对照：事件响应调查非连续录像，无 FA/h/无分母/无事件区间——不构成 v0 主指标证据）；tooling.md 存量 FilterNet 行（方法参照）与 papers 新行（摘要数字承载）并存
  2. [AVSAB 人道犬训练立场声明（2021-08）](https://avsab.org/wp-content/uploads/2021/08/AVSAB-Humane-Dog-Training-Position-Statement-2021.pdf)（✅原机构专业资料；PDF 4 页全文直读，核查2026-12-28；窗口外补入——12-14 方法依据续）— 数字口径：无（立场声明非实证研究）— 证据层级：**机构声明全文级**（非研究论文，体裁分列）— 为何有价值："同一关切回来时该停止什么"的机构结论层，与 Herron 2009 个体自报数据层互补（数据＋结论双层）；常见问题（吠叫/跳跃/如厕）＝环境安排＋强化期望反应
- 判断变化：①**AVS2 商用判定从"待核"变"NC 对待"**（HF 卡内双处 CC-BY-NC-SA-4.0 直读；cardData API 空字段系层级差异如实记）；BEATs 代码许可落定 MIT、checkpoint（OneDrive 分发无条款）收窄维持待核——v0 基线三的**研究用可行、商用评估未闭合**；②**mem0"删除语义"纠错**：API delete 现存且行为＝物理删向量＋审计表留原值——"物理删除 vs 检索屏蔽"二选一是伪问题，同一工件两层并存，删除承诺设计须逐层声明；③v0 三类方法对照获得生产级参照（FilterNet）但**主指标（FA/h/事件区间/跨家庭分列）覆盖实例仍缺**——12-01 对照结论维持；④"该停止什么"方法依据从论文数据层（Herron）扩展到机构结论层（AVSAB）。
- 筛除／存疑：EPMC 37 命中中 36 条无关（人医疗/城市研究噪音）筛除；Takeuchi 引用 12 条中 10 条（兽医临床个案/药物试验等非本线）只记线索；AVS2 系列 10+ 条逐模型 cardData 未逐条核（抽验 1 条卡内双处一致，按系列口径记、单模型差异未排除——已注明）；FilterNet 论文标题中"FilterNet"算法命名与设备品牌未核。
- 其他发现（自由填写）：①市场侧同晨先行完成（fff3a1b 已推 origin main，本研究预检 HEAD＝origin/main 一致、工作区干净、锁序顺接无冲突）；②**S2 citations 端点可用而 search 端点 429**（与 10-12 记录同病）——引用追溯走 citations 端点是稳定通道备忘；③arXiv API 本轮 https ＋ -L 仍解析 0 entries（http 301 教训已规避仍失败）——API 通道对短语查询语法不稳定，控制词对照法维持；④tooling.md 既有 FilterNet 行（"无已确认官方开源repo"）与 papers 新行互补——论文链接同一（ani11061549）口径一致。
- 未入库但值得跟踪的线索：JVEB 2026 SA 成功因素（10.1016/j.jveb.2026.10.004，下轮摘要级择值——Takeuchi 线 26 年续篇）；JVEB 2025 幼犬 SRB 预防建议视频试验（10.1016/j.jveb.2025.11.002）；Herron 引用链四篇（Hiby 2004/Blackwell 2007 优先，维持）；FilterNet 全文方法节（统计口径/设备品牌）；BEATs checkpoint 许可（需作者澄清或 OneDrive 条款，未取得前不作商用假设）。
- 深查证据层级自报：**4**/5；本轮新条目整体层级 **混合（1 摘要级论文＋1 机构声明全文级）**；工件更新为代码级/卡内直读级（mem0 main.py、HF 卡、unilm LICENSE）。
- 覆盖（逐条）：
  - HF API｜`models?search=aves2`（10）＋`models?search=beats&author=microsoft`（0）＋`models/EarthSpeciesProject/esp-aves2-sl-beats-all/tree/main`（5 文件）＋`raw README`（frontmatter＋正文）｜2026-12-28｜发现（AVS2 系列无 cardData license 字段但卡内双处声明 CC-BY-NC-SA-4.0）
  - GitHub raw｜`microsoft/unilm/master/beats/README.md`（checkpoint 全 OneDrive、无许可条款）＋`master/LICENSE`（MIT）＋`mem0ai/mem0/main/mem0/memory/main.py`（def 签名＋delete/_delete_memory 实现体）｜2026-12-28｜发现
  - WebSearch｜leave-one-dog-out/cross-family bark detection 查询｜2026-12-28｜**访问失败**（结果全噪音，未命中学术文献）；第二次查询（separation anxiety wearable）503 服务不可用
  - S2 API｜`paper/search?query=dog activity recognition wearable leave-one-subject-out`｜2026-12-28｜**访问失败**（429）；`paper/DOI:10.2460/javma.2000.217.342/citations`｜2026-12-28｜发现（12 条，头位 JVEB 2026）
  - arXiv API｜`all:"dog activity recognition" OR "dog bark detection"` desc 15｜2026-12-28｜**访问失败**（http 无 -L 301→https -L 仍解析 0 entries，两试）
  - Europe PMC｜`"dog" AND "home alone" AND (monitoring OR detection) AND (accelerometer OR wearable OR camera)`（hitCount 37）＋`DOI:10.3390/ani11061549` core｜2026-12-28｜发现（1 硬货 FilterNet＋36 无关）
  - AVSAB｜`avsab.org/.../AVSAB-Humane-Dog-Training-Position-Statement-2021.pdf`（下载 2.2MB，pypdf 提取 4 页）｜2026-12-28｜发现（WebFetch PDF 不适用→Bash 下载通道）
- 未完成与下轮承诺（01-11 轮或后续，按调度决定）：①JVEB 2026 SA 成功因素摘要级择值（Takeuchi 线续）；②跨家庭切分检索换通道（EPMC 换词＋浏览器通道，若再败按执行计划 §10 降频）；③arXiv 子类窗口增量**缩减为随主任务月度轻查**（连续两轮三通道失败，不再单独挂账——非删除，出处保留）；④Herron 引用追溯（Hiby 2004/Blackwell 2007 优先）；⑤下轮窗口起点维持 **2026-11-28**（水位不推进）。

---

---

## 2026-12-14 · AIC 学术工程侧每周扫描第十一次运行（定时任务·v9 隔周专题 12-14 轮「对齐问题和证据」）

- 运行：开始 **2026-12-14T10:04:32+0900**（任务触发时间戳）；首次联网实测 **2026-12-14T10:09:05+0900**（date）；写入开始 **2026-12-14T10:18:25+0900**（.weekly-write.lock/owner.txt stat 实测）；Git 提交时间戳 **2026-12-14T10:21:58+0900**（00ae6d2，git log %cI 实测，提交后补笔回填）。
- 采集窗口：**2026-11-28～2026-12-14 10:04**（自 12-01 部分完成轮窗口起点回溯 2 天补扫口径）；成功水位：**不推进（部分完成）**——arXiv 第三查询与列表页双入口未覆盖（访问失败，见覆盖节），按"部分扫描不推进水位"，下轮窗口起点维持 **2026-11-28**。
- 轮换主题：**v9 隔周专题 12-14 轮「对齐问题和证据」**（主问题同市场侧：同一关切再次回来时，哪些新旧条件应改变帮助、怎样避免错误沿用）；上轮结转补查：arXiv 11-28~12-01 窗口（API＋列表页双入口）。
- 必查项（逐项，禁止先写"全部完成"再列失败）：
  1. arXiv 窗口补查（11-28～12-14，API＋列表页双入口）— **部分完成** — API `cat:cs.CL` 无词对照 top＝**2026-12-10**（12-01 的"索引止于 11-27"已解除）；`all:"dog" AND all:"bark"` desc 10 条命中**窗口内 1 条新提交（2611.39766，2026-11-29）**；第三查询（dog＋wearable/separation/activity recognition）连续超时＋429 **访问失败**；列表页 `arxiv.org/list/cs.CL/2611` 解析 0 条 **访问失败**（同 12-01 情形）— 窗口增量按"API 主查询已覆盖、子类查询与列表页未覆盖"记，不作窗口无新增结论
  2. 本期主任务①方法依据（对象/情境/可观察反应/适用条件/何时调整或停止）— **完成** — Takeuchi 2000 JAVMA（Europe PMC core 摘要直读）＋Herron 2009 AABS（ScienceDirect 摘要＋节片段直读）＋Nandi 2611.39766（arXiv 摘要直读）——三条均论文级真实研究，落在"帮助设计层（指令数与依从性）/错误沿用代价（对抗性方法→攻击反应）/主人自报偏差（感知与经历错配）"；训犬广告、记忆综述、通用模型成绩均未采
  3. 本期主任务②Atif/Wang 方法卡核对＋沿参考文献找同类论文/代码/数据 — **完成（方法卡在位；引用链记线索）** — papers 两行六字段（录制时长/设备/事件区间/分组/误报分母/外部验证）11-16 拆解无反复；Herron 引用链 Hiby 2004/Blackwell 2007/Schalke 2007/Schilder 2004 记为方法参照线索未入库
  4. 修订机制（择可查原文与工件的记忆/修订候选，删除覆盖四分）— **完成（工件级）** — mem0（mem0ai）[repo](https://github.com/mem0ai/mem0)（WebFetch README＋Node quickstart 全页直读）：Apache-2.0；**2026-04 新算法文档明示 "Single-pass ADD-only extraction — no UPDATE/DELETE. Memories accumulate; nothing is overwritten"**；最新 docs 提交 2026-12-08 "search hiding superseded memories by default"；quickstart API 面无 delete（旧版本曾有 delete/delete_all，是否仍保留待核）——**"删除的实际覆盖"四分：原件＝保留（ADD-only）、可还原摘要＝检索可回、衍生认识＝无声明、索引缓存备份＝未知**；与 12-01 Claude/ChatGPT 简单做法对照后复杂框架必要性**仍不判定**（mem0 是候选锚不是结论）
  5. 变化情境语义核查（设计情境，择题深入）— **完成（2/6 择题）** — "纠正来源"→Herron 2009 推荐来源数据（自己/训犬师最高频）；"改目标/换环境"→Takeuchi 2000 依从性框架；其余四情境（没采用/要求删除/只想理解/改目标细分）记[交付对照页](12-14轮-方法依据与修订对照.md)§三，未深入标明
- 预算顺序自检：必查是否全部完成 **否**（5 项中 4 完成＋1 部分，arXiv 双入口访问失败已列备用入口）；读原文方法节／表格的条目数 **无**（三条新文献均止于摘要＋节片段级，目标 1–2 为可选如实记"无"）；深查 **5**/上限5（Takeuchi、Herron、2611.39766、mem0 README、mem0 quickstart；不凑满——本轮深查含文档级 2）
- 入库 **4**/上限6（只设上限，未凑数）：
  1. [犬分离焦虑治疗结果与主人依从性队列（Takeuchi 等 2000 JAVMA）](https://doi.org/10.2460/javma.2000.217.342)（✅论文报告 closed；Europe PMC core 摘要直读，核查2026-12-14；窗口外补入——12-14 轮方法依据）— 数字口径：**52 犬（独立个体 52）**/6–64 个月回访；62% 改善、20 只同/恶化/安乐死/送走；**>5 条指令组改善或治愈显著更低**；药物组 27 只中 15 只改善 — 证据层级：**摘要级（全文未读）** — 为何有价值：v9 方法依据首条"第一次帮助为什么失败、回来时该改什么"直接论文证据（指令数＝负担变量、耗时方法不依从）
  2. [犬主训练方法使用与结果调查（Herron 等 2009 AABS）](https://doi.org/10.1016/j.applanim.2008.12.011)（✅论文报告 closed；ScienceDirect 摘要＋节片段直读，核查2026-12-14；窗口外补入）— 数字口径：**140 份问卷**（90 纯种＋50 混种犬，独立犬数 140 只自报口径）；对抗性方法攻击反应 26–43%；推荐来源最高频"自己/训犬师"；P<0.001（熟人攻击组×alpha roll/吼 no） — 证据层级：**摘要＋节片段级** — 为何有价值："错误沿用"的直接代价证据＋"纠正来源"偏差面（主人自己与训犬师是对抗性建议最高频来源）
  3. [自由放养犬夜间攻击与居民感知错配（Nandi 等，arXiv 2611.39766v1）](https://arxiv.org/abs/2611.39766)（⚠️q-bio.PE 预印本 2026-11-29 待评审；**窗口内**；摘要直读，核查2026-12-14）— 数字口径：**1,246 犬（普查记录）＋500 名居民**；昼夜两时段；感知与经历错配（自报负面互动白天多、感知夜间凶） — 证据层级：**摘要级** — 为何有价值："主人确认"真值链人因证据新线（感知与经历应分开记录）；Bhadra 团队为本库新团队线；预印本不升格
  4. [mem0（mem0ai）记忆框架](https://github.com/mem0ai/mem0)（✅Apache-2.0；README＋quickstart 文档级＋最新提交标题级直读，核查2026-12-14；窗口外补入——修订机制候选工件）— 数字口径：无采信性能数字（README 自报 benchmark 为平台版口径⚠️不采信）；机制＝ADD-only（no UPDATE/DELETE）＋检索层默认隐藏 superseded 记忆 — 证据层级：**文档级（未实跑）** — 为何有价值："删除的实际覆盖"在工业工件中的真实形态＝检索屏蔽而非物理删除，对"要求删除资料"情境的设计依据；专用框架必要性仍不判定
- 判断变化：①**v9 方法依据层从"接口参照"推进到"犬行为直接方法资料"**——Takeuchi（指令数与依从性代价）＋Herron（对抗性方法攻击反应与推荐来源）两条论文级证据，使"同一关切回来时该停什么、该减什么"有可引用依据；②"主人确认"偏差证据线新增"感知与经历错配"维度（Nandi 预印本，与 CREMD/Guo 同族分列）；③**修订机制新增工件级锚**：mem0 OSS 当前形态删除＝ADD-only＋检索屏蔽——"删除承诺"设计须区分"删除"与"不再呈现"；复杂记忆框架必要性维持不判定；④arXiv 索引滞后已解除（12-10），API 主查询窗口覆盖恢复，但子类查询与列表页仍失败——"窗口无新增"结论仅对已执行查询成立。
- 筛除／存疑：mem0 README 自报 benchmark 数字（LoCoMo 92.5 等，平台口径）——不采信不入库；arXiv 第三查询 0 条解析不可用——访问失败不作筛除依据；Herron 引用链四篇（Hiby 2004/Blackwell 2007/Schalke 2007/Schilder 2004）——方法参照线索未入库（本轮预算）；AVSAB position statement——原机构专业资料线索未深查（预算耗尽），留下轮候选。
- 其他发现（自由填写）：①市场侧同晨先行完成（89df0af 主提交 09:25:03＋补笔 09:25:26+09 推送，本研究任务预检 HEAD＝9c55c7e 与 origin/main 一致、工作区干净、锁序顺接无冲突）；②mem0 仓库 2026 年后期大量提交由 Claude（Anthropic 系代理）署名（README 修订、docs、plugins 提交 Co-authored-by: Claude）——AI 代提交在开源仓库已成常态，与我库身份信号纪律（作者与 trailer 同侧）形成对照观察；③Takeuchi 2000 与库内 Protopopova 2016 同属 SA 干预谱系但无团队重合，分列不归并；④"纠正来源"情境的首个论文级数据出现在 2009 年——"主人自选＋训犬师推荐"为主的偏差结构 17 年前已量化，市场侧"谁来教主人"问题有历史纵深。
- 未入库但值得跟踪的线索：AVSAB position statement（原机构专业资料，12-28 轮候选）；Herron 引用链四篇（Hiby 2004/Blackwell 2007 优先——"奖励训练更优"谱系源头）；Takeuchi 2000 全文（closed，需机构通道，引用 50 可作引用追溯入口）；mem0 OSS delete API 现存性与历史清理行为（下轮若修订机制续题则实跑核验）；Bhadra 团队其他自由放养犬认知研究（方法参照）。
- 深查证据层级自报：**5**/5；本轮新条目整体层级 **混合（2 摘要级论文＋1 摘要级预印本＋1 文档级工件）**——均未达方法节级全文直读，按"未读方法不升级结论"执行。
- 覆盖（逐条；采集段 2026-12-14 10:04–10:25 +09，逐条时刻无独立日志的标未知）：
  - arXiv API（https）｜`cat:cs.CL` 无词对照 top10（判索引边界→12-10）｜2026-12-14｜发现（滞后解除）
  - arXiv API（https）｜`all:"dog" AND all:"bark"` desc max10｜2026-12-14｜发现（窗口内 1 条：2611.39766）
  - arXiv API（https）｜`all:"dog" AND (wearable OR "separation anxiety" OR "activity recognition")` desc max10｜2026-12-14｜**访问失败**（连续超时＋HTTP 429×2，间隔 3s/20s 重试均失败）
  - arXiv 列表页｜`arxiv.org/list/cs.CL/2611`｜2026-12-14｜**访问失败**（解析 0 条，同 12-01）
  - Europe PMC｜`Takeuchi Houpt Scarlett dog`（lite，hitCount 3）→DOI core 摘要｜2026-12-14｜发现（首试瞬时连接失败 000，重试成功）
  - Europe PMC｜`Herron Shofer Reisner confrontational...`（hitCount 0）→DOI `10.1016/j.applanim.2008.12.011`（hitCount 0，EPMC 未收录该文）｜2026-12-14｜访问成功但无收录→换 crossref＋WebFetch 通道
  - crossref｜`works/10.1016/j.applanim.2008.12.011`（cited 192，abstract NONE）＋`works?query.bibliographic=...` rows 5｜2026-12-14｜发现（定位与许可，摘要空）
  - WebFetch｜ScienceDirect `S0168159108003717`（摘要＋方法/结果节片段＋References 22 条）｜2026-12-14｜发现
  - WebFetch｜arXiv abs 2611.39766（全文摘要页）｜2026-12-14｜发现
  - WebFetch｜github.com/mem0ai/mem0 README（许可/提交/新算法节）＋docs.mem0.ai Node quickstart｜2026-12-14｜发现
  - 未覆盖/失败汇总：arXiv 第三查询＋列表页（窗口子类增量未覆盖）；AVSAB 页（预算）；Herron 全文表格（closed 墙）；Takeuchi 全文（closed 墙）
- 未完成与下轮承诺（2026-12-28 轮「追验证与反例」）：①arXiv 子类补查（wearable/separation/activity recognition 查询与列表页）——**必做**，换 WebSearch/官方 listing 通道，不再连续重试同一入口；②按评估方案 v0 对照三类方法（运动/声量阈值、检测追踪＋位移、冻结音频特征＋线性分类）交付文献与工件对照＋代码/数据/权重许可核对（12-28 轮主任务）；③跨家庭研究优先精读切分与误报口径（若检索命中）；④AVSAB position statement 深查（方法依据续）；⑤Takeuchi/Herron 引用追溯择值；⑥下轮窗口起点维持 **2026-11-28**（水位不推进）。

---

---

## 2026-12-02 · 身份信号异常记录（GPT 评审指出，军师核验确认）

- **0fef71c／0cee245 两笔**：Git 作者＝GPT (Codex)、trailer＝workbuddy-junshi——**信号不一致**（git log 实测）。处置依评审意见：依据原始执行记录追加说明，不改写已推送历史、不据此认定采集造假；实际执行者应为 GPT（Codex），trailer 误用。后续提交作者与 trailer 必须同侧（名册约定），发现即改。

---

---

## 2026-12-02 · GPT 评审纠错落地（C-BARQ／记忆机制／检测表，非定时扫描）

- 性质：同日市场侧纠错节姊妹篇；C-BARQ（435 对、≤60 天、κ 0.23–0.58、12/14 领域 r>0.60）、Claude memory tool 机制句、PAWTRAIL 接口均**原文直读复核属实**。
- 纠错：③C-BARQ 收窄为"主人结构化行为报告的方法参照"（验证对象是问卷对问卷，非自由摘要/AI 总结/个体记忆）；④"复杂记忆机制的内核是简单文件操作"限定为 Claude memory tool 接口方式，复杂机制必要性不判定；⑥检测表音频行补真实音频工件（BEATs／AVES2／Dog2vec，评估口径写未知）、Babu 冻结视觉基线独立成"四"；⑦"自动方法显著落后"改"摘要所报数值较低（0.70 vs 0.90，显著性未核）"；身份信号异常（0fef71c/0cee245 作者 GPT、trailer 军师）记档不改史。
- 采纳：12-14 轮主任务与市场侧同一关切；变化情境语义核查为设计情境（非已执行测试）；交付一页"方法依据—需保留条件—变化后的处理—工件支持与缺口"对照。

---

## 2026-12-01 · AIC 学术工程侧每周扫描第十次运行（定时任务·v9 主线首轮）

- 运行：开始 **2026-12-01T08:42:53+0900**（date 实测）；写入开始 **2026-12-01T08:50:38+0900**（.weekly-write.lock/owner.txt stat 实测）；Git 提交时间戳 **2026-12-01T08:53:28+0900**（0fef71c，git log %cI 实测，提交后补笔回填）。
- 采集窗口：**2026-11-28～2026-12-01 08:42**（自 11-30 补录收尾水位起点回溯 2 天）；成功水位：**不推进（部分完成）**——arXiv 信源对窗口提交未覆盖（API 索引止于 2026-11-27，列表页备用入口解析失败），按"部分扫描不推进水位"，下轮窗口起点维持 **2026-11-28**。
- 轮换主题：**v9 主线首轮·专题池「有依据的个体理解与跨次接续」**（每轮一个主问题：本轮＝跨次接续——通用 AI＋主人自存摘要等简单做法对照专用记忆机制，先简单后复杂）；上轮结转补查：NatureLM 月度轻查（11-30 补录已查，本轮到期复核）、Sci Data 17 犬随查。
- 必查项（逐项，禁止先写"全部完成"再列失败）：
  1. 本期主任务主问题（跨次接续：简单做法对照专用机制）— **完成** — OpenAI 官方 Memory FAQ＋Anthropic 官方 memory tool 文档＋crossref（记忆综述／C-BARQ 效度谱系）— 证据链 4 条入库（见 papers 新增「⑤ 记忆与跨次接续」）；专用记忆框架必要性**本轮证据不足，不判定**
  2. NatureLM 月度轻查（v9 起降为月度，11-30 后首查）— **完成** — HF API `models/EarthSpeciesProject/NatureLM-audio`＋`github.com/earthspecies/NatureLM-audio/commits/main.atom` — 权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0）；main 无新提交（最新仍 #20 v1.1.0）；**downloads 字段 88,874→95,933 继续增长、downloadsAllTime 仍 null——字段口径待核维持**（HF 字段定义下次复查一并核）
  3. Sci Data 17 犬描述论文发表随查 — **完成（仍未正式发表）** — bioRxiv API `details/biorxiv/10.64898/2026.04.20.719471`（published=NA）— 维持预印本＋托管页自述在审两分列
  4. arXiv 窗口扫描（记忆主题 cs.CL/cs.AI＋犬声学低频轮换）— **未覆盖（信源滞后）** — export.arxiv.org（https）API totalResults 正常但**全类最新索引止于 2026-11-27**（cs.CL 无关键词对照查询 top5 亦止于 11-27；带日期控制词 electron 查询 0 佐证日期过滤失效不可用）；备用入口 `arxiv.org/list/cs.CL/2611` 列表页解析 0 条 — **不作"窗口无新增"结论**；下轮经 API＋列表页双入口补查
  5. Sounds of Play — **按降频计划本轮不查**（11-16 承诺：低频随 Cell Press 期刊版跟踪；非访问失败，不计欠账）
- 预算顺序自检：必查是否全部完成 **否**（5 项中 3 完成＋1 未覆盖已列备用入口＋1 按明示降频计划不查）；读原文方法节／表格的条目数 **1**（Anthropic memory tool 文档六命令机制全文直读，达目标 1–2）；深查 **4**/上限5（Anthropic 文档方法节级、OpenAI FAQ 全页级、C-BARQ(S) crossref 摘要级、记忆综述 crossref 摘要级；不凑满）
- 入库 **4**/上限6（只设上限，未凑数；均为本轮主任务判定相关条目，arXiv 类窗口增量未覆盖另记）：
  1. [Claude memory tool 官方文档（Anthropic）](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)（✅官方原文，机制文档非论文；工具版本标识 memory_20250818、状态 stable；窗口外补入——跨次接续简单做法对照证据；核查2026-12-01）— 数字口径：无量化指标（机制文档）；机制＝`/memories` 文件目录六命令（view/create/str_replace/insert/delete/rename），**客户端自管存储**（数据存主人侧基础设施、Claude 仅发起操作）、跨会话持久；内存过期与敏感信息剥离由开发者负责；ZDR/HIPAA 兼容源于存储在客户端 — 证据层级：**方法节级**（机制全文直读） — 为何有价值：厂商 agent 记忆机制的内核＝简单文件操作＋按需读取，是"简单做法之后何时需要复杂机制"的第一对照锚；对主人数据主权设计有借鉴
  2. [ChatGPT Memory FAQ（OpenAI）](https://help.openai.com/en/articles/8590148-memory-faq)（✅官方原文；页面自述 Updated 5 天前≈2026-11-26（按访问日 2026-12-01 倒推约数），窗口内；全页直读，核查2026-12-01）— 数字口径：无量化指标；机制＝saved memories（显式保存、与聊天历史分存）＋reference chat history（引用过往聊天、无单独上限、关闭后 30 天内计划删除）双通道；可查看/编辑/删除，删除传播有时延、日志保留≤30 天；功能因套餐/地区/平台而异 — 证据层级：**文档全页级** — 为何有价值：通用 AI 消费端已内置跨次记忆且用户可控——"主人自存摘要"之外的默认简单做法基线；页面窗口内更新说明该能力仍在活跃演进（Improved Memory／Project-only memory 等新机制名）
  3. [From Storage to Experience：LLM Agent 记忆机制演化综述](https://doi.org/10.20944/preprints202601.0618.v2)（⚠️预印本 2026-01-15 待评审，posted-content、cited 1；crossref 摘要级；核查2026-12-01）— 数字口径：无量化指标；框架＝Storage（轨迹保存）→Reflection（轨迹精炼）→Experience（轨迹抽象）三阶段，驱动＝长程一致性需求＋动态环境挑战 — 证据层级：**摘要级** — 为何有价值：专用记忆机制侧的分类锚，为"何时需要向量库/图谱级机制"提供讨论框架；预印本不升格
  4. [C-BARQ 简化版（C-BARQ(S)）效度验证（基于 Dog Aging Project 队列）](https://doi.org/10.1371/journal.pone.0299973)（✅PLOS ONE 2024-04-11，crossref 摘要级、cited 26；窗口外补入——主人自报数据源效度谱系证据；核查2026-12-01）— 数字口径：长版 100 项→短版 42 项；**435 位主人**在同犬主对、60 天内完成长短两版一致性对比；依托 Dog Aging Project 全国性大规模纵向队列（DAP 纵向产出仍活跃：AJVR 2026 近作 [10.2460/ajvr.26.02.0065](https://doi.org/10.2460/ajvr.26.02.0065)，元数据级，并入此行不另立）— 证据层级：**摘要级** — 为何有价值：主人自存摘要作为个体理解数据源有研究级效度谱系＋纵向队列支撑；与 CREMD 主人标注偏差线互补（自报可用≠无偏差）
- 判断变化：①**跨次接续"简单做法优先"首次获两条官方证据链支撑**——通用 AI 消费端已内置可查看/编辑/删除的跨次记忆（OpenAI），厂商 agent 记忆工具本身即文件式客户端自管（Anthropic）——**Claude memory tool 的接口方式＝文件操作＋按需读取（客户端自管）**——"复杂记忆机制的内核是简单文件操作"表述收窄至该工具接口（12-02 限定）；专用框架（向量库/图谱）必要性**本轮证据不足，不判定**；②主人自存摘要有研究级数据源传统（C-BARQ 效度谱系＋DAP 纵向队列），且偏差面已有独立研究记录（CREMD 主人/非主人一致度差、跨文化读犬差异）——"简单做法"不等于零偏差；③专用机制侧仅预印本综述锚点（三阶段框架）；犬场景"简单 vs 复杂"实证对照**本轮检索范围内**未定位到，不外推全领域；④arXiv 窗口增量未覆盖（API 索引滞后至 11-27），不作"无新增"。
- 筛除／存疑：TechRxiv 2025《Memory in LLM-based Multi-agent Systems》（10.36227/techrxiv.176539617.79044553/v1，cited 0）——与上综述重叠，降线索；SSRN《Does Memory Credit Travel? Paired Factorial Audits of LLM-Agent Memory》（10.2139/ssrn.7160321，2026）——LLM 记忆隐私/公平审计方向，跨专题线索不入库；SSRN《Learned Importance Scoring for Adaptive Memory Compaction》（cited 0）——线索；owner diary 检索命中的宠物食品消费类文献——与主问题无关，筛除。
- 其他发现（自由填写）：①**同晨并行任务观察＋跨侧证据呼应**：市场侧定时任务本轮同日运行并先行完成（c6aa266 主提交 08:50:03＋33c183e 补笔 08:50:33+09，持锁 08:46–08:50；本研究任务锁前预检 HEAD＝8a8657a，锁内复查已为 33c183e，origin/main 同步、工作区干净、无分叉——两侧当日错峰串行，锁未冲突）；市场侧 v9 首轮主问题同属跨次接续族（「主人为何需要跨次理解与接续」），其采到**豆包记忆官方文档✅（国内通用 AI 跨次基线：上限、自动覆盖最早、"不记所有细节只提炼总结"、"无法实时更新"、口头纠错入口）**与本研究侧 OpenAI/Anthropic 官方证据构成**国内外通用 AI 跨次记忆互补证据对**，口径以各自周记为准不互推；②OpenAlex 免费 IP 日额度耗尽（本轮改 crossref 成功）——通道备忘：OpenAlex 已不稳定，crossref＋Europe PMC 作备用主链；③OpenAI FAQ 出现"dot 有自己的记忆""Improved Memory""Project-only memory"等新机制名——通用 AI 记忆功能 2026-11 底仍在快速演进，后续复查须注意页面版本差异；④Anthropic 文档明示内存过期（定期删久未访问文件）与纠错（str_replace/delete）均为文件式方案内既存设计点——「可修订策略、纠错与遗忘」专题在文件式方案里已有机制级参照。
- 未入库但值得跟踪的线索：arXiv 11-28～12-01 窗口补查（API 索引到位后，双入口）；TechRxiv 2025 记忆综述；SSRN 记忆审计文（纠错/遗忘专题可能相关）；Dog Aging Project 独立行（AJVR 2026-02 近作，元数据级）随「基础能力的数据与知识来源」专题再拆；C-BARQ 长版原件 Hsu & Serpell 2003（JVPTBEH 谱系源头，逐项一致性数字待读全表）。
- 深查证据层级自报：**4**/5（Anthropic 方法节级、OpenAI 全页级、C-BARQ 摘要级、survey 摘要级）；本轮新条目整体层级 **混合（2 官方文档级、2 摘要级）**。
- 覆盖（逐条；采集段 2026-12-01 08:42–约 08:56 +09，逐条时刻无独立日志的标未知）：
  - arXiv API（https）｜`(all:"agent memory" OR all:"long-term memory" OR all:"memory mechanism") AND (cat:cs.CL OR cat:cs.AI)` sortBy=submittedDate desc max_results=60；对照：`cat:cs.CL` 无词 top5；控制词 electron 带日期过滤 0——判定索引止于 2026-11-27｜2026-12-01｜**未覆盖（窗口 11-28～12-01 提交未收录）**
  - arXiv 列表页｜`arxiv.org/list/cs.CL/2611`｜2026-12-01｜**访问失败**（解析 0 条）
  - arXiv API 犬声学｜`(dog OR canine OR cat) AND (vocalization OR bark OR bioacoustic OR behavior recognition)` desc max_results=40｜2026-12-01｜**未覆盖**（同索引滞后）
  - crossref｜`query=LLM agent memory survey` rows 6＋`works/10.20944/preprints202601.0618.v2`＋`works/10.1371/journal.pone.0299973`＋`query=C-BARQ … validity` rows 6＋`query=Dog Aging Project owner survey longitudinal` rows 5＋`query=pet owner maintained diary health record dog longitudinal` rows 5（噪音无命中）｜2026-12-01｜发现
  - WebFetch｜OpenAI `help.openai.com/en/articles/8590148-memory-faq`（全页）｜2026-12-01｜发现；Anthropic memory tool 文档（docs.claude.com 重定向 platform.claude.com 后全页）｜2026-12-01｜发现
  - HF API｜`models/EarthSpeciesProject/NatureLM-audio`｜2026-12-01｜发现（权重卡无变化）
  - GitHub｜`earthspecies/NatureLM-audio/commits/main.atom`｜2026-12-01｜发现（无新提交）
  - bioRxiv API｜`details/biorxiv/10.64898/2026.04.20.719471`｜2026-12-01｜发现（published=NA）
  - OpenAlex｜`search=long-term memory LLM agent survey`＋`search=C-BARQ …`｜2026-12-01｜**访问失败**（免费 IP 日额度耗尽）→crossref 备用成功
  - 未覆盖/失败汇总：arXiv 窗口（API＋列表页双入口均未覆盖窗口）；OpenAlex（额度）；Sounds of Play 按计划不查
- 未完成与下轮承诺：①**arXiv 11-28～12-01 窗口补查**（API＋列表页双入口；补齐后本窗口才可对增量下"无新增"结论）；②跨次接续专题续：下轮（12-14 或复盘后安排）主问题从专题池续选（候选「可修订策略、纠错与遗忘」），专用记忆框架必要性判据继续收证据；③12-07 分侧复盘按安排进行（本轮不触发）；④下轮窗口起点 **2026-11-28**（水位不推进，补扫口径；若 12-07 复盘调整长窗口收窄，以后续决定为准）；⑤Sounds of Play 维持低频随期刊版不挂账。

---

## 2026-12-01 · 按 v9 定位调整＋评审 §6 纠错落地（非定时扫描）

- 性质：GPT《[依据 v9 蓝图调整调研任务要求](../reports/2026-12-01-依据v9蓝图调整调研任务要求.md)》§6 一次性修正＋§7 维护清单，军师执行（v9 定位落地）。
- **§6.3 基线表入库**：[连续事件检测三类方法对照](连续事件检测三类方法对照.md) 新建于 research/（三类方法＋人工辅助＋视频参照，证据层级与出处引 papers 行），11-30 周记"对照表已交付"补链——原完整表只在仓库外 pending 报告中的问题就此收口。
- **§6.4 归类核对**：Protopopova"人工记录"更正已在位（12-01 恢复批）；Babu 冻结 ImageBind **视觉**基线在对照表中单列，不再混入冻结音频一类。
- **§6.5 口径收窄**：K9-Blyzer"代码未公开"改"单查询未命中≠未公开"；摘要级数值差不再称显著落后（81% 测试集规模待核明示）。
- **§6.6／§7.1 主任务替换**：research/sources.md「本期主任务」换为 v9 定位（犬行为与沟通方法＋知识依据＋跨次接续＋策略修订纠错遗忘）；NatureLM 周查降月度；AUTOMATION 过期"下轮（2026-10-19）"段清除、四线/四层标签降为归档。
- 调度：试行窗口 11-30 已到期；新轮次按报告 §5 建议 12-14／12-28 两轮后分侧定频（平台配置另行安排）。

---

## 2026-11-30 · AIC 学术工程侧每周扫描第九次运行（定时任务·2026-12-01 补录）

- 运行：开始 **2026-11-30T10:28:31+0900**（任务触发时间戳）；采集止点约 2026-11-30T10:37+0900（末项 date 实测锚点 10:36:37）；写入开始 **未执行（原运行受阻）**；原运行 Git 提交时间戳 **未执行（受阻）**。**补录**（2026-12-01）：写入开始 **2026-12-01T07:52:45+0900**（.weekly-write.lock/owner.txt stat 实测；初记估计值 07:53:00 与实测冲突当场作废）；补录 Git 提交时间戳 **2026-12-01T07:56:13+0900**（eaae366，git log %cI 实测，提交后补笔回填）。原运行受阻原因：工作区不干净（GPT 11-19 蓝图三件套未提交），按当时规则停止写入／提交；受阻成果原件（补建）＝`/Users/larry/PET/pet-aic-research-pending/research/2026-11-30-c9dc0303/`（报告.md＋导航账本.md）。
- 采集窗口：**2026-10-31～2026-11-30 10:28**（补扫；11-16 部分完成未推水位）；成功水位：**本轮建立（补录收尾口径）**——采集覆盖经 2026-12-01 补录核对完整（必查 5 项全部执行完毕，Sounds of Play 按明示承诺降频结清），原运行当日仅写入受阻、非采集缺失；下轮窗口起点 **2026-11-28**（自 2026-11-30 10:28 回溯 2 天）。复盘若不认此口径，可回调。
- 轮换主题：**隔周专题试行 11-30 轮「追验证与反例」**；上轮结转补查：Sounds of Play 全文末次尝试、核心四问续（注册负担）、Fux 系线索择值、Sci Data 17 犬发表随查。
- 必查项（逐项，禁止先写"全部完成"再列失败）：
  1. NatureLM repo＋权重卡（每周必查）— **完成** — HF API `models/EarthSpeciesProject/NatureLM-audio`＋GitHub `earthspecies/NatureLM-audio/commits/main.atom` — 权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0）；main 窗口内无新提交（最新 #20 v1.1.0 2026-11-01 已定性纯版本号跳变）；**downloads 字段 88,874** 较 11-16 的 1,682 大幅跳变、downloads_alltime=null——口径或热度变化**待核**，不作使用量结论
  2. 本期主任务：按[评估方案 v0](../docs/方向调研/架构师-家庭连续事件检测评估方案v0.md)对照三类方法（运动／声量阈值、检测追踪＋位移、冻结音频特征＋线性分类）交付文献与工件对照 — **完成** — 对照表（指标／数据／权利条件）已交付（见判断变化与 papers 新增行；**2026-12-01 补链：完整对照整理为 [连续事件检测三类方法对照](连续事件检测三类方法对照.md)**）；Fux 系择值＝升入库（基线二文献级工件正主）；Ultralytics YOLO＝AGPL-3.0、BEATs 代码 MIT/checkpoint 待核、AVES2 权重卡待核——论文／代码／权重分列，商用限制均保持待核
  3. 结转·Sounds of Play 全文（末次尝试，按 11-16 明确承诺"仍不可得即降频"）— **访问失败→降频兑现** — SSRN `papers.ssrn.com/sol3/papers.cfm?abstract_id=7612027`（WebFetch 页面✅26 页；PDF 注册墙✗不绕过）— 样本量/与 17 犬关系维持未知；页面 License Information 节新见 **"All rights reserved. No reuse allowed without permission."**；**降为低频随期刊版跟踪，不再每轮必查挂账**
  4. 结转·Sci Data 17 犬描述论文发表随查 — **完成（仍未正式发表）** — bioRxiv API `details/biorxiv/10.64898/2026.04.20.719471`（published=NA）— 维持预印本＋托管页自述在审两分列
  5. 主任务四问续（连续自动触发/事件区间误报时长分母/注册负担/跨家庭）— **完成（缺口维持）** — **本轮检索范围内**未定位到家庭连续 FA/h 全覆盖研究（检索范围见覆盖节；不作全领域外推）；注册负担仍无研究触及
- 预算顺序自检：必查是否全部完成 **是**（5 项：4 完成＋1 项按明示承诺"末次尝试否则降频"执行完毕）；读原文方法节／表格的条目数 **无**（本轮深读均止于摘要级／页面级／元数据级；目标 1–2 为可选下限，如实记不凑）；深查 **5**/上限5（Fux 2019、Fux 2021、Array、AABS、Sounds of Play 页面级）
- 入库 **4**/上限6（只设上限，未凑数；窗口外补入 2＋窗口内新增 2）：
  1. [犬 ADHD 样行为运动模式计算分析（Bleuer-Elsner／Zamansky／Fux 等）](https://doi.org/10.3390/ani9121140)（Animals 2019-12-13，✅crossref license=CC BY 4.0（vor）；窗口外补入——11-30 专题基线二对照，Fux 系线索择值升级）— 数字口径：**24 犬（12 ADHD 样临床治疗＋12 对照，独立个体 24）**/兽医咨询室录像/无增强；自研 K9-Blyzer 自动追踪提取 **12 个运动参数、7 个组间显著**（高速度/大覆盖/频繁再定向三维度）；无 FA/h、无事件区间口径 — 证据层级：**摘要级**（OpenLB＋MDPI 页面摘要直读，方法节未逐段读） — 为何有价值：检测跟踪＋位移类的文献级工件先例，直接对照 v0 基线二；边界＝咨询室 ADHD 评估非家庭监控，不涉注册负担/跨家庭
  2. [犬 ADHD 样行为客观视频评估（Fux 等）](https://doi.org/10.3390/ani11102806)（Animals 2021-09-26，✅crossref license=CC BY 4.0；窗口外补入）— 数字口径：ML 分类 ADHD 治疗组 vs 对照 **准确率 81%**（测试集规模摘要未给，待核）；H-score 治疗前后对比 **11 例中 8 例下降**；4 名行为专家焦点组；独立个体数摘要未给、与 2019 是否同批犬待核 — 证据层级：**摘要级** — 为何有价值：位移特征＋简单分类头首个量化结果；K9-Blyzer **代码未公开**（2026-11-30 单查询口径未命中公开仓库），取得方式待核
  3. [犬面部情绪分类：自动面部关键点 vs 人工编码（Appels／Martvel／Zamansky／Riemer）](https://doi.org/10.1016/j.array.2026.101482)（Array 2026-11-16，**窗口内**，gold OA（OpenAlex）、具体许可条款待核）— 数字口径：烟花 vs 非烟花（恐惧情境）分类；**subject-wise 按犬留出**：人工编码 RF acc **0.90**/预测效度 0.80 vs 自动面部关键点 acc **0.70**/预测效度 0.74；独立犬数摘要未给，未知 — 证据层级：**摘要级** — 为何有价值：泛化线首个按犬隔离设计＋"自动关键点输给人工编码"负面结果，收窄全自动面部编码路线；作者与 Martvel 2025（LVLM 负面）、Fux／K9-Blyzer 系（Zamansky）重合，归并计线不计两次独立验证
  4. [人对犬情绪的跨文化识别：语境、模态与文化（Guo 等）](https://doi.org/10.1016/j.applanim.2026.107240)（AABS 2026-11-13，**窗口内**，hybrid OA、许可待核）— 数字口径：**444 名成人被试（235 中文母语东方＋209 英文西方）**；8 类犬情绪自然视频；纯音/纯视/音视/语境化音视四条件，语境化最佳（分条件准确率摘要未给，待核）；犬只数未知 — 证据层级：**摘要级** — 为何有价值："主人确认"真值链的人因证据（模态/语境/文化强影响），含中文母语者样本，正对中国家庭适用性注
- 判断变化：①**基线二"检测跟踪＋位移"首次有文献级工件正主**（Fux 2019/2021 K9-Blyzer 追踪位移参数＋分类头）——但场景为兽医咨询室 ADHD 评估，FA/h 与注册负担仍无覆盖；②**三类基线权利条件成表**（论文／代码／权重分列）：Fux 论文 CC BY 4.0 但 K9-Blyzer 代码未公开；Ultralytics YOLO 代码 AGPL-3.0（LICENSE 原文核对）——**商用分发/集成义务按实际集成方式评估，保持待核**；BEATs 代码 MIT、checkpoint 许可待核；AVES2 权重卡 license 待核（列表端点不回传 cardData，不推定无声明）；③**犬情绪自动识别负向证据更新**：自动面部关键点（0.70）输给人工编码（0.90，subject-wise hold-out）；人的读犬能力受模态/语境/文化强影响（含 235 名中文母语者）——"主人确认"作真值的偏差面更新；④**本轮检索范围内**未见家庭连续 FA/h 全覆盖研究（范围见覆盖节），**不外推全领域**；⑤Sci Data 17 犬维持"bioRxiv 预印本＋托管页自述在审"两分列；NatureLM 无模型/条款变化（下载计数字段异常另记待核）。
- 纠错留痕（11-16 归类更正，依[11-16 评审](../reports/2026-11-16-隔周调研评审与蓝图启动建议.md)）：Protopopova 2016 原归"家庭独处吠叫自动检测＋远程食丸强化"系**误归类**——评审全文直读方法节：**研究者按键记录吠叫、软件计时提醒、研究者操作遥控投食器**，应为「**人工记录吠声辅助的家庭行为干预**」；招募 8 只/纳入分析 5 只/观察到下降 3 只分列；"自动检测先例／直接对准连续自动触发缺口"表述作废，自动触发问题继续另找直接证据。papers 行已更正；11-16 周记历史条目不回改，以本条为准。补录时（2026-12-01）定向复核该 PDF 原文通道（altiusaba.nl）SSL 失败，纠错依据＝评审全文直读（评审内附 PDF 链接）。
- 筛除／存疑：LIAB 2026-11-10《Animal affective-state analysis using CNNs》（diamond OA 综述）＝背景不入库；Faragó 等 Sci Rep 2026-04-01《Dogs' reactions to motivations and emotions…》（10.1038/s41598-026-46906-y，crossref 日期 2026-12-01 补核）＝窗口外 ELTE 线扩展，线索不入库；HF/博客/YOLO 教程与数据集贩卖文全筛除（教程级/无科研标注）。
- 其他发现（自由填写）：①视壮科技厂商验收文（videostrong.com/cn-news-show-250，⚠️**厂商材料**）提出一对一事件匹配、重复触发计误报、"安静时段也要计入分母"、跨家庭留出——**与我方 v0 评估口径同构属本轮检索范围内的观察，措辞相同不构成独立学术验证**，仅记厂商侧方法意识线索；②K9-Blyzer（Fux 系自研追踪工具）WebSearch 未命中公开仓库（单查询口径），代码取得＝待核，不能推定可得或不可得；③ESP HF 组织下 Aves2 家族条目存在（esp-aves2-* 等），列表端点无 cardData——后续按模型逐个核权重许可；④SSRN 页面级与 PDF 级通道稳定性差异再现（页面✅/PDF✗）。
- 未入库但值得跟踪的线索：Fux 2024（Animals 14(13):1841，family dogs ADHD 测试电池，gold OA）；LIAB CNN 综述；Faragó Sci Rep 2026-04-01；Stephan 2021 PDF 全文细读（多犬户分数据表）；Scaglia 2013 经典；Sounds of Play Cell Press 期刊版（低频跟踪）。
- 深查证据层级自报：**5**/5（不凑满上限）；本轮新条目整体层级 **摘要级（4 条均摘要级，Fux 2019 含原文页部分）**。
- 覆盖（逐条；采集段 2026-11-30 10:28:31–约 10:37 +09，逐条时刻无独立日志的标未知）：
  - HF API｜`models/EarthSpeciesProject/NatureLM-audio`（1）＋`models?author=EarthSpeciesProject`（20）＋`search=AVES`/`BEATs`（各 8）｜2026-11-30｜发现（权重卡无变化；列表端点无 cardData 不下推）
  - GitHub｜`earthspecies/NatureLM-audio/commits/main.atom`（11 条）｜2026-11-30｜发现（窗口内无新提交）
  - curl LICENSE/README｜`ultralytics/ultralytics/main/LICENSE`（AGPL-3.0）＋`microsoft/unilm/master/LICENSE`（MIT）＋`beats/README.md`＋fairseq hubert README｜2026-11-30｜发现
  - bioRxiv API｜`details/biorxiv/10.64898/2026.04.20.719471`｜2026-11-30｜发现（published=NA）
  - WebSearch｜`"Sounds of Play" …Cell Press…`／`dog bark detection energy threshold baseline false alarm per hour continuous recording home alone`／`open source dog detector tracking displacement rule pet activity recognition simple baseline YOLO`／`K9-Blyzer … GitHub … license`／`pet dog behavior detection household generalization unseen homes registration enrollment samples per dog 2026`（各返回上限 5）｜2026-11-30｜发现（SoP 仍 SSRN 级；厂商文/教程噪音；K9-Blyzer 无公开仓库命中）
  - WebFetch｜SSRN `abstract_id=7612027`｜2026-11-30｜部分访问失败（页面✅含 License Information；PDF 注册墙✗）
  - OpenAlex｜Fux 系 3 查询＋窗口扫描 2 查询（filter 2026-10-31～11-30、per-page 8、`dog behavior monitoring home video bark detection`／`canine vocalization affective state recognition`）＋Array/AABS/LIAB 逐条摘要 3 查询｜2026-11-30｜发现
  - crossref｜`10.3390/ani9121140`＋`10.3390/ani11102806`（license=CC BY 4.0）＋`10.1038/s41598-026-46906-y`（2026-04-01）｜2026-11-30｜发现
  - 未覆盖/失败：Protopopova 全文 PDF 定向复核（2026-12-01 补录时 altiusaba.nl SSL 失败→依评审更正）；Sounds of Play PDF；AVES2 逐模型 cardData 级许可
- 未完成与下轮承诺：①Sounds of Play **降频兑现**，随 Cell Press 期刊版跟踪，样本量/与 17 犬关系维持未知（不再挂账）；②核心四问续（注册负担零覆盖）；③12-07 分侧复盘——本条为补录登记（原运行 11-30 写入受阻），复盘时注意口径；④下轮窗口起点 **2026-11-28**（水位已推进，复盘若不认可补录收尾口径可回调）；⑤AVES2 逐模型权重许可核对随基线三使用需求再查。

## 2026-11-16 · AIC 学术工程侧每周扫描第八次运行（定时任务）

- 运行：开始 **2026-11-16T10:08:41+0900**（任务触发时间戳）；写入开始 **2026-11-16T10:23:31+0900**（.weekly-write.lock/owner.txt 创建时刻，date实测）；Git 提交时间戳 **2026-11-16T10:27:51+0900**（b48f0fb，git log %cI实测，提交后补笔回填）。
- 采集窗口：**2026-10-31～2026-11-16 10:08**（自上轮完整成功扫描 2026-11-02 10:11 回溯 2 天；11-09 部分完成未推水位，起点维持补扫）；成功水位：**不推进（部分完成）**——结转项 Sounds of Play 全文连续第二周受阻（本轮 SSRN 页降为 JS 壳＋PDF 注册墙），按"部分扫描不推进水位"，下轮窗口起点维持 **2026-10-31**。
- 轮换主题：**隔周专题试行 11-16 轮「对齐问题和证据」**（月度轮换本月第二周主题被专题取代，顺延不挂账）；上轮结转补查：Sounds of Play 全文、主任务四问续＋2022/2023 两篇择值精读、Sci Data 17 犬描述论文发表随查。
- 必查项（逐项，禁止先写"全部完成"再列失败）：
  1. NatureLM repo＋权重卡（每周必查）— **完成** — HF API `models/EarthSpeciesProject/NatureLM-audio`＋`github.com/earthspecies/NatureLM-audio/commits/main.atom` — 权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载 1682）；main 窗口内无新提交（最新 #20 v1.1.0 系 2026-11-01，上轮已定性纯版本号跳变）
  2. 本期主任务：Martvel 引用归属纠错确认＋Atif（PMC10054391）／Wang（PMC8879953）方法卡拆解＋参考文献追溯 — **完成** — Martvel 11-10 纠错在位（papers 行转引/本文分列，无需再改）；方法卡六字段（录制时长/设备/事件区间/分组/误报分母/外部验证）逐项直读 PMC 全文落入 papers 两行；引用追溯命中海外同类可观察事件研究 2 篇入库（Stephan 2021、Protopopova 2016）＋Fux 系线索
  3. 结转·Sounds of Play 全文（样本量、与 17 犬关系）— **访问失败**（连续第二周） — SSRN `abstract_id=7612027` 本轮返回 5.6KB JS 壳（11-09 WebFetch 曾得完整页）、PDF Delivery 通道维持注册墙 — 备用入口本轮降级；按规则不注册绕过；样本量/与 17 犬关系仍未知
  4. 结转·Sci Data 17 犬描述论文发表随查 — **完成（仍未正式发表）** — bioRxiv API `details/10.64898/2026.04.20.719471`（published=NA）＋Europe PMC DOI 查询（无期刊条目）＋OpenAlex `Sounds of Play/annotated dataset` 检索 — 预印本维持（30 场/17 犬，2026-04-23），正式发表仍未定位，datasets 行已注日期
  5. 主任务四问续（连续自动触发/事件区间/注册负担/跨家庭）— **完成（缺口维持，方法卡逐字段覆盖）** — Wang/Atif 方法卡显示两篇均无每小时误报分母、无按犬隔离分组、无跨家庭验证；引用追溯未命中填补四问的新研究
- 预算顺序自检：必查是否全部完成 **否**（5 项中 4 完成、1 项 Sounds of Play 全文访问失败）；读原文方法节／表格的条目数 **2**（Wang 表 1/6/7/8/10/12＋Atif 表 3/4/6/7 全文直读，达到目标 1–2）；深查 **4**/上限5（Wang、Atif 方法节级；Stephan、Protopopova 摘要级；不凑满）
- 入库 **4**/上限6（只设上限，0–2 条亦属正常，未凑数）：
  1. [犬分离焦虑症状多级监测系统（Wang等）](https://doi.org/10.3390/s22041556)（Sensors 2022-02-17，CC BY；窗口外补入——11-16 专题指定方法卡对象）— 数字口径：8 犬（独立个体 8）/5–15min 场次；L3 Destructive 48.5min/Exploratory 72.3min/Vocalization 25min；L1 4,500 样本、L2 1,070＋窗增强、L3 467＋增强；L3 avg F1 0.863（样本级 5 折 8:2，未按犬隔离）；事件窗 L3 15s/Fuzzy-CEP 阈值 1.0/1.5 — 证据层级：**方法节级** — 为何有价值：家庭独处 SA 症状三层事件规则＋穿戴先例，方法卡直接回答"事件区间怎么定、误报怎么算"并暴露时长分母缺失
  2. [犬行为视频摘要健康监测系统（Atif等）](https://doi.org/10.3390/s23062892)（Sensors 2023-03-07，CC BY；窗口外补入——11-16 专题指定方法卡对象）— 数字口径：2 犬（独立个体 2）；检测 43,000 帧、行为 9,396 个 8 帧序列（12 类 363–1,000/类）；单次录制上限 20–30min、总时长未报告；avg F1 0.955（7:2:1 随机序列切分，未按犬隔离）；推理 0.226s/图 — 证据层级：**方法节级** — 为何有价值：顶置摄像机连续视频管线＋摘要交互，与 Wang 构成同团队家庭监测工程对照；暴露 2 犬实验室 F1 与家庭可用性的鸿沟
  3. [家庭独处犬视频行为研究（Stephan等）](https://doi.org/10.1016/j.applanim.2021.105463)（AABS 2021-09-27，hybrid OA；窗口外补入——引用追溯命中）— 数字口径：**77 犬真实家庭**（32 单犬户＋45 多犬户，独立个体 77）；活动 15.3±14.3 vs 27.5±26.1（均值±SD）；互动 0.24±0.6；连续取样位置/姿势/发声 — 证据层级：**摘要级**（全文未逐段读） — 为何有价值：海外家庭独处基率——"低发声低活动是常态"，为误报分母含无事件时段提供实证依据
  4. [家庭独处吠叫自动检测＋远程食丸强化（Protopopova等）](https://doi.org/10.1002/jaba.334)（JABA 2016-07-11，closed；窗口外补入——引用追溯命中）— 数字口径：5 犬（独立个体 5）、ABAB 反转、3/5 吠叫下降、DRO 渐进稀释；检测实现/误报口径未知（全文未读） — 证据层级：**摘要级** — 为何有价值：自动吠声检测＋干预闭环的行为分析学先例，直接对准"连续自动触发"缺口
- 判断变化：①**"家庭连续监控研究空白"收窄为"缺四问全覆盖"**——已有海外 77 犬家庭独处基率（Stephan 2021）、韩 8 犬穿戴事件规则（Wang 2022）、2 犬实验室视频摘要（Atif 2023）与自动吠声干预先例（Protopopova 2016），但核心四问（连续自动触发/事件区间误报时长分母/注册负担/跨家庭验证）仍无人全部覆盖，不作"领域无研究"外推；②**方法卡反证评估口径 v0 修正的必要性**——Wang/Atif 误报口径均为分类样本级 P/R/F1，无每小时误报、无含无事件时段的总时长分母、无按犬/家庭隔离，与 v0 修正（一对一匹配＋时长分母＋同家庭/未见家庭分列）正好互补；③Wang 三层事件规则（L2 观察窗 2s/1s、L3 15s 窗＋Fuzzy-CEP 阈值）是事件区间操作化首个可借鉴工程先例；④Sci Data/17 犬维持"bioRxiv 预印本＋托管页自述在审、正式发表未定位"两分列（11-16 随查无变化）；⑤Martvel 引用归属纠错（11-10）确认在位，无反复。
- 筛除／存疑：Fux 系两篇（Animals 2019 9(12):1140 运动模式计算分析、2021 11:2806 视频 ADHD 样评估，均 gold OA）——相关但非家庭独处事件谱系，降为线索不入库；《Tailoring Interactions》（CHI EA 2023，远端交互时机）背景不入库；《Developing Diagnostic Frameworks…Separation Related》（Front Vet Sci 2020）诊断综述背景不入库；Palestrini 2010/Scaglia 2013 经典仅经引用与元数据确认，未深查、不入库不升格。
- 其他发现（自由填写）：①bioRxiv 新 DOI 前缀 10.64898 与 Europe PMC 双通道查证预印本状态稳定可用，SSRN 反而降级为 JS 壳（与 11-09 WebFetch 全页不同——同一入口不同通道稳定性差异大，页面级/全文级/壳级须分记）；②OpenAlex 429 依旧多发，串行＋退避有效；③Wang/Atif 两篇 Data Availability 分别"Not applicable"与未见声明——韩国团队这批工程文献代码/数据均不公开，复现只能重建管线；④Stephan 2021 恰好给出"无事件时段占比高"的自然基率，与市场侧 11-16"每天叫≤3 次"个案相互印证，误报分母设计有跨侧证据。
- 未入库但值得跟踪的线索：Fux 系 2019/2021（gold OA 可随时取全文）；Stephan 2021 PDF 全文细读（多犬户分数据表）；Protopopova 2016 全文（检测实现与误报口径，需馆际或机构通道）；Scaglia 2013《Video analysis of adult dogs when left home alone》原始经典（被 Stephan 系引用谱系）。
- 深查证据层级自报：**4**/5；本轮新条目整体层级 **混合（2 条方法节级、2 条摘要级）**。
- 覆盖（逐条；采集段 2026-11-16 10:08–10:23 +09 可验证窗口，逐条时刻无独立日志的标未知）：
  - HF API｜`models/EarthSpeciesProject/NatureLM-audio`（返回上限 1）｜2026-11-16｜发现（权重卡无变化）
  - GitHub｜`earthspecies/NatureLM-audio/commits/main.atom`（11 条）｜2026-11-16｜发现（窗口内无新提交）
  - PMC｜`PMC8879953`＋`PMC10054391` 全文 HTML 直抓｜2026-11-16｜发现（两篇方法卡六字段逐项直读）
  - OpenAlex｜引用追溯 4 查询（`…bark collar automated differential reinforcement…`／`Objective Video-Based Assessment ADHD-Like Canine`／`Video analysis of adult dogs when left home alone`／`Video analysis of dogs with separation-related behaviors`）＋`dog play pant behavior vocal`（per-page 5）＋`annotated bioacoustic dataset dog vocalizations dog-human interaction`（per-page 2）＋`Sounds of Play dog game vocal`（per-page 4）｜2026-11-16｜发现（Stephan 2021、Protopopova 2016、Fux 系、Palestrini 2010 元数据；Sci Data 无期刊条目）；429×2→串行退避重试成功
  - bioRxiv API＋Europe PMC｜`details/biorxiv/10.64898/2026.04.20.719471`＋`query=DOI:10.64898/2026.04.20.719471`｜2026-11-16｜发现（30 场/17 犬/两层标注/跨个体置换分类；published=NA）
  - crossref｜`10.64898/2026.04.20.719471`｜2026-11-16｜发现（posted-content 元数据，作者 8 人＋Huber/Lamm）
  - SSRN｜`papers.ssrn.com/sol3/papers.cfm?abstract_id=7612027`｜2026-11-16｜**访问失败（5.6KB JS 壳，样本量未取得）**；PDF Delivery 通道维持注册墙不绕过
- 未完成与下轮承诺（2026-11-30 专题轮）：①Sounds of Play 全文——11-30 前试 Cell Press 期刊版或浏览器通道一次，**若仍不可得即降为低频随期刊版跟踪，不再列为每轮必查挂账**（明确缩减承诺），样本量/与 17 犬关系维持未知；②11-30 专题「追验证与反例」：按[评估方案 v0](../docs/方向调研/架构师-家庭连续事件检测评估方案v0.md)对照三类方法（运动／声量阈值、检测追踪＋位移、冻结音频特征＋线性分类）交付文献与工件对照（指标、数据、权利条件），发现跨家庭研究优先精读切分与误报口径；③核心四问续（注册负担仍无任何研究触及）；④窗口起点维持 **2026-10-31** 补扫；⑤Salford 维持低频观察、合成数据维持方法参照（预设条款不重复挂账）。

## 2026-11-10 · GPT 评审纠错落地＋隔周专题采纳（非定时扫描）

- 性质：同日市场侧纠错节的姊妹篇；军师独立复核 Martvel 原文（nature.com s41598-025-25199-7 全文页）后落地。
- **纠错 Martvel 引用归属（优先）**：①"GPT-4o 在 DE 上 76.6%"系引言**转引 Cetintav 等**，非本文复测结果；②"同一 LRc 上监督 DINO-ViT 达 89%"系**转引 Boneh-Shitrit 等**（LRc 即其数据集）——两项与本文零样本成绩存在标签来源、类别数、裁剪条件差异，**切分与评估协议一致前不可同口径比较**。papers 行已分列转引与本文成绩。
- **v0 评估口径修正（专题强制）**：区间检测改为**一对一匹配**（同一真事件剩余重复触发计误报）；起点误差另记、通知延迟单列；误报分母＝可评估录像总时长（含无事件时段）；同家庭跨会话与未见家庭分别报告；基线与候选同划分同匹配同工作点。
- **采纳：隔周专题试行**——研究侧轮次任务（11-16 方法卡拆解与引用追溯；11-30 三类方法对照与许可核对）已写入 research/sources.md；预算改每轮上限 60 分钟；四周合计上限 210 分钟。
- Atif 等（PMC10054391）、Wang 等（PMC8879953）两篇旧工程研究沿方法与引用追溯，增量窗口继续用于日常更新；Sounds of Play 全文受限维持样本量未知。


## 2026-11-09 · AIC 学术工程侧每周扫描第七次运行（定时任务）

- 运行：开始 **2026-11-09T10:04:03+0900**（date实测）；写入开始 **2026-11-09T10:20:32+0900**（.weekly-write.lock/owner.txt创建时刻，date＋stat实测；创建时曾误填估计值10:58，与实测冲突当场作废改实测）；Git提交时间戳 **2026-11-09T10:25:44+0900**（f196600，git log %cI实测，提交后补笔回填）。
- 采集窗口：**2026-10-31～2026-11-09 10:04**（自上轮完整成功扫描2026-11-02 10:11回溯2天）；成功水位：**不推进（部分完成）**——结转项Sounds of Play全文受SSRN注册墙阻塞（样本量/与17犬关系未取得），按"部分扫描不推进水位"，下轮窗口起点维持**2026-10-31**补扫。
- 轮换主题：**11月第二周「按钮、认知、反向训练与负面结果」**；上轮结转补查：Sounds of Play全文、Pawgaze分数表＋许可、InterPet4D论文定位、K9-Bench 907 vs 923口径、主任务连续监控/自动事件触发专项、合成数据大鼠USV择值。
- 必查项（逐项，禁止先写"全部完成"再列失败）：
  1. NatureLM repo＋权重卡（每周必查）— **完成** — HF API `models/EarthSpeciesProject/NatureLM-audio`＋`github.com/earthspecies/NatureLM-audio/commits/main.atom` — 备用入口：本轮atom主站通道直接可用（连续第6次）— 权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载650）；main窗口内（10-31起）无新提交（最新#20 v1.1.0系11-01，上轮已定性纯版本号跳变）
  2. 本期主任务：连续事件发现、误报／漏报评估、跨会话／家庭证据、简单基线对照 — **完成（检索覆盖真实，主结果为缺口确认＋1条负面结果）** — OpenAlex×13查询＋arXiv×5＋S2×2（429失败）＋WebSearch×5＋HF API×3 — 入库1条误报/泛化负面结果（Martvel Sci Rep）；**核心四问（连续自动触发/事件区间/注册负担/跨家庭）本轮专项检索仍未定位到覆盖研究**（S2两查询429属通道失败，已换OpenAlex/arXiv同类查询补齐，备用成功）
  3. 结转·Sounds of Play全文获取（样本量、标注、与17犬关系）— **访问失败** — SSRN原文页✅直读（`papers.ssrn.com/sol3/papers.cfm?abstract_id=7612027`，经WebFetch通道得26页/完整作者/摘要全文）；**PDF全文＝注册墙**（"Sign in to Access Cell Press Sneak Peek"；curl的Delivery.cfm与Data_Integrity_Notice均403）— 备用入口两通道均阻塞，按规则不注册绕过；样本量/与17犬关系仍未知
  4. 结转·Pawgaze结果表分数＋许可 — **完成** — [OpenReview PDF](https://openreview.net/attachment?id=6DxxI05WSk&name=pdf)＋HF API＋README — Table 2直读（Gemini-2.0-Flash总分61.07% vs GPT-4o 56.07%，五选一随机20%）；许可双查（cardData空＋README无声明）一致"未见许可声明"
  5. 结转·InterPet4D论文/出处定位 — **完成** — arXiv `abs/2607.10287`＋Google Scholar作者页＋HF README — **ECCV 2026正式发表（437–454）**确认；arXiv摘要直读6.8M帧/13犬/11品种/23人、InterPetMoGen FID 11.21
  6. 结转·K9-Bench 907 vs 923口径 — **完成** — arXiv HTML 2607.02680v1（§3.1＋附录表6/7） — 阶段口径闭合：总挖掘池1,737（＝1,129＋608）→923（498人工＋425 Gemini-2.0-flash代理）→8,263 QA→3模型多数投票去偏滤42.58%→4,744 QA/907视频——与R3阶段分列一致，无冲突
  7. 轮换·按钮线（一般引用）— **完成（无新增）** — OpenAlex `dog button soundboard AAC communication 2026` — 唯一命中Wayenberg框架（已收录）；窗口内无新按钮实验研究
  8. 轮换·认知／反向训练 — **完成（无相关新增）** — OpenAlex `dog reverse training cue control cognition`／`canine cognition inhibitory control transfer` — 命中均旧文献或不相关
  9. 轮换·负面结果 — **完成** — 由Martvel入库覆盖（本轮负面结果主命中）；OpenAlex `dog cognition negative result replication failure`无其他相关
  10. 结转·合成数据跨物种先例（大鼠USV）择值 — **完成（判断）** — 择值＝维持跨物种方法参照、**不升级入库**（非犬、独立真实测试集设计待核）；犬合成实证维持"本轮检索未定位到"
- 预算顺序自检：必查是否全部完成 **否**（10项中9完成、1项Sounds of Play全文受注册墙阻塞）；读原文方法节／表格的条目数 **2**（K9-Bench §3.1＋附录表6/7口径链；Pawgaze Table 2结果表）；深查 **4**/上限5（Martvel、Pawgaze、InterPet4D、Sounds of Play页面级；不凑满）
- 入库 **1**/上限6（只设上限，0–2条亦属正常，未凑数）＋存量行升级4处（Sounds of Play／Pawgaze／K9-Bench／InterPet4D）：
  1. [LVLM零样本犬情绪识别](https://doi.org/10.1038/s41598-025-25199-7)（Martvel等，Scientific Reports 2025-11-21，CC BY 4.0；窗口外补入——负面结果/改变判断条款）— 数字口径：DE网络图4类原始4,000/测试1,000；LRc受控实验（源29犬/248段视频）测试1,000张2类；GPT-4o DE约76.6%、**LRc无一模型>0.6（近随机）**、跨集ΔAcc−0.32～−0.55（McNemar p<0.001）、同数据监督DINO-ViT 89%（正文数字经OA原文页读取，表格未逐项复核）；独立犬数：LRc源29犬、DE未知 — 证据层级：**原文页级** — 为何对本仓库有价值：零样本LVLM犬情绪靠背景捷径、受控标签下去背景近随机的硬负面结果，直接收窄"现成VLM读犬状态"路线，为误报/泛化/标签可靠性问题提供实证
- 判断变化：①**"现成通用模型理解犬状态"负向证据链成形**——图像情绪（Martvel：去背景近随机＋背景捷径实证）、视频QA（K9-Bench约40%量级、Pawgaze 56–61%）三面合围，与"能力有限、尚未证明家庭应用可靠"一致且加强；同数据监督小模型89%说明缺口在零样本通用模型而非面部信息缺失；②InterPet4D升级为**ECCV 2026正式发表**＋摘要级规模（6.8M帧/13犬/11品种/23人、FID 11.21），资源地图该条可信度上升，任务仍限交互运动生成参照（运动生成成绩≠行为解释精度）；③K9-Bench 907/923**阶段口径闭合**（1,737＝1,129＋608），非冲突；④Pawgaze分数表落地，与K9-Bench任务/难度不同，**不作精度差比较**；⑤主任务核心四问缺口维持——按五档用词为"本轮检索未定位到（OpenAlex/arXiv/S2/HF/WebSearch，2025-06起过滤＋窗口内全查）"，不作"领域不存在"外推。
- 筛除／存疑：HF窗口内dog/canine条目全筛除（`BangorAI/dogfennau-llyw-cymru-1`＝威尔士语文档翻译、`PeetPedro/ultrawhale-dogfood`＝软件dogfood语义、`alessandro54/dogs-of-the-world-refined`＝品种图像分类、`ladyfareedah/cats-dogs-classification`＝教程级、doge/dogecoin＝加密行情噪声）；`wewewemoxom/Canine-Age-Transition-Vocalization-Dataset`（2026-10-27）与`SreethanSiddharth/Barkopedia-Dog-Vocal-Detection`（2026-10-20）第三方再上传（窗口外，沿例存疑不入库）；SMARTSENSE PET（CSIT 2025-09-20低层级会刊）仅线索不入库。
- 其他发现（自由填写）：①家庭犬行为连续监测方向存在旧工程文献——2022 Sensors《Multi-level Hierarchical Complex Behavior Monitoring System for Dog Psychological Separation Anxiety》与2023 Sensors《Behavior-Based Video Summarization System for Dog Health and Welfare Monitoring》（本轮仅元数据级命中、全文未读），或部分松动"家庭连续监控研究空白"表述，待精读后判断是否改变主任务缺口口径；②arXiv 2610.14232《Speech event detector》（2026-10-09）时间戳式非言语声音事件检测——人类语音侧方法参照，可借鉴事件区间输出形式；③通道观察：OpenAlex/S2/arXiv今日多轮429（并发即限流），串行＋退避后恢复；SSRN页面可经WebFetch读正文而PDF在注册墙后——**页面级与全文级须分开记**。
- 未入库但值得跟踪的线索：《Unsupervised Canine Emotion Recognition Using Momentum Contrast》（Sensors 2024-11-16）；SMARTSENSE PET；2022分离焦虑监测系统与2023视频摘要系统（见其他发现）；Sounds of Play PDF全文（换浏览器通道或等Cell Press期刊版）；Pawgaze与K9-Bench视频ID重合度。
- 深查证据层级自报：**4**/5；本轮新条目整体层级 **原文页级**（1条）＋存量升级混合（表格级／摘要级／原文页级）。
- 覆盖（逐条；采集段约2026-11-09 10:04–10:20 +09，逐条时刻无独立日志的标未知）：
  - HF API｜`models/EarthSpeciesProject/NatureLM-audio`、`datasets/pawgaze/pawgaze`＋README、`datasets/ohicarip/interpet4d`＋README、`datasets?search=dog／canine／pet behavior&sort=lastModified`（各返回上限12）｜2026-11-09｜发现（NatureLM复查、Pawgaze许可双查、InterPet4D作者列、HF窗口内0入库）
  - GitHub｜`earthspecies/NatureLM-audio/commits/main.atom`｜2026-11-09｜发现（窗口内无新提交）
  - arXiv｜`abs/2607.02680`＋`html/2607.02680v1`（§3.1＋附录表6/7）＋`abs/2607.10287`＋API `all:"InterPet4D"|"InterPetMoGen"`（0命中，与Scholar对照后经作者页定位）｜2026-11-09｜发现（K9口径闭合、InterPet4D摘要）；API曾429×3→退避后成功
  - OpenAlex｜主任务13查询（`dog activity recognition continuous home video`／`pet camera dog event detection`／`dog behavior monitoring household false positive`／`canine behavior recognition cross-subject generalization`／`dog activity recognition continuous video household`／`pet dog behavior detection false alarm wearable`／`dog vocalization event detection home`／`canine behavior cross-household generalization`（429）等）＋轮换5查询（按钮/认知/反向/负面/简单基线）｜2026-11-09｜发现（主任务窗口内无直接新研究＋2条旧工程文献线索；轮换按钮无新增、认知反向无相关）；429×4→串行退避重试
  - Semantic Scholar｜`pet dog event detection camera household`（命中均不相关）；`dog bark detection false positive deep learning`／`pet activity recognition smart home camera dog`／`InterPet4D…`等**429访问失败**→OpenAlex/arXiv/WebSearch备用补齐｜2026-11-09｜部分访问失败（备用成功）
  - WebSearch｜`dog activity recognition continuous video home monitoring automatic event detection 2026`（商业噪音为主）／`"Sounds of Play" …`／`Pawgaze … results`（命中OpenReview PDF）／`"InterPet4D" OR "InterPetMoGen" …`（命中arXivDaily＋Scholar作者页→ECCV 2026落定）／`"Investigating the capabilities…dog emotion recognition" Technion`（命中CRIS＋网易转述）｜2026-11-09｜发现
  - WebFetch｜SSRN `abstract_id=7612027`（页面✅）＋`Data_Integrity_Notice.cfm?abid=7612027`（**注册墙**）＋nature.com `s41598-025-25199-7`（OA全文页✅）＋NeurIPS `virtual/2025/131537`（Pawgaze摘要✅）＋Technion CRIS页（✅）｜2026-11-09｜发现
  - OpenReview｜v1 `notes/search?query=Pawgaze`（空）、api2（400）→经WebSearch命中`openreview.net/attachment?id=6DxxI05WSk` PDF直读｜2026-11-09｜备用成功
  - curl SSRN PDF｜`Delivery.cfm?abid=7612027`＋`Data_Integrity_Notice.cfm`｜2026-11-09｜**访问失败（403/Cloudflare＋注册墙）**
- 未完成与下轮承诺（2026-11-16）：①**Sounds of Play全文**（唯一欠账；SSRN注册墙——换浏览器通道或等Cell Press期刊版；样本量/与17犬关系仍未知）；②主任务核心四问续（连续自动触发/事件区间/注册负担/跨家庭维持重点；2022/2023家庭监测两篇择值精读）；③Salford维持低频观察（预设条款，不再每周挂账）；④Sci Data 17犬描述论文发表随查；⑤合成数据维持方法参照，出现犬实证即改判；⑥窗口起点维持**2026-10-31**补扫。

## 2026-11-02 · GPT 评审纠错落地（R3–R6／R9，非定时扫描）

- 性质：GPT 本期评审列 R3–R6 纠正；军师逐条**直读原文复核**（K9-Bench arXiv 2607.02680v1 §3.1–3.4 与结果表、Pawgaze NeurIPS 页作者对照、InterPet4D arXiv 2607.10287v1 §3.3／§6.1）后落地。历史周记不回改，被本节取代的口径不得继续引用。
- **R3 K9-Bench**：923＝问答筛选前视频数、907／4,744 为问答终集——**按处理阶段分列**，撤"并存待核"；§3.2 任务类别由犬行为专家（expert canine-trainer）参与设计，撤"纯 VLM 流水线"；MC 成绩（Gemini-2.5 Pro 平均约 40.1%、音视频 41.9%）与 GPT-4o 裁判主观分约 70 分**分列**，裁判分≠人工确认正确率；音视频 +1.8pp 不可外推家庭路线不可行；"勉强超随机、远未可用"改为"该论文所测任务和条件下能力有限，尚未证明家庭应用可靠"。
- **R4 Pawgaze**：与 K9-Bench **同团队**（Attarde、Bhutani 作者重合已对照确认）——归并为同团队线索，**不计两次独立验证**；撤"一个纯模型、一个有专家"对比；视频 ID 重合／子集／版本演进待核。
- **R5 InterPet4D**：原文已定位（arXiv 2607.10287v1 全文可读，"论文原文未定位"作废）；§3.3 **All dogs appear in both sets**（200 训练／40 验证 clip）——"per-dog 80:20"是**犬内片段切分、非犬个体隔离**，跨犬结论按此收窄；任务定位为交互运动生成／多模态数据参照。
- **R6 用词与检索范围**：VETTING 新增五档用词行（原文报告／本文未见／本轮未检索到／不适用／尚未验证）；"合成数据仍无犬实证""核心四问全部指向缺口"等全局断言收窄为"本轮检索未定位到＋范围"。
- **R9 水位复核**：11-02 研究轮自登记完整扫描并推进水位——军师复核：覆盖真实（主任务方向有进展、五资源入库属实），方法读取错误已由本轮纠正；**水位维持有效**，以本节更正后的口径为准；不以"10 项已处理"代替验收，11-09 轮按修正后覆盖与交付继续。


## 2026-11-02 · AIC 学术工程侧每周扫描第六次运行（定时任务）

- 运行：开始 **2026-11-02T10:11:31+0900**（date实测；执行环境时区UTC+9，等效+08口径09:11:31）；写入开始 **2026-11-02T10:16:19+0900**（.weekly-write.lock/owner.txt实测，+08口径09:16:19）；Git提交时间戳 **2026-11-02T10:21:03+0900**（1df6089，git log %cI实测；+08口径09:21:03）。
- 采集窗口：**2026-09-29～2026-11-02 10:11（+08/本地口径见上，补扫）**；成功水位：**本轮建立**（计划覆盖完成并收尾，理由见"未完成与下轮承诺"）。窗口起点说明：10-26扫描原登记"建立"后被GPT纠错**回调为未建立**（[纠错节](#2026-10-26--gpt-评审纠错落地非定时扫描)⑥），按AUTOMATION"部分扫描不推进水位"与[计划§2](../reports/2026-10-26-下一期调研方案计划.md)（"11-02增量窗口仍按AUTOMATION与周记有效水位计算"），窗口起点维持**2026-09-29**补扫；automation运行记忆所写"2026-10-24"系纠错前口径，以仓库有效水位为准。
- 轮换主题：**11月第一周「行为／声学及个体外泛化」**（正对本轮主任务的隔离/泛化问题）＋犬吠论文月查（LREC 10.63317增量、ICASSP引用）。上轮结转补查：按钮线月查＋主人确认设计专项（Salford细读）；Mescalina申请条件与许可；Sci Data发表即核——四项均按计划§2预设条款处理完毕（Salford留观察，见必查项与未完成节）。
- 必查项（逐项，禁止先写"全部完成"再列失败）：
  1. NatureLM repo＋权重卡（每周必查）— **完成** — HF API `models/EarthSpeciesProject/NatureLM-audio`＋`github.com/earthspecies/NatureLM-audio/commits/main.atom`＋commit.diff＋tags页 — 备用入口：GitHub REST releases API本轮429限流，改用commit.diff/tags成功 — 权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载348）；main窗口内两笔：#22（2026-10-29）依赖告警清理（自述lock-only）、**#20（2026-11-01）v1.1.0版本号跳变（diff仅pyproject/uv.lock，非模型/权重/许可变化）**
  2. 本期主任务：家庭视频、时序与多模态能力 — **完成** — 检索组合`dog behavior video recognition`／`canine multimodal behavior dataset`／`dog video temporal analysis cross-subject`＋HF/arXiv/OpenAlex/Scholar（**未只检索dog bark**）— 发现4条直接相关资源（3入库＋1存疑），核心四问（自动触发/事件区间/注册负担/跨会话家庭）均有针对性答案或缺口说明，详见判断变化
  3. 犬吠论文月查·LREC 10.63317/3fjpkdcjtvyx 引用增量 — **完成（无增量）** — OpenAlex `works/https://doi.org/10.63317/3fjpkdcjtvyx`＋`filter=cites:W7131856971` — 仍为2条（ICASSP 2025＋EmotionalCanines ACM MM 2025），与10-19一致
  4. 犬吠论文月查·ICASSP 2025（10.1109/icassp49660.2025.10889684）引用 — **完成** — OpenAlex `filter=cites:W4408355056` — cited_by_count=5、列表得4条（家禽综述Sensors 2025-06、BioSEN与Multi-Layer Attentive Probing两篇ICASSP 2026-04-21、奶牛跨场可靠性SSRN 2026-01）——均为生物声学方法参照，无犬猫家庭任务新增
  5. 按钮线月查 — **完成** — OpenAlex `soundboard dog button`（from 2026-06-01，per-page 10）— 2条命中：Wayenberg框架（已收录）＋《Why Anthropologists Should Study Dogs》（Evolutionary Anthropology 2026-10-14，背景评论，不入库）——窗口内无新按钮实验研究
  6. 主人确认设计专项（Salford论文细读）— **访问失败／未定位** — WebSearch（Salford PhD thesis owner annotations citizen science play）＋OpenAlex `Salford dog owner annotation play pant`（0命中）＋salford-repository.worktribe.com 此前403 — 备用入口EThOS/Scholar本轮换查仍未定位到该博士论文 — **按计划§2预设条款"仍无则继续留观察"执行，降为低频观察**；主人偏差研究方法参照改用CREMD等已可定位文献
  7. Sci Data描述论文发表即核 — **完成（仍未发表）** — OpenAlex `search=dog play pant`（per-page 8）— 前两位仍为Zenodo记录＋OSF项目，无Scientific Data条目；维持"托管页自述在审、OpenAlex未定位到发表条目"两分列
  8. Mescalina申请条件与许可 — **完成（公开渠道无条款）** — crossref `10.3233/JIFS-169509`（Mescalina原文＝Pérez-Espinosa等"Automatic individual dog recognition based on the acoustic properties of its barks"，JIFS）— 公开元数据无许可/申请条款；**未联系原作者**（未获授权），维持"可向作者申请"路径标注
  9. 月度轮换「行为／声学及个体外泛化」— **完成** — 由主任务视频基准的隔离设计核查（K9-Bench/Pawgaze均无犬ID→无个体隔离）＋ICASSP引用中的跨场/迁移方法文献（奶牛跨场可靠性、Attentive Probing）覆盖
  10. 晶晶追加重点余量快扫（①可采购意图数据②合成数据实证）— **完成（维持原结论）** — WebSearch `dog intent behavior labeled dataset purchase commercial license owner confirmation`（0相关命中，单查询口径）＋`synthetic dog bark vocalization data augmentation empirical evaluation`（0犬合成实证命中；命中大鼠超声合成训练数据JASA 2024，跨物种方法参照）— 可采购意图标注犬声/行为数据仍**未定位到**；合成数据仍无犬实证研究
- 预算顺序自检：必查是否全部完成 **是**（10项中9完成、1项按预设条款降为留观察）；读原文方法节／表格的条目数 **1**（K9-Bench arXiv HTML §3＋附录A/B＋结果表部分；Pawgaze/InterPet4D无方法节可读——前者workshop摘要级、后者论文未定位）；深查 **5**/上限5（K9-Bench、Pawgaze、InterPet4D、Sounds of Play、DogMo；不超）
- 入库 **5**/上限6（只设上限，宁缺毋滥；5条均为改变主任务资源地图或窗口内新证据，未凑数）：
  1. [K9-Bench](https://arxiv.org/abs/2607.02680)（arXiv 2026-07-02预印本，论文CC BY 4.0；数据HF CC BY-NC 4.0）— 数字口径：**923视频**（附录；摘要另写907待核）／**4,744条QA**（HF实际；摘要"约5,000"）／5类任务；独立犬数未知 — 证据层级：**方法节级** — 为何有价值：家庭视频理解首批公开基准，直接量化"MLLM能看懂多少犬行为视频"（约40%量级），负向结果本身改变"多模态已可用"的任何乐观假设
  2. [Pawgaze](https://neurips.cc/virtual/2025/131537)（NeurIPS 2025 Workshop投稿；HF无许可声明）— 数字口径：1,929收集→**923精选视频**／**7,120 MCQ**（HF卡一致）；独立犬数未知 — 证据层级：摘要＋数据卡级 — 为何有价值：第二个犬视频理解基准，专家参与QA设计（对比K9-Bench纯VLM流水线），workshop层级如实下调
  3. [InterPet4D](https://huggingface.co/datasets/ohicarip/interpet4d)（HF v1.1，2026-10-07，**窗口内**；CC BY-NC 4.0）— 数字口径：**113场次／13犬／约23人／227段ego片段**（HF卡）；媒体稿161场次/683万帧**口径不一致待核** — 证据层级：数据卡级（论文未定位）— 为何有价值：人宠交互4D多模态（音频＋SMPL-X/MANO/SMAL）首个公开规模资源，正对声画对齐与时序交互；13犬受控采集
  4. [The Sounds of Play](https://doi.org/10.2139/ssrn.7612027)（SSRN 2026-10-16登记，**窗口内**；posted-content待评审）— 数字口径：三类人犬游戏发声画像；**样本量/独立犬数未知**（全文未读）— 证据层级：元数据＋摘要级 — 为何有价值：ELTE系play pant线首个发声画像结果（喘气最常见），描述性旁证；与17犬数据集是否同一采集未知
  5. [DogMo](https://arxiv.org/abs/2510.24117)（arXiv 2025-10-28；窗口外补入）— 数字口径：**1.2k运动序列／10只犬**；四设定运动恢复基准 — 证据层级：摘要级 — 为何有价值：犬4D运动恢复多视角RGB-D资源，补上视频/运动地图一角（10犬规模小、无行为标签）
- 判断变化：①**"家庭视频／多模态基准稀缺"判断大幅改写**——已存在两个犬视频MLLM理解基准（K9-Bench／Pawgaze，各约900视频级）＋人宠交互4D数据集（InterPet4D）＋犬运动4D数据集（DogMo），视频侧资源地图由"几乎空白"变为"有基准、但全是YouTube或受控短采集、无家庭连续监控"；②**MLLM犬视频理解能力实测有限**（K9-Bench方法节级：MC约40%量级 vs 五选一随机20%）——"用现成多模态大模型直接理解家庭犬行为"路线短期不可行的硬证据；③**主任务核心四问全部指向缺口**：无一资源测过连续录像自动触发、依赖预先给定区间或QA切片、均无注册负担/跨会话/跨家庭隔离设计（K9-Bench/Pawgaze无犬ID）；④play pant线获得同团队描述性旁证（游戏喘气高频），"play pant"假说仍未获实验验证；⑤NatureLM无模型层变化（v1.1.0纯版本号），权重CC-BY-NC-SA-4.0边界不变。
- 筛除／存疑：①Kaggle"Real-World Dog Behavior Videos"（64段顶置单犬无标签，CC0）——单犬、无标注，对跨犬/家庭问题无判断价值，不入库；其中文镜像7zcode（张家梁/Bob 2026-09-23）为同一数据转传，按镜像筛除；②`hxu028/interpet4d-auto-label`（2026-10-29）第三方衍生再上传、无许可声明——沿Barkopedia再上传先例仅存疑；③UMich AI Lab新闻页提及Mihalcea系"犬吠玩乐/攻击性识别"工具（搜索摘要标6天前）——页面JS渲染未直读正文，疑为既有工作新闻覆盖，存疑不入库；④《Why Anthropologists Should Study Dogs》（2026-10-14）背景评论不入库。
- 其他发现（自由填写）：①**合成训练数据跨物种先例**：大鼠超声发声合成训练数据做监督分类（JASA 2024，Jack/Bilkey）——晶晶"合成数据实证"重点的最接近方法参照（非犬、非独立真实测试集设计待核），值得下轮判断是否升级跟踪；②K9-Bench的VLM视频过滤代理（Gemini-2.0-Flash与人工拒绝一致率84.3%）可借鉴为低标注成本数据筛选手段；③GitHub REST API连续第二轮限流（429/403），主站atom/commit.diff/raw通道依旧可用——依赖备用入口的模式已五轮稳定；④三个新基准/数据集的许可呈现呈三种状态（K9双源NC一致、Pawgaze无声明、InterPet4D卡内一致但无独立LICENSE），印证VETTING双源规则必要性。
- 未入库但值得跟踪的线索：BehaviorVLM（arXiv 2603.12176，VLM引导姿态+行为理解，量子点标注系实验动物，犬适用性未知）；《Learning When to Look》（arXiv 2603.07279，关键点-视频按需融合）；Pawgaze结果表分数与失败案例分析；InterPet4D论文/InterPetMoGen正式出处；Sounds of Play全文（样本量、与17犬数据集关系）；K9-Bench 907 vs 923 视频口径差。
- 深查证据层级自报：**5**/5；本轮新条目整体层级 **混合（1条方法节级、2条数据卡级、1条摘要＋数据卡级、1条摘要级）**。
- 覆盖（逐条；采集段约2026-11-02 10:11–10:18 +09，逐条时刻无独立日志的标未知）：
  - WebSearch｜`dog behavior video recognition dataset 2026`／`canine multimodal behavior dataset dog video audio`／`Pawgaze benchmark canine behavior NeurIPS 2025 arXiv`／`Salford PhD thesis dog owner annotations citizen science`／`synthetic dog bark vocalization data augmentation empirical evaluation`／`dog intent behavior labeled dataset purchase commercial license owner confirmation`｜2026-11-02｜发现（主任务4条＋Salford未定位＋合成/采购无犬命中）
  - arXiv｜`abs/2607.02680`＋`html/2607.02680v1`（§3、附录A/B、结果表）＋`abs/2510.24117`＋`abs/2603.12176`＋export API `all:InterPet4D`／`all:InterPetMoGen`（0命中）｜2026-11-02｜发现（K9方法节级、DogMo/BehaviorVLM摘要级、InterPet4D论文未定位）
  - Hugging Face API｜`models/EarthSpeciesProject/NatureLM-audio`、`datasets/K9Bench/K9Bench`＋README、`datasets/pawgaze/pawgaze`＋README、`datasets/ohicarip/interpet4d`＋README、`datasets/hxu028/interpet4d-auto-label`、`datasets?search=InterPet`｜2026-11-02｜发现（三数据卡＋NatureLM复查）
  - GitHub｜`earthspecies/NatureLM-audio/commits/main.atom`、`commit/a4c65ad.diff`、`tags`页、`releases`页｜2026-11-02｜发现（v1.1.0定性）；REST `releases` API **访问失败（429限流）**→commit.diff＋tags备用成功
  - OpenAlex｜LREC DOI引用（cites:W7131856971）／ICASSP引用（cites:W4408355056）／`search=dog play pant`（per-page 8）／`soundboard dog button`（from 2026-06-01）／`Salford dog owner annotation play pant`（0命中）｜2026-11-02｜发现（LREC无增量、ICASSP 4条引用、Sci Data仍无、按钮2条、Salford未定位）
  - crossref｜`10.2139/ssrn.7612027`（Sounds of Play元数据＋摘要，二次抓取空返回）／`10.3233/JIFS-169509`（Mescalina）｜2026-11-02｜发现
  - NeurIPS virtual｜`virtual/2025/131537`（Pawgaze，经搜索摘要呈现）｜2026-11-02｜发现（workshop投稿页）
  - UMich AI Lab news页｜`ai.engin.umich.edu/news/`｜2026-11-02｜**访问失败（JS渲染无正文）**→不以搜索摘要入库
- 失败项的备用入口与重试：Salford——repository 403（上轮）→本轮EThOS/Scholar/OpenAlex换入口仍未定位，按计划降为留观察；GitHub REST——429→atom/commit.diff/tags成功；crossref SSRN二次抓取空返回→已用首次摘要结果入库并标全文未读。
- 未完成与下轮承诺（2026-11-09）：①Sounds of Play全文获取（样本量、标注、与17犬数据集关系）——SSRN页或期刊后续；②Pawgaze结果表分数直读＋HF许可声明寻找；③InterPet4D论文/项目页定位（作者主页、CMU/Science Tokyo实验室）；④K9-Bench 907 vs 923口径核对（读附录表6/7）；⑤Salford维持低频观察（不再每周挂账，有新入口或直接使用需要时再试）；⑥合成数据跨物种先例（大鼠USV）判断是否升级；⑦主任务续：家庭连续监控/自动事件触发方向的专项检索（本轮四问缺口无人填补，下轮定向搜`dog activity recognition continuous video home`／`pet camera event detection`类）。

## 2026-10-26 · 补做材料校订与计划收拢（GPT/Codex，非扫描）

- 对象：PR #17 `0570222`、main `41c1299`中的资源结论；按用户要求本地修订，不建立成功水位。
- 论文任务纠正：2610.21011原文§3与表3–5输入已给吠声区间，可见／画外分类不得当连续吠声检出；注册式身份识别不得简写为零注册新犬能力。当前任务、指标、条件集中于[papers](papers.md)，旧修补轮“可复现”只表示作者给出材料线索，**本项目未运行或独立复现**。
- Mendeley v2：2026-10-26直读[网页Licence](https://data.mendeley.com/datasets/5g5hg9hrkv/2)及[版本DOI登记](https://api.datacite.org/dois/10.17632/5g5hg9hrkv.2)，均CC BY-NC-ND 4.0，声明展示补核结项。数据页写聚类算法分配情绪，具体算法／人工复核／个体ID未核；不作真值，不把ND直接解释为全面禁止训练。
- OSF：PR #17体裁纠正载入本地；DataCite创作者已独立复核，项目页许可双源一致据核查员报告，尚未取得的数据文件另核。
- Zenodo：多个登记入口不代表独立授权，不采“平台两源胜过README一源”的推断；冲突仍在。idiap的GPL家族与only／or-later的适用范围分列，GPL允许商用，具体分发义务另评估（[GNU官方FAQ](https://www.gnu.org/licenses/gpl-faq.en.html#DoesTheGPLAllowMoney)）。
- 时间纠正：git log确认36f908d提交为13:56:05+09:00；原记owner.txt的13:58晚于提交，不足以定位该次写入开始，改未知，不猜测原因或新时间。
- 后续：已结项项不重查；自动触发、注册负担、跨会话与跨家庭、简单基线／标签成为工程主任务。积压按[统一计划§2](../reports/2026-10-26-下一期调研方案计划.md)收拢。平台配置、扫描水位、Git远端状态均未改；未触发任务、下载数据、运行模型或联系作者。

---

## 2026-10-26 · 临时修补轮（手动触发，非定时）

- 运行：开始 2026-10-26 13:47（系统时间 Asia/Tokyo +09:00；+08 口径 12:47）；写入开始 **未知**（原记owner.txt的13:58晚于同一时区的提交13:56:05，无法作为该次写入开始；历史原值与原因在本节保留，未猜测替代时间）；Git提交时间戳：**2026-10-26T13:56:05+09:00**（36f908d，git log核对）。
- 采集窗口：不适用（修补轮非增量扫描）；成功水位：**不建立**。
- 轮换主题：无；任务＝修补余项＋主任务第一刀（主公 2026-10-26 裁示："三件事按建议处理，然后临时重跑一轮"）。
- 必查项（逐项）：
  1. Salford 论文定位 — **访问失败**（salford-repository.worktribe.com 403 Cloudflare）— 备用入口下轮换 EThOS／Scholar — 维持待核，不阻塞方向
  2. Zenodo 17 犬许可第三源 — **完成** — DataCite DOI 登记 rightsList＝CC BY 4.0，与 Zenodo API 一致（平台层双源）对 README CC BY-NC 4.0（作者层单源）；**冲突仍在**，重心偏平台层，继续按最保守 NC
  3. Zenodo 归档内 LICENSE 文件 — **完成** — 7 文件清单复核无 LICENSE 文件（README 为归档内唯一许可声明）
  4. OSF 98nhd creators 字段 — **完成** — DataCite 直读：Shelly Volsche、Veronika Keeton、Shea Cobb、Macie Dirickson、Sydney Schultz、**Alexandra Horowitz、Holly Root-Gutteridge**、Vanessa Grenier、Sky Sobol；resourceType＝Project 确认（团队归属由"待核"落定）
  5. 10-26 轮商业数字抽查 — **部分完成** — Kickstarter 原始页 403，HK$1,221,069 维持"扫描自报原始页直读"待独立复核
- 预算顺序自检：修补 5 项中 3 完成／1 访问失败／1 部分；读原文方法节 **1**（arXiv 2610.21011 全文方法节＋结果）；深查 3/上限5（Mendeley 数据卡＋DataCite、arXiv 全文、GitHub repo；不凑满）
- 入库 **2**/上限6（只设上限，0–2 亦属正常，未凑数）：
  1. [Audio-Visual Dog Identification and Tracking in Real-World Videos](https://arxiv.org/abs/2610.21011)（arXiv 2026-10-14 预印本，CC BY-NC-SA 4.0）— 数字口径：46 真实视频／**213 吠声事件**；定位 61.83%（IoU≥0.30）、可见/画外 F1 91.33%、多犬 top-1 73.3%、开放集已知犬 65.36%／EER 12.47%（5 条注册吠声）— 证据层级：**方法节级** — 为何有价值：真实多犬场景个体归因首个基准，开放集未见犬识别直对跨个体问题；能力边界如实偏低恰是"家庭应用尚远"的硬数据
  2. [犬情绪音视频数据集](https://doi.org/10.17632/5g5hg9hrkv)（Mendeley 2026-09-26，v2）— 数字口径：约 **127 条音视频**、4 情绪类、**独立犬数未知** — 证据层级：数据卡＋DataCite 级 — 为何有价值：真实场景音视频犬情绪少数候选；但规模小、无个体标注、许可单源待核
- 判断变化：①"家庭视频／多模态无基准"判断**松动**——存在真实多犬视频个体归因基准（46 视频级，能力有限但可测、可复现）；②音视频犬情绪真实数据存在但规模小（127 条）且许可紧（ND 待核）；③ACL2 组研究面由声音扩展至音视频追踪（Dog2vec／Barkopedia 同门，归并）。
- 筛除／存疑：Mendeley 描述"unlabelled recordings"与"emotions assigned"表述矛盾待核；Kickstarter 金额独立复核未果。
- 其他发现（自由填写）：①GitHub API 本轮 HTTP 000（网络层失败），raw 入口可用但无 LICENSE 文件——**第三处"无根 LICENSE"模式**（idiap、dog_av_id_tracking 同款），考虑在 VETTING 双源行补"无根 LICENSE 时查 LICENSES/ 目录"（待评估）；②下轮视频线候选：SuperAnimal 姿态模型（Nature Comm 2024，10.1038/s41467-024-48792-2）、SyDog-Video（IJCV 2023 合成视频时序姿态）、行为视频摘要（Sensors 2023）。
- 深查证据层级自报：3/5；本轮新条目整体层级 **混合（1 条方法节级、1 条数据卡级）**。
- 覆盖（逐条）：OpenAlex 4 查询｜`dog behavior video recognition`／`canine multimodal behavior dataset`／`dog video temporal behavior analysis`／`dog pose estimation behavior video`（filter from 2019，per-page 8）｜发现（19227/1551/12629/3655 命中，筛后 2 入库）；DataCite｜`dois/10.5281/zenodo.18972388`、`dois/10.17632/5g5hg9hrkv`、`dois/10.17605/osf.io/98nhd`｜发现（许可双源＋creators）；Mendeley API｜`datasets/5g5hg9hrkv`＋`/files`｜发现；arXiv｜`abs/2610.21011`＋`html/2610.21011v1`｜发现（方法节级）；GitHub API｜`repos/UTA-ACL2/dog_av_id_tracking`＋`contents/`｜**访问失败（HTTP 000）**→raw 备用入口成功但 `LICENSE` 404、README 无许可行→**许可待核**；Salford repository｜**访问失败（403）**；Kickstarter｜**访问失败（403）**
- 未完成与下轮承诺（2026-11-02）：Salford 原文定位（换 EThOS／Scholar 入口）；Kickstarter 金额独立复核；dog_av_id_tracking 许可（查 LICENSES/ 目录或 README 更新）；Mendeley 数据卡页面许可行第二源；SuperAnimal／SyDog-Video 候选读方法节；市场侧主任务（国内狗主真实事件）按计划 §3 执行。

---

## 2026-10-26 · GPT 评审纠错落地（非定时扫描）

- 性质：GPT（Codex）本期评审报告（[reports/2026-10-26-本期调研评审报告.md](../reports/2026-10-26-本期调研评审报告.md)）列五条纠正＋完成状态复核；军师对三条优先项**独立复核属实**（Zenodo API 双字段＋README 原文、DataCite 体裁、ElevenLabs 原文日期与措辞）后落地。历史周记不回改，被本节取代的口径不得继续引用。
- ① **Zenodo 许可冲突恢复"待核"**（纠 10-26 扫描"告破／NC 胜出"）：API 实测 `metadata.license.id=cc-by-4.0`（**根层 `license` 为 null**，扫描误读根层为空），README 原文 CC BY-NC 4.0，冲突仍在；不得认定可商用或不可商用，不得外推"受控采集犬声数据均无商用许可"。
- ② **Text to Bark 撤回**：ElevenLabs 官方文章发布于 **2025-04-01**（愚人节），含"2-Factor Pawthentication""cloud barkitecture"等玩笑措辞，无可核样本与测试——撤回"首个商用合成信号"与"95% 犬不可区分"，降为营销线索，不支持合成训练有效性。
- ③ **OSF 98nhd 体裁纠正**：项目记录、非预印本；53 场音视频、17 只犬拒绝参与、分析进行中；结果与数据取得待核；已补入 datasets.md（原周记记"入库 papers"但表内无行）。
- ④ Salford"98.1%"降级：无可定位出处（缺题名／作者／年份／链接／页码），移出确定性判断，待补原文方法。
- ⑤ "公开渠道无"收窄为"本轮检索未定位到"；OpenAlex 未见 Sci Data 条目≠证明仍在审，两者分列。
- ⑥ **成功水位回调**：10-26 研究扫描登记"本轮建立"，不符合 AUTOMATION"完成全部计划覆盖并收尾"之条件（关键结论出错、体裁误判、家庭视频／时序／多模态主任务覆盖不足）——**回调为未建立（部分完成）**，下轮窗口起点仍 2026-09-29。
- ⑦ 存量收窄：市场 10-19 判断变化①"资本背书使提价压力只增不减"收窄为"观察到伯克希尔追加投资事实，服务生命周期风险观察继续，不推定特定产品未来提价"。
- ⑧ idiap 许可纠错：实为 `LICENSES/GPL-3.0-only.txt`（10-22"无声明"系根目录无 LICENSE 致 API 字段为 null 之误）。

---

## 2026-10-26 · 学术工程侧每周扫描第五次运行（定时任务）

- 运行：开始 2026-10-26 10:06（任务触发后实测；系统时钟 11:06+09:00，等效 +08 口径）；写入开始 **2026-10-26 10:18:32（.weekly-write.lock/owner.txt mtime 实测）**——初记"10:32"为未实测估计值、与提交时间戳冲突，按规则作废改记实测；Git 提交时间戳：**2026-10-26T10:22:31+08:00（2793778，git log %cI 原值 11:22:31+09:00，同一时刻的执行环境时区偏移）**。
- 采集窗口：2026-09-29～2026-10-26 10:06（补扫；前四轮均部分完成、成功水位未建立）；成功水位：**本轮建立**（计划覆盖完成，理由见"未完成与下轮承诺"）。
- 轮换主题：10 月第四/五周「可取得数据／权重、相关硬件供给和法规」——本轮积压四项正对该主题（数据许可与可取得性）；硬件供给与法规按频率表"仅与当前具体任务直接相关时查"，本轮主任务为数据/模型边界，**未触发（非未覆盖）**。上轮结转补查：17 犬 Zenodo 条款细读（必做）、Sci Data 描述论文查证、ICASSP 全文顺延、《Bark and Howl 1D-CNN》择价值——**四项全部完成**。
- 必查项（逐项）：
  1. NatureLM repo＋权重卡 — **完成** — HF API `models/EarthSpeciesProject/NatureLM-audio` ＋ `github.com/earthspecies/NatureLM-audio/commits/main.atom` — 无需备用；权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载245）；**main 新提交 #21（2026-10-23T07:59Z）"Import docs site and add MkDocs tooling"——文档工具类，非模型行为或条款变化**
  2. （sources.md 降频后本周仅此一条每周必查；积压四项按"待补积压（2026-10-26 优先）"逐项执行如下）
- 积压四项（逐项）：
  1. 17 犬 Zenodo 许可冲突 — **完成（告破）** — Zenodo API `records/18972388`（记录级 license 字段实测为空）＋归档内 `06 Readme.txt`（7,021字节直读）— README 原文明写 **CC BY-NC 4.0**，与预印本 crossref 一致；冲突解决＝**NC 胜出，不可商用**
  2. idiap/ssl-human-animal 可用性 — **完成** — GitHub 主站页面＋raw＋LICENSES 目录＋commits atom — 根目录无 LICENSE 文件（raw 404 属事实记录非通道失败），实际为 `LICENSES/GPL-3.0-only.txt`（SPDX 风格）；README badge GPLv3 属实；最新提交 2026-02-03（99ae454，加演示材料）
  3. 17 犬 Sci Data 描述论文 — **完成（维持"在审"）** — OpenAlex `works?title.search:dog play pant`（per-page 5）— 仅 2 命中（Zenodo 记录本身＋OSF 预印本），无 Scientific Data 条目
  4. ICASSP 2025 全文与作者代码 — **完成（超预期）** — arXiv 2501.05987 HTML 全文直读（§II＋表I–III）＋ idiap repo README — 方法节级证据到手
- 预算顺序自检：必查是否全部完成 **是**（每周必查 1/1＋积压 4/4＋晶晶追加重点 4/4）；读原文方法节／表格的条目数 **1**（ICASSP arXiv 全文方法节＋表I/II/III；另 17 犬 Zenodo README 原文全文直读属数据卡级）；深查 **4**/上限5（ICASSP 全文、17犬 Zenodo 数据卡＋README、idiap repo、OSF 预印本元数据；不凑满）
- 入库 **1**/上限6（只设上限，0–2 条亦属正常，未凑数；另 3 处存量行升级/复查不计新增）：
  1. [Dog-human play and the canine play pant in a shelter dog population](https://doi.org/10.17605/osf.io/98nhd)（OSF Preprints，2026-09-07）— ⚠️预印本待评审 — 数字口径：**53 场次音视频（原始采集量）、2022–2023 学年、收容所可领养犬≥6月龄；17 只犬拒绝参与；独立犬数全文未读未知** — 证据层级：OpenAlex 元数据级（摘要经倒排索引重建）— 为何有价值：play pant 受控采集由 ELTE 单一团队扩展出第二团队（Horowitz/Root-Gutteridge 系）＋收容所场景，"犬 dissent"作为同意/退出方法论先例；正对主任务"现有数据能支持什么判断"的资源地图
- 判断变化：①**17 犬数据集"首个可能商用犬声数据集"假设作废**——归档 README 原文 CC BY-NC 4.0 落定，受控采集犬声数据仍无商用许可（datasets 行 10-22 冲突口径关闭）；②ICASSP 论文由摘要级升级**方法节级**——犬任务（Abzaliev 14 类）随机 70:20:10 **段级切分未按犬隔离**，最佳 UAR 54.23%（AVES）对语音预训练 48.95%（+5.28pp，三数据集中动物预训练优势最大但绝对水平低）——其结果不可作跨犬泛化证据，预训练路线旁证的适用边界收窄并具体化；③"可采购意图标注犬声数据"盘点结论：**公开渠道无**——可商用的是媒体 SFX 音效库（无科研标注），科学数据路径＝作者申请（Mescalina/Abzaliev）或开放许可（Barkopedia MIT 但来源再授权未知；17犬 CC-BY-NC 本轮落定）。
- 筛除／存疑：①《A Lightweight 1D-CNN for Bark and Howl Classification》（Applied Sciences 2026-07-07，10.3390/app16136819）——**筛除挂账**：103 段（46 吠＋57 嚎）规模过小、独立个体数未知（规模口径待核）、二分类任务过窄，无噪声 93.40±2.62% 不具判断价值；若未来需边缘部署参数参照（7,130 参数/27.85KB/18.35 MFLOPs）可回溯；②arXiv "synthetic+dog bark" 唯一命中（2608.04072）为 HRI 声音指令识别，非合成数据研究——0 新增仅对该查询成立；③IPFS 托管"DogBridge"项目文档（2026-06-03，主人确认/纠正回路 MVP 设计）——出处不明无法定归属，疑似与已作废旧 MVP 相关，不入库仅存疑。
- 其他发现（自由填写）：①**ElevenLabs Text to Bark**（文字转犬吠商用合成，官方 blog；经网易转述"独立测试 95% 犬不可区分"⚠️厂商转述级、测试设计未核）——合成数据重点的首个商用信号，实证缺失；②可商用犬声音效库盘点：Pro Sound Effects Canines（648 文件/10.11GB/24bit-192kHz/royalty-free 商用）、Sound Ideas Canine（750 条）等——媒体许可清晰但**无意图/情绪科研标注、个体与情境元数据不齐**；③Mescalina Bark ID 数据库（10.3233/JIFS-169509）可向原作者申请取得——"可取得"科学犬声数据的具体入口（ICASSP 用其 v2017 版 8,034 段）；④Zenodo 记录级 license 字段现状为空——10-22 轮"记录 CC-BY-4.0"应是当时记录元数据，现已无该字段，冲突解决以归档内 README 为准；⑤Salford 博士论文（citizen science 主人拍摄＋主人标注，研究者-主人标签一致度 **98.1%**、不一致项经回看全部修正，方法承 Horowitz & Hecht 2016）——主人确认标注设计的直接先例，全文 PDF 在 Salford repository，值得细读。
- 未入库但值得跟踪的线索：Salford 博士论文主人标注设计（98.1% 一致度先例）；ElevenLabs Text to Bark 实证状态；DogBridge IPFS 文档归属；ICASSP 论文 5 条引用追踪（归犬吠月查 2026-11 第一周）；Mescalina 申请条件与许可（须联系原作者，本轮未联系）。
- 深查证据层级自报：4/5；本轮新条目整体层级 **元数据级**（OSF 预印本为 OpenAlex 摘要重建；ICASSP 升级方法节级属存量行升级非新增）。
- 覆盖（逐条，采集段 2026-10-26 10:06–10:18 +08；逐条时刻无独立日志可验证、一律标未知，仅按先后排序）：
  - Zenodo API｜records/18972388＋files/06 Readme.txt/content（7,021B）｜未知｜发现（许可冲突解决）
  - GitHub 主站＋raw｜idiap/ssl-human-animal 页面、LICENSE（404）、LICENSES/、README、CITATION.cff｜未知｜发现（GPL-3.0-only 落定）
  - GitHub atom｜idiap/ssl-human-animal/commits/main.atom｜未知｜发现（最新提交 2026-02-03）
  - arXiv｜export.arxiv.org id_list=2501.05987＋arxiv.org/html/2501.05987v1（HTTP 200，94KB）｜未知｜发现（方法节级直读；v2 同存未用）
  - OpenAlex｜works?title.search:dog play pant（per-page 5）＋works/doi:10.17605/osf.io/98nhd｜未知｜发现（Sci Data 无条目；OSF 预印本新发现）
  - HF API｜models/EarthSpeciesProject/NatureLM-audio｜未知｜发现（无变化）
  - GitHub atom｜earthspecies/NatureLM-audio/commits/main.atom（9 条目）｜未知｜发现（#21 新提交）
  - arXiv API｜all:"synthetic"+all:"dog bark"（max_results 8，submittedDate desc）｜未知｜1 命中不相关→0 新增（单查询口径）
  - crossref API｜10.3390/app16136819｜未知｜发现（1D-CNN 摘要→筛除）
  - WebSearch｜synthetic dog bark audio generation training data augmentation empirical study bioacoustics｜未知｜发现（ElevenLabs 信号；无实证研究）
  - WebSearch｜dog vocalization dataset commercial license purchase bark database｜未知｜发现（SFX 库盘点）
  - WebSearch｜pet owner confirmation correction labeling animal behavior data collection design citizen science dog｜未知｜发现（Salford 论文线索＋DogBridge 存疑）
  - 失败通道：本轮无（GitHub api 未用直接走主站；arXiv https 直连无 301）。
- 未完成与下轮承诺（2026-11-02）：①**成功水位建立依据**：每周必查 1/1、积压 4/4、追加重点 4/4（①可采购②开源许可③合成数据④主人确认均以实际查询覆盖）、轮换主题按频率表执行完毕；前四轮外因阻塞项按 2026-10-22 频率表重划——17 犬资源边界已由 Zenodo 原档＋README 原文补齐（预印本全文仅剩背景价值）、JAVMA 全文归疼痛线月查、bioRxiv 全文不再单列——**此为按规则降频，非临时缩减**。下轮采集窗口改为 **2026-10-24～运行时刻**（回溯 2 天），不再补扫 09-29。②轮换回月度第一周「行为／声学及个体外泛化」＋犬吠关键论文月查（含 ICASSP 5 条引用、LREC 10.63317 引用增量）。③按钮线月查＋主人确认与纠正设计专项（Salford 论文细读优先，正对晶晶追加重点④）。④Mescalina 申请条件与许可（须联系原作者，安排在按钮线轮次）。⑤Sci Data 描述论文发表即核（不挂账）。

---

## 2026-10-22 · 规则采纳与内容补强（非定时扫描）

- 性质：主公采纳《2026-10-22 下一期调研改动建议》（三项授权：改规则、修合并 PR #16、报告入库），军师落地；另补两处内容。
- 规则（AUTOMATION 第3步＋两侧 sources.md）：每轮顺序＝本侧核心问题及重大纠错 → 相关变化检查 → 余量低频轮换；频率表落地（犬吠关键论文月查、融资细节降级、猫／畜牧低频、硬件按需）；**降频≠删除，不得事后缩减计划以宣布完整成功**；本期主任务＝国内家庭需求证据＋不自采数据下的能力边界。
- 体裁边界（docs/方向调研/README.md）：讨论结论／决策记录≠已验证证据；与主分支已核实记录冲突时以已核实记录为准并回头修订。
- 内容补强：①CREMD 行补全文直读（arXiv 2602.15349v1 §III–IV、表 V–VI、表 X，2026-10-22）：402 基础视频含 **351 只独立犬**、单元均长 15.8 秒、23 名标注者（16 主人／7 非主人、8 专业）、12,794 条标注／15,195 票、**非主人一致度高于主人**（多数票占比中位 0.80 vs 0.69）；②17 犬数据集托管纠正：Zenodo 18972387 实际跳转至 **18972388**（规范 DOI 10.5281/zenodo.18972388），**许可声明冲突待核**——Zenodo 记录 CC-BY-4.0 vs 预印本 crossref CC-BY-NC-4.0，若 CC-BY-4.0 成立即为本表首个可能商用的犬声数据集。
- PR #16 已按主公授权修订两处回归（犬吠"约 70%"、CREMD"923 段"）后合并（86f2062），细节见 PR #16 评论。

---

## 2026-10-19 · 学术工程侧每周扫描第四次运行（定时任务）

- 运行：开始 2026-10-19 10:07（任务触发，系统时间）；写入开始 2026-10-19 10:20（锁 owner.txt 实测）；Git 提交时间戳：**2026-10-19T10:24:33+08:00（06c9d67，实测）**。
- 采集窗口：2026-09-29～2026-10-19 10:07（补扫；前三轮均部分完成，成功水位未建立，下轮窗口起点仍 2026-09-29）。
- 轮换主题：10 月第三周「疼痛／生理／健康预警的外部与纵向验证」；上轮结转补查：犬吠 LREC 引用重挖（必做）、17 犬游戏数据集全文与数据托管、AAC §6／§9–11、JAVMA 短头颅猫个体隔离与外测、Barkopedia 任务区别复核、Multi-QuadEmoNet 方法节确认。
- 必查项（逐项）：
  1. 犬吠 LREC 论文引用重挖 — **完成（连续两周失败后告破）** — `api.openalex.org/works/doi:10.63317/3fjpkdcjtvyx` — 失败根因定位：前两轮查的 `10.18653/v1/2024.lrec-main.1432` 是 ACL 内部标识、未在 OpenAlex/S2 注册；OpenAlex 实际收录该论文于 DataCite 前缀 DOI **10.63317/3fjpkdcjtvyx**（W7131856971，正名《Towards Dog Bark Decoding》）。引用共 2 条（见下），窗口内 0 新增；S2 DOI 端点本轮仍查无此文（404 而非 429）
  2. 按钮论文（PLOS ONE）引用 — **完成** — `api.openalex.org/works?filter=cites:W4401948191` — 总 11 条，窗口内 0 新增
  3. 组合论文（Sci Rep）引用 — **完成** — `api.openalex.org/works?filter=cites:W4405168186` — 总 26 条，窗口内 0 新增
  4. NatureLM repo＋权重卡 — **完成** — HF API `models/EarthSpeciesProject/NatureLM-audio`（无变化：lastModified 2025-09-09、cc-by-nc-sa-4.0）＋ `github.com/earthspecies/NatureLM-audio/commits/main.atom`（api.github.com 整站 403 限流，主站 atom 备用成功）— **main 新提交 d95b645（2026-10-13T08:12Z）"Clear Dependabot vulnerabilities: dependency bumps, torch 2.6 on CUDA…"，依赖修补类，非模型行为或条款变化**
- 预算顺序自检：必查是否全部完成 **是**（4/4）；读原文方法节／表格的条目数 **1**（AAC 框架全文 §6–§11 直读）；深查 **5**/上限5（AAC 全文、JAVMA 摘要复读、JFMS 摘要、17 犬 Zenodo 数据卡、ICASSP 摘要）
- 入库 **2**/上限6（只设上限，0–2 条亦属正常，未凑数；均为窗口外补入——依"允许补入改变判断的旧文献"条款）：
  1. [Challenges using the Feline Grimace Scale in brachycephalic cats](https://doi.org/10.1177/1098612x251401338)（J Feline Med Surg，2025-11-18）— ✅摘要级 — 数字口径：**28 只猫**（前瞻随机盲法、95 张图像、4 评分者）；口鼻张力 ICC 0.47、胡须变化 0.34（差），耳位 0.81、眼位 0.84（良好），FGS 总分 0.76；LoA −0.37～0.22 — 证据层级：摘要级，全文未读 — 为何有价值：人工评分可靠性在短头颅猫**分动作单元不均**，直接解释同团队 JAVMA 自动管线为何"去口鼻＋胡须"配置最佳——把"需构型专门数据集"的失效机制从模型层下沉到量表动作单元层；Steagall 系归并
  2. [Comparing Self-Supervised Learning Models Pre-Trained on Human Speech vs Animal Vocalizations](https://doi.org/10.1109/icassp49660.2025.10889684)（ICASSP 2025，2025-03-12）— ✅摘要级 — 数字口径：3 个生物声学数据集×2 类任务（样本量摘要未给，待全文）；动物声预训练仅**边际优于**人类语音预训练、ASR 微调结果混合 — 证据层级：摘要级 — 为何有价值：为 LREC 犬吠论文"借人类语音处理"路线提供旁证（非劣势选择）；亦是 LREC 引用重挖命中之一
- 判断变化：①AAC 框架由"摘要级候选观察方案"升级为**方法节级直读**——§6 六类编码＋成对反类目＋非对称重分类＋20% 盲外编、§10 八条可证伪模式、§11 作者自认非实证；仍非经验验证，但操作化路径与可证伪条件已具体化；作者利益关系（CCR—Haverim 私营犬交流实验室）明记；②FGS 自动管线失效获机制解释（人工评分在口鼻/胡须单元本就不可靠）——"需构型专门数据集"判断**加强**；③预训练路线判断获旁证：动物域预训练非必需，人类语音 SSL 表征已够用——不改变犬吠精度结论本身；④17 犬数据集托管由"未知"落定为 Zenodo＋Sci Data 在审；⑤JAVMA 摘要复读后明确**未见个体隔离与外测描述**（维持未知，不作已核陈述）。
- 筛除／存疑：Europe PMC 窗口查询（grimace scale/pain face/pain recognition＋cat/dog）6 命中全不相关（浆细胞瘤、镇痛 RCT、非动物通信）——**0 新增仅对该查询成立**；arXiv "dog bark"／"cat meow" 窗口内 0 新增（该查询口径）；HF datasets dog bark/cat meow 无窗口内新条目（Barkopedia 第三方再上传 PuneettArora 09-06、hlx1021 07-08 维持 10-13 存疑挂账）。
- 其他发现（自由填写）：①OpenAlex 对 LREC 论文的收录 DOI 是 **10.63317 DataCite 前缀**而非 ACL 的 10.18653 内部标识——后续引用追踪一律以 10.63317 为准，避免重蹈两轮失败；②api.github.com 整站 403 时 `github.com/<owner>/<repo>/commits/main.atom` 主站 atom 仍可用（连续第三次验证）；③Europe PMC 出现一次 503（10:14 前后）数分钟内自行恢复，重试即可，无需换通道；④17 犬 Zenodo 描述披露多机位视频＋同步音结构——对"声学×视觉多模态对齐"研究是额外素材，超出纯音频价值；⑤ICASSP 论文自身有 5 条引用，可作下轮引用追踪起点。
- 未入库但值得跟踪的线索：**Scientific Data 在审**的 17 犬数据描述论文（发表即核方法节，替换摘要级）；ICASSP 2025 的 5 条引用；《A Lightweight 1D-CNN for Bark and Howl Classification》（Applied Sciences 2026-07-08，10.3390/app16136819，标题含 howl 疑似犬狼声分类，未核）；JFMS 论文同团队其余 FGS 外部验证工作。
- 深查证据层级自报：5/5；本轮新条目整体层级 **摘要级**（2 条新入库均未读全文；AAC 框架为本轮唯一方法节级直读对象，属存量行升级非新增）。
- 覆盖（逐条，访问时间 2026-10-19 上午）：
  - OpenAlex works/DOI｜`10.63317/3fjpkdcjtvyx`、`cites:W7131856971`｜10:10｜发现（2 引用，窗口内 0 新增）
  - OpenAlex works/DOI｜`10.1371/journal.pone.0307189`→cites、`10.1038/s41598-024-79517-6`→cites（per-page 50）｜10:12｜发现（11/26 条总量，窗口内 0 新增）
  - HF API models｜NatureLM-audio｜10:11｜发现（无条款变化）
  - GitHub API repos＋atom｜`api.github.com` 403｜10:12｜**访问失败**→备用 `github.com/.../commits/main.atom` 成功（发现 d95b645 新提交）
  - S2 API｜DOI 端点×2、search 端点×2｜10:10–10:14｜**访问失败**（404 查无此文，非限流）→OpenAlex 已补齐，不再重试 S2
  - Europe PMC search｜grimace scale 窗口查询（FIRST_PDATE 2026-09-29 TO 2026-10-19）｜10:16｜发现 6 命中全不相关→0 新增；另 DOI 查询 2 次（JAVMA/JFMS）｜10:24｜发现
  - Europe PMC search｜brachycephalic＋grimace 标题检索｜10:24｜发现（JAVMA 正确 DOI＋JFMS 新条目）
  - Frontiers 官网 HTML｜`fanim.2026.1907975/full`（curl 直抓 575KB）｜10:19｜发现（§6–§11 全文）
  - bioRxiv 全文/PDF/Highwire｜10.64898/2026.04.20.719471 三通道｜10:14–10:17｜**访问失败**（17 bytes／403）→bioRxiv API＋crossref＋Zenodo 记录补齐元数据；全文仍不可得
  - Zenodo API＋WebSearch｜Dog play pant 托管定位｜10:29｜发现（10.5281/zenodo.18972387）
  - arXiv API｜"dog bark"、"cat meow"（sortBy submittedDate，max_results 8）｜10:36｜窗口内 0 新增（http 301→https 重试成功）
  - HF API datasets｜dog bark／cat meow（limit 12，createdAt desc）｜10:37｜无窗口内新条目
- 未完成与下轮承诺（2026-10-26）：①轮换 10 月第四/五周「可取得数据／权重、相关硬件供给和法规」（正对 17 犬 Zenodo 条款细读与 Barkopedia 系数据许可核对）——必做；②Scientific Data 数据描述论文在审，发表即核（下轮查证是否已发表）；③ICASSP 全文与 5 条引用追踪——顺延不挂账；④《Bark and Howl 1D-CNN》候选——下轮判断价值；⑤窗口起点：本轮仍无"全部计划覆盖"的完整收尾（bioRxiv 全文与 JAVMA 全文持续付费墙/反爬不可得属外因），维持部分完成口径，窗口起点 2026-09-29；若下轮无新增外因阻塞且覆盖完成，可考虑登记成功水位。

---

## 2026-10-14 · Barkopedia任务口径纠正（非扫描）

- 原口径：10月13日周记／账本及datasets将其称为“个体隔离／跨犬泛化公开基准”。此口径作废，历史记录保留但不得继续引用。
- 依据：[官方HF数据卡](https://huggingface.co/datasets/ArlingtonCL2/Barkopedia_Individual_Dog_Recognition_Dataset)，2026-10-14读回：训练／测试均约每个60犬ID取片段；任务是已知犬身份分类，不是留出未见犬的泛化。标签隐藏不等于按犬分组。
- 修改：datasets当前行纠正，规模与MIT卡片标签保留，来源再授权仍未知。未下载数据、未运行模型，不推进扫描成功水位。

## 2026-10-13 · issue #9/#10/#11 事实核查落地（非定时扫描）

- 性质：协作方（老邪，云端）以 issue 形式提交三组事实核查；军师逐项**直读原始来源独立复核**后落正文，不照抄 issue。复核通道：猫叫论文全文（Europe PMC PMC6719916 XML）、犬吠论文表格（arXiv:2404.18739 HTML 版，与 ACL Anthology 同版）、四条元数据（Crossref API）。
- 更正（#9）：猫叫「96%」追溯到 **Ntalampiras 等，Animals 2019, 9(8):543**（CC BY，PMC6719916）——21 只成年猫（10 只 Maine Coon 同一主人＋11 只 European Shorthair 不同主人）、448 段（196＋252，均长 1.82s、约 1s 背景噪声）、DAG-HMM **95.94%**（对照：类别专用 HMM 80.95%、通用 HMM 76.19%、SVM 78.51%、ESN 68.9%）；**十折交叉验证未说明按猫隔离**；三情境为实验诱发（等食／陌生环境隔离／梳毛）。README「仍待追溯」、02 表 ❓、papers ❓ 三处同步升级；并明确与犬吠 62.18%（按犬分组）**口径不可比**。
- 更正（#10）：犬吠论文补四个口径——①四类情境**全部为陌生人在场**，"袭击主人"类因早期实验发现与很凶吠不可区分而**被剔除**；②情境增益仅 **+5.81pp**（56.37→62.18），各类 F1 45–91%；③品种 62.28% 的多数类基线为 **58.76%**（仅 +3.5pp）；④性别 68.90%／70.07% 的多数类基线为 **68.70%**，**未明显超基线**；个体识别 49.95%（基线 5.03%）。README／02／04-F／papers 四处同步。
- 更正（#11）：04-references A 节五条元数据经 Crossref 补全——Bastos 等 13 位作者（PLOS ONE 19(8):e0307189, 2024-08-28）；Chambers 等 10 位作者（Animals 11(6):1549, 2021-05-25）；O'Rourke 等（AJVR 86(3), 2025-03, DOI 10.2460/ajvr.24.09.0269）；Andics 等 6 位作者（Science 353(6303):1030–1032, 2016-09-02）；Abzaliev 等确认为 LREC-COLING 2024 正式会议论文（ACL 2024.lrec-main.1432, pp.16480–16486）。Andics 2016 脑图标注更正讨论**标待核**，未定性。
- 影响：犬吠「62.18%」由"接近六成的情境理解"收窄为"陌生人在场四分类、增益 5.8pp、性别任务未超基线"——对"家庭日常意图不可直接翻译"判断是**加强**；猫叫 95.94% 由媒体口径升级为论文报告，但按猫隔离缺失使其同样不能作泛化锚点。两篇口径不可比已写入正文。

---

## 2026-10-13 · 学术工程侧每周扫描（新规则测试运行，非定时触发）

- 运行：开始 2026-10-13 07:50（系统时间 Asia/Shanghai）；写入开始 2026-10-13 07:56（系统时间实测）；Git 提交时间戳：**2026-10-13T07:59:37+08:00**（477cdce，实测）。
- 采集窗口：2026-09-29～2026-10-13 07:50（补扫；前两轮均部分完成，成功水位仍未建立）。
- 轮换主题：无（本轮为手动触发的新规则测试运行）；上轮结转补查：NatureLM 权重卡与 repo 状态、犬吠 LREC 引用重挖、按钮／组合论文后续、HF 新条目、bioRxiv、Xeno-canto 条款。
- 必查项（逐项）：
  1. NatureLM HF 权重卡 — **完成** — `huggingface.co/api/models/EarthSpeciesProject/NatureLM-audio` — license 仍 cc-by-nc-sa-4.0、lastModified 2025-09-09、文件含 model.safetensors（连续两周挂账项本轮清除）
  2. NatureLM repo 版本／条款 — **完成** — GitHub REST API 空返回→备用入口 `commits/main.atom` 成功 — main 最新提交仍 2026-04-16（#18）、v1.0.2，本轮无新提交
  3. 犬吠 LREC 论文（Abzaliev 等，2024.lrec-main.1432）引用重挖 — **访问失败** — OpenAlex 无收录（DOI 与标题检索均无）、S2 DOI 端点 404、S2 search 端点 429 — 三个备用入口均失败，**不计无新增**，下轮 2026-10-19 继续
  4. 按钮论文／组合论文后续 — **完成** — `api.openalex.org/works?filter=cites:W4405168186` — 引用 26 条，最新 2025-11-04，窗口内 0 新增（仅对该查询成立）
- 预算顺序自检：必查是否全部完成 **否**（第3项访问失败）；读原文方法节／表格的条目数 **1**（Barkopedia 个体犬识别 HF 数据卡：训练／测试划分与每犬片段数，属方法级）；深查 2/上限5（不必凑满）
- 入库 **2**/上限6（只设上限，宁缺毋滥）：
  1. [Barkopedia 个体犬识别数据集](https://huggingface.co/datasets/ArlingtonCL2/Barkopedia_Individual_Dog_Recognition_Dataset) — 核查 2026-10-13 — ✅MIT — 数字口径：8,924 片段／训练 7,137＋测试 1,787／**60 只犬**（原始采集量未知，来源音频再授权待核） — 证据层级：数据卡方法级 — 为何有价值：首个可直接用于**个体隔离与跨犬泛化**检验的公开犬吠基准，且许可为 MIT（比既有 CC-BY-NC 系宽松），正对"跨数据集个体泄漏"判断缺口
  2. [犬-人社交游戏犬声数据集](https://doi.org/10.64898/2026.04.20.719471) — 2026-04-23 预印本 — ⚠️CC-BY-NC-4.0 不可商用 — 数字口径：30 场／**17 只犬**／6–24 月龄 — 证据层级：**摘要级，全文未读** — 为何有价值：正对"公开犬声数据多为社媒来源、缺家庭／交互场景受控采集"这一核心缺口，含视频上下文与跨个体泛化的初步证据
- 判断变化：①犬声数据格局再更新——除三个社媒来源大规模集外，新增**受控采集**（17 犬实验室游戏）与**个体识别基准**（60 犬）两类资源；"家庭／交互场景受控数据缺口"由"几乎空白"改为"已有首个受控公开候选，但规模小、许可不可商用、全文未核"；②出现首个 MIT 许可的犬吠公开基准（Barkopedia 个体识别），商用可行性须与来源音频再授权分开核，暂不改写"多数犬声数据不可商用"的整体结论。
- 筛除／存疑：组合论文引用中的《Home Ranges of Animals》书章节系列（5 条）为引用解析噪音，筛除；HF 上 Barkopedia 第三方再上传条目（PuneettArora 2026-09-06、hlx1021 2026-07-08）许可与来源再授权未核，存疑不入库；cat meow 各 HF 集（liladhii/isolated-cat-meows 等）规模与许可未核，存疑；Research Square《Adaptation of Speech and Bioacoustics Models》（2026-07-14）未核，列下轮候选。
- 其他发现（自由填写）：①Barkopedia 在 HF 上另有 breed／age／sex 三个分类子集（ArlingtonCL2，2025-04-15），可用于"同批数据多任务"对照；②Europe PMC 的 `SRC:PPR` 通道可稳定检索预印本（本轮 74 命中），可作 bioRxiv 官网之外的备用入口。
- 未入库但值得跟踪的线索：Barkopedia 挑战页其余任务子集；犬-人游戏数据集的数据托管仓库（定位后即核许可与规模）；cat meow 各 HF 集。
- 深查证据层级自报：2/5；本轮新条目整体层级 **混合（1 条数据卡方法级、1 条摘要级）**
- 覆盖（逐条）：HF models API｜`api/models/EarthSpeciesProject/NatureLM-audio`｜07:52｜发现（无条款变化）；GitHub REST repos｜`api.github.com/repos/earthspecies/NatureLM-audio`｜07:52｜**访问失败（空返回）**→备用入口 ATOM feed 成功；HF datasets API｜search=dog+bark／cat+meow／animal+vocalization，limit 6，sort createdAt desc｜07:53｜发现 4 条候选、2 条入库；OpenAlex｜`works/doi:10.1038/s41598-024-79517-6`、`works?filter=cites:W4405168186&per-page=25&sort=publication_date:desc`｜07:52｜发现 26 条引用、窗口内 0 新增；ACL Anthology｜`2024.lrec-main.1432.bib`｜07:53｜发现（论文正名）；OpenAlex｜`works/doi:10.18653/v1/2024.lrec-main.1432` 与标题检索｜07:54｜**无收录**；S2｜DOI 端点、search 端点｜07:56｜**404／429 访问失败**；Europe PMC｜`SRC:PPR AND (cat OR dog) AND (vocalization OR bark OR meow)`，pageSize 15，sort P_PDATE_D desc｜07:54｜74 命中、1 条入库；crossref｜`works/10.64898/2026.04.20.719471`｜07:55｜发现（许可 CC-BY-NC-4.0）；bioRxiv 全文｜`biorxiv.org/content/10.64898/2026.04.20.719471v1.full`｜07:56｜**访问失败**（返回长度 17，被拒）
- 未完成与下轮承诺（2026-10-19）：①犬吠 LREC 引用重挖——**必做**，换 OpenAlex 收录恢复／S2 限流解除，不得再挂账；②犬-人游戏数据集全文与数据托管位置——必做；③Xeno-canto 条款——**本轮给结论：降级为季度核查（下次 2027-01 首周）**，理由鸟类为主、非四线重点；④AAC 框架 §6／§9–11 全文、JAVMA 短头颅猫全文——顺延；⑤bioRxiv、NatureLM 权重卡两项挂账本轮已清除。

---

## 2026-10-13 · issue #2 复核纠正（非定时扫描）

- 性质：针对第二次扫描（f658358）的正文纠正，由 [issue #2](https://github.com/gethlx/pet-aic-research/issues/2)（R1–R8）驱动；papers 原文已改、规则已补，历史周记不回改，被本节取代的口径不得继续引用。证据见 [复核报告](../reports/2026-10-13-research-周更新复核.md)；关键项由我方直读原文独立复核（Europe PMC 全文 XML、PubMed 官方摘要、crossref 参考书目），未直读者已标待核。
- 更正（R1）：Multi-QuadEmoNet **规模三分写**——原始每情绪类别 100 条、取自 YouTube／Kaggle／GitHub；增强（加噪／变调／高通）至每类 1,000（犬 2,000／猫 6,000）。摘要"自收集 6000 猫＋2000 犬"是**增强后计数**，非独立采集量，**独立个体数未知**；标签为公开来源自带、经一名兽医博士验证（无多标注者一致性报告）；80:20 未说明按个体／源录音隔离及增强与划分先后，增强泄漏风险待核。
- 更正（R2）：JAVMA 短头颅猫条目**补回核心负面结果**——关键点定位精度下降（NRMSE 19.96% vs 中头型为主 16.76%）、**疼痛预测泛化差**（最佳配置 MAE 0.168／R² 0.115／Pearson 0.374）、明确"需构型专门数据集"；200 张**图像**≠200 只猫。原"可行性评估含局限"的弱化表述作废。
- 更正（R5）：Kuhlmeier 评论——crossref 参考书目 6 条中**无四按钮计算机游戏系统论文**，删除该错误引用关系；保留在线 2025-07-22／期次 2026-06 区别。
- 收窄（R3／R4）：FGS chatbot——原文明称重测**同一 chatbot 版本**，两月间一致性变化**不得归因版本漂移**；无规则对照，**不得外推"LLM 相对规则也无增益"**；参考标准单一专家、图像取自其本人数据库；LoA 跨阈值是一致性差值范围，不等于临床误诊率。AAC 框架——未经经验验证（待核），由"方法论升级"降为**候选观察方案**。
- 更正（R8）：周记"写入开始约 10:25"与 Git 提交时间戳 10:20:01 直接冲突（提交早于所记写入开始）→ 该估计值作废、改标**未知**；规则收紧为"凡与可验证时间戳冲突的记忆估计一律标未知"。
- 流程（R6／R7）：周记"必查三件完成"与同条所列"LREC 引用重挖因限流失败"自相矛盾，改为逐项标注完成／失败；AUTOMATION 补预算优先级（必查→1–2 篇读方法节→再找新文献；深查配额不必凑满）、必查项连续两周挂账须给轮次承诺或缩减计划、查询记录补日期与返回上限字段。
- **复发提示**：R1（规模口径）与 R8（时间源）与 issue #1 同类，上周所加规则未被执行到位——单纯"写进规则"不够，本轮改为可勾选字段与冲突即作废的硬口径。

---

## 2026-10-12 · 学术工程侧每周扫描第二次运行（定时任务）

- 运行：开始 2026-10-12 10:07、写入开始约 10:25（Asia/Shanghai，内存估计）；Git 收尾时间以提交时间戳为准。
- 采集窗口：2026-09-29～2026-10-12 10:07（补扫；上轮部分完成不推进水位，成功水位仍未建立）。
- 轮换主题：10 月第二周「按钮、认知、反向训练与负面结果」＋ issue #1 R7 补查（猫声、临床/疼痛与负面结果、覆盖记录字段、同团队引用偏差控制）。
- 完整性：**部分完成**——必查三件完成（NatureLM 状态复查、按钮两论文引用重挖；犬吠 LREC 论文引用重挖因 S2 search 限流未完成，计访问失败）；R7 四项补查中猫声与临床/疼痛完成、覆盖字段已记、团队归并已执行（Steagall FGS 系、VIT 计算机系单条目归并）；bioRxiv、ESP 其余 repo、HF 新条目、Xeno-canto 条款、NatureLM HF 权重卡复查未覆盖（连续第二周）。不登记成功水位。
- 入库（papers，7 处）：①Multi-QuadEmoNet 猫犬叫声情绪分类（✅Front Vet Sci 2026-06-22 正式发表 CC BY；摘要级数字犬 95%/猫 90% 待原文复核；标签来源与个体划分未知；数据自收集未公开——补上 R7-①猫声覆盖缺口首篇正式发表参照）；②Longhitano Springer 章节（⚠️摘要级，Beti 85%/Kisha 91.8% 待复核）；③LLM chatbot 评 FGS 一致性（✅Sci Rep 2025-12-09，50 图×4 chatbot×2 轮 Bland-Altman，多数一致性不可接受、LoA 跨镇痛阈值 0.39——**负面结果入库**，LLM 不能直接当兽医疼痛评估器）；④短头颅猫眼痛 FGS 自动管线（✅JAVMA 2026-07-22 摘要级，Steagall 系按团队归并）；⑤按钮 AAC"情境化交流事件"方法论框架（⚠️Frontiers in Animal Science 2026-08-26 摘要级，分析单元从孤立按键转向事件——与既有主人偏差判断一致）；⑥声板评论 Kuhlmeier（✅L&B 2025-07-22 元数据级，评论无摘要）；⑦AI 伴侣动物交互综述（✅ACM TOMM 2026-06-09 摘要级）。另 Grimace ML 系列行改"部分拆分"并挂 Animals 2026-08-18 micro-expression 综述（明示尚无已验证通用跨物种框架）。
- 入库（tooling）：NatureLM 行补 2026-10-12 复查注记（main 最新提交仍 2026-04-16 #18、MIT 未变；repo pushed_at 2026-09-21 属元数据/旁支动静，非 main 新提交——GitHub REST commits 限流后经 commits ATOM feed 核实）。
- 判断变化：①按钮线方法论升级——从"是否理解词义"转向"情境化交流事件"单元，操作化路径与既有偏差判断兼容；②LLM 疼痛评估获具体负面证据，支撑"LLM 相对规则/专家无免费增益"边界；③猫声情绪分类出现正式发表可及文献，但标签方法与个体划分仍未知，不改变"猫声标签质量未知"判断；④**窗口内按发表日期 0 新增**——本轮入库全部为引用追踪与补查命中的窗口外文献（依"允许补入改变判断的旧文献"条款），不得表述为"窗口内新增"。
- 筛除／存疑：arXiv 犬吠（cs.SD/eess.AS/cs.LG）与猫叫（全字段）查询窗口内 0 新增——**仅对该查询成立**，8+4 条命中均为语音/视听/艺术类误匹配；S2 PLOS ONE 引用列表中两条巴西 Saúde em Debate（青春期物质滥用）与一条 Physics of Life Reviews 内心语音评论为引用解析噪音，筛除；theherd.news 对 Multi-QuadEmoNet 的二手批评仅作线索，不入库。
- 深查配额：3/5（chatbot-FGS 原文页、Frontiers AAC crossref 摘要、Multi-QuadEmoNet 原文页+PDF 摘要）；Longhitano、JAVMA、micro-expression 综述、ACM TOMM、Kuhlmeier 为摘要/元数据级。均未读方法节全文——**本轮新条目整体仍为摘要级，非方法核验**。
- 覆盖（访问时间均为 2026-10-12 上午）：S2 citations API×2（PLOS ONE 按钮 9 条→1 条新增分析、组合论文 7 条→3 条新发现）访问成功；arXiv API×3（"cat meow"+eess.AS；"cat meow"OR"cat vocalization"全字段；"dog bark"+三分类）访问成功；GitHub API repos 成功、REST commits 429 失败→commits ATOM feed 成功；PubMed 网页 **reCAPTCHA 拦截**→Europe PMC API 成功（hitCount 36，窗口内按发表日期 0 新增；关键词 feline grimace scale machine learning）；crossref API×5 DOI 成功（摘要 5/5，Kuhlmeier 无摘要属实）；WebSearch 猫声关键词检索成功；Frontiers 官网直抓 JS 渲染摘要不可得→crossref 补齐；S2 search 端点 **429×3**（10:12/10:15/10:19）→犬吠 LREC 引用更新**访问失败未完成**，不计无新增。精确查询词与调用记录：S2 `graph/v1/paper/DOI:{doi}/citations`（fields=title,year,externalIds,publicationDate,venue）、arXiv `export.arxiv.org/api/query`（上述查询串，sortBy=submittedDate）、Europe PMC `webservices/rest/search?query=feline%20grimace%20scale%20machine%20learning`、crossref `api.crossref.org/works/{doi}`。
- 下轮（2026-10-19）：轮换第三周「疼痛／生理／健康预警的外部与纵向验证」正对本轮 JAVMA/chatbot-FGS 延伸；补犬吠 LREC 引用重挖（S2 search 限流恢复后）；HF 新条目与 bioRxiv 仍挂账；窗口起点按水位规则仍为 2026-09-29。

---

## 2026-10-05 · issue #1 复核纠正（非定时扫描）

- 性质：针对本周首次扫描（7ca2433）的正文纠正，由 [issue #1](https://github.com/gethlx/pet-aic-research/issues/1)（R1–R9）驱动；papers／datasets／tooling／AUTOMATION 原文已改，历史周记不回改，被本节取代的口径不得继续引用。证据详见 [复核报告](../reports/2026-10-05-research-周更新复核.md)。
- 更正（R1）：CREMD 样本单位为**呈现条目合计 923**（402＋402＋119，23 标注者，缺"无上下文有音频"条件），非"923 片段×3 模式"；标注一致性／信心≠真实情绪准确性。
- 更正（R2）：Dog2vec **收集 6000+ 小时在线视频，清洗后约 150 小时犬吠用于训练**，两者勿混；分任务 F1（吠声类型 macro-F1 0.7138、事件检测 0.8287）代替摘要相对增益表述。
- 更正（R3）：Biologia Futura 综述 Version of record 2025-07-29（2025-06 为期次），内容为犬发声多面向综述、非仅声板。
- 更正（R8）：本周周记"写入完成约 10:45"为运行记忆估计、时间源不可靠——Git 作者／提交时间实测 10:22:20／10:22:36；主提交实为 4 个 research 文件＋账本共 5 文件，"6 文件"口径作废。
- 补强（R4/R5/R6）：EmotionalCanines 官方 LICENSE 为 CC-BY-NC-SA-4.0（2026-10-05 直读核查）；四按钮研究为 1 犬 PoC 且披露作者产品公司利益关系，音质研究 17 普通犬＋7 GWL 犬、FluentPet Classic 条件最差（负面结果保留）；模型合并增益为闭集 40 标签／425 样本 F1 0.09→0.28；NatureLM 边界收窄为"尚无犬猫家庭意图验证"。
- 流程（R7/R9）：AUTOMATION 增覆盖记录字段（访问失败与无新增分开记、API 失败换官方网页／期刊备用入口重试、单查询 0 新增不得外推）与下轮（2026-10-12）补查重点（猫声、临床／疼痛、负面结果、同团队引用偏差控制）；`.workbuddy/`（本地运行数据，仅含记忆日志）加入 .gitignore。

---

## 2026-10-05 · 学术工程侧每周扫描首次实际运行（定时任务）

- 运行：开始 2026-10-05 10:08、写入完成约 10:45（Asia/Shanghai）；Git 收尾结果见导航账本。
- 采集窗口：2026-09-29～2026-10-05 10:08（首次规则：自 2026-10-01 回溯 2 天）；关注对象当前状态与旧事实纠错不受窗口限制。
- 轮换主题：每月第一周「行为／声学及个体外泛化」。
- 完整性：**部分完成**——必查三件与定向检索在预算内完成；bioRxiv、ESP 其余 repo release、HF 新条目、Xeno-canto 条款、Google Scholar Alerts 未覆盖；PubMed 访问失败。不登记成功水位，下轮补扫。
- 入库（papers）：①犬语音素字母表（Wang等，✅ACL 2025 杰出论文，摘要页已核、全文待读）；①CREMD 标注研究（⚠️预印本，923片段×3模式，标注偏差证据）；②按钮后续三条（四按钮游戏系统 Learning & Behavior 2025-11-04、播放音质 Sci Rep 2025-04-28、Biologia Futura 综述 2025-06-01，均元数据级未读全文）；③NatureLM 模型合并论文（⚠️arXiv 2511.05171，官方 README 已引用）。
- 入库（datasets）：DogSpeak（✅官方 README 自述 77,202 seqs/156犬/33.16h，HF 公开）；EmotionalCanines（⚠️1,400 段 arousal/valence，仅哈士奇/柴犬）；Canine Age Transition（✅79,142 BUs/125犬/11.4h 纵向，CC BY-NC-SA 4.0）。
- 入库（tooling）：Dog2vec 线索（⚠️Interspeech 2025 自述，repo/许可待核）；NatureLM 行状态更新。
- 判断变化：①NatureLM-audio 发表状态由「预印本待核」改为「ICLR 2025 已发表」，权重 CC-BY-NC-SA-4.0 未变；②犬吠公开数据格局更新：出现三个大规模公开数据集，均为社交媒体来源、非家庭受控采集，许可均 CC BY-NC-SA 系（不可商用）——不改变「家庭多模态受控数据缺口」判断；③跨数据集个体泄漏风险获官方自述证实（Age Transition×DogSpeak 重叠个体警告），按个体隔离测试的必要性有新证据。
- 筛除／存疑：arXiv「dog bark」「cat meow」窗口内 0 新增；arXiv 2609.33458（音频 LLM「狗」概念定位，2026-09-27，窗口外且边缘）记观察不入库；Barkopedia 犬情绪数据集仅第三方 HF space 转述，未核，存疑；「Phonetic and Lexical Discovery of Canine Vocalization」与 Dog2vec 详情并入音素字母表条与 tooling 行待核。
- 深查配额：5/5（模型合并、CREMD、DogSpeak、EmotionalCanines、音素字母表）。
- 覆盖（均 2026-10-05 上午）：NatureLM repo（github）访问成功——ICLR 2025/v1.0.2/最后提交 2026-04-16；NatureLM HF 权重卡访问成功——许可与 out-of-scope 边界；PLOS ONE 按钮论文引用（Semantic Scholar API）访问成功——3 条后续；犬吠 LREC 论文（Semantic Scholar 检索＋引用）访问成功——12 条引用；arXiv API「dog bark」「cat meow」访问成功——窗口内 0 新增；arXiv CREMD 页、ACL Anthology 音素页、ACM MM 两条目（S2 API）访问成功——深查通过；WebSearch（数据集仓库）访问成功——HF 与官方 repo 线索；PubMed E-utilities **访问失败**（NCBI 反滥用屏蔽）——兽医临床窗口内增量未知，下轮补查，不计为无新增。

---

## 2026-10-01 · 审核纠正（非定时扫描）

- 采集性质：针对既有错误核对原论文、官方模型卡和监管说明；未全扫四线，不登记成功扫描水位。
- 更正：犬吠四类情境62.18%、多数类基线56.37%；近70%是另一性别任务。数据可向作者申请，商用许可未知。NatureLM代码MIT与所列权重CC-BY-NC-SA-4.0分开；犬猫家庭任务未验证。
- 更正：按钮词／结果有限关联及利益关系、PetPace声学机制、兽用法规边界；论文报告不替代部署验证。
- 更新：papers、datasets、tooling、supply-chain、README、sources；补测试划分、基线、负面结果、标签偏差、逐项许可和版本。
- 存疑／筛除：撤销NatureLM“开源可直接商用”、主人反馈唯一真值、硬件参数普遍已核实；猫叫96%、部分旧题名与样本继续待核。原papers实有12条候选记录，包含访谈／系列线索，不是13篇已核论文。
- 核验依据：[原始来源](../docs/04-references.md#f-2026-10-01-原始来源复核与纠正)；[报告](../reports/2026-10-01-审核与纠正报告.md)。配置和Git结果见报告／导航账本。


## 2026-09-30 ~ 10-01（建仓历史原记录，非完整周扫描）

> 以下保留当时记录供追溯，其✅和结论不代表当前核验状态；被上方纠错记录取代的口径不得继续引用。

- ✅ 论文线：初始收录 13 条（四层分组，见 papers.md），含 UCSD 两篇 2024、U-M 2024、Mars 系列期刊、NatureLM-audio。
- ✅ 数据集线：初始收录生物声学 5 库 + 基准 2 项；识别三大数据缺口（家庭多模态、中文环境猫叫、老年犬夜间基线）。
- ✅ 工具线：NatureLM-audio v1.1 demo（2026-04-09 更新）确认开源可用；FilterNet 无官方开源，列为复现项。
- ✅ 供应链线：传感器五类格局 + 代工产业带 + 认证四项完成初始盘点；重点标记「健康宣称的医疗器械监管边界」为产品级风险。

### 存疑区

- ❓ BEATs（Microsoft）license 条款待确认，影响 NatureLM 衍生商用链路。
- ❓ U-M 犬吠数据集是否公开分发（论文未附公开链接）。
- ❓ Watkins/Animal Sound Archive 的商用条款原文未逐条核对，暂标学术使用。
