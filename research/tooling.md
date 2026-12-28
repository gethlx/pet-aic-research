# tooling · 模型与工程资源

> 2026-10-01纠正。代码、权重、数据及依赖分别核查；当前表中“待核”不能用于商用判断。最新commit日期不是可用性证明。

## 模型

| 资源 | 任务／形态 | 代码许可 | 权重／数据与商用 | 当前证据与可用性 |
|---|---|---|---|---|
| NatureLM-audio | BEATs＋Llama3.1-8B相关生物声学模型 | ✅[当前MIT LICENSE](https://github.com/earthspecies/NatureLM-audio/blob/main/LICENSE) | ✅[所列权重CC-BY-NC-SA-4.0](https://huggingface.co/EarthSpeciesProject/NatureLM-audio)，不据此允许直接商用；[数据逐记录许可](https://projects.earthspecies.org/naturelm-audio/datasets.html)；基座／依赖另查 | 核查2026-10-05：✅论文已发表于[ICLR 2025](https://openreview.net/forum?id=hJVdwBpWjt)；repo v1.0.2、最新提交2026-04-16（#18），窗口内无变化；模型卡明示未测试任务：个体识别、call-type/生活阶段分类（仅鸟类测过）；**尚无犬猫家庭意图验证**——这不等于模型完全没有犬猫相关能力或数据；官方README引用合并法（[arXiv 2511.05171](https://arxiv.org/abs/2511.05171)，merging_alpha 0.4–0.6），实验应固定具体提交（c708df7）与权重版本。未本地复现，犬猫适用性待测。2026-10-12复查：main分支最新提交仍为2026-04-16（#18）、MIT未变（GitHub API＋commits ATOM feed）；repo pushed_at 2026-09-21属元数据/旁支动静，非main新提交；HF权重卡本轮未复查。2026-10-13复查（清除连续两周挂账项）：HF API 权重卡 license 仍为 cc-by-nc-sa-4.0、lastModified 2025-09-09、下载441／点赞39、文件含 model.safetensors；GitHub REST API 本轮空返回→改用 commits ATOM feed 备用入口，确认 main 最新提交仍为 2026-04-16（#18）、本轮无新提交。2026-10-19复查：HF权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载340）；**main出现新提交 d95b645（2026-10-13T08:12Z）"Clear Dependabot vulnerabilities: dependency bumps, torch 2.6 on CUDA…"——依赖修补类提交，非模型行为或许可变化**（api.github.com整站403限流→github.com主站commits/main.atom备用成功，连续第三次验证该备用入口）。2026-10-26复查：HF权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载245/点赞39）；**main新提交 #21（2026-10-23T07:59Z）"Import docs site and add MkDocs tooling"——文档工具类提交（导入文档站＋MkDocs），非模型行为或条款变化**（主站atom通道第4次可用）。2026-11-02复查：HF权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载348/点赞39）；**main窗口内两笔新提交**——#22（2026-10-29T14:57Z）"Clear more Dependabot vulnerabilities"（自述lock-only upgrades，torch/transformers/peft不变）；#20（2026-11-01T10:55Z）**"Version bump to v1.1.0"——commit diff仅pyproject.toml/uv.lock版本号1.0.2→1.1.0，纯打包版本跳变，非模型行为/权重/许可变化**（tags已见v1.1.0；GitHub REST releases API本轮429限流，改用commit.diff＋tags页备用入口核清，连续第5次走atom/主站通道）2026-11-09复查：HF权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0、下载650）；main窗口内（2026-10-31起）无新提交，最新仍为#20 v1.1.0（2026-11-01，上轮已定性纯版本号跳变）（commits/main.atom，连续第6次走主站通道）2026-11-30复查（2026-12-01补录）：HF权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0）；main窗口内（2026-10-31起）无新提交，最新仍为#20 v1.1.0（commits/main.atom）；**downloads字段88,874较11-16的1,682大幅跳变、downloads_alltime=null——字段口径或热度变化待核，不作使用量或流行度结论**。2026-12-01月度轻查（v9起降为月度）：HF权重卡无变化（lastModified 2025-09-09、cc-by-nc-sa-4.0）；main窗口内无新提交（最新仍#20 v1.1.0，commits/main.atom）；**downloads字段88,874→95,933继续增长、downloadsAllTime仍null——字段口径待核维持**（HF字段定义下次复查一并核） |
| Dog2vec | 犬吠专用SSL表征 | ✅[作者repo](https://github.com/fispresent/dog2vec)（许可待核）；[实验室页](https://uta-acl2.github.io/research.html) | 权重／数据待核 | ✅[Interspeech 2025原文](https://www.isca-archive.org/interspeech_2025/li25o_interspeech.pdf)（pp.1698–1702），核查2026-10-05：**收集6000+小时在线视频，清洗后约150小时犬吠用于训练（两者勿混）**；分任务F1——吠声类型macro-F1 0.7138（最佳对照0.6318）、事件检测0.8287（0.8097），"相对+8.2%"非全任务共同提升；不证明情绪/意图理解。未复现 |
| AVES／BirdAVES | 动物声音表征 | [ESP仓库入口](https://github.com/earthspecies)，具体repo／版本许可待核 | 权重和数据待核；撤回“开源即可商用”推定 | 维护日期及原“鸟类+20%”对应任务待核。**AVES2 核查2026-12-28**：ESP 在 HF 的 esp-aves2-* 系列（sl-beats/eat/effnetb0 等 10+ 条，含 esp-aves2-naturelm-audio-v1-beats）权重卡 [README frontmatter＋正文双处明写 CC-BY-NC-SA-4.0](https://huggingface.co/EarthSpeciesProject/esp-aves2-sl-beats-all)（卡内两处一致直读；库内无独立 LICENSE 文件；HF cardData API 字段为空——同登记链路层级差异如实记）；**商用按 NC 对待**，父模型 BEATs（AudioSet 预训）许可另列待核 |
| wav2vec2 | 人类语音预训练迁移 | [fairseq](https://github.com/facebookresearch/fairseq)／[HF模型入口](https://huggingface.co/models?search=wav2vec2)，具体实现许可待核 | 实现许可不覆盖所有checkpoint；具体权重／数据待核 | 犬吠论文方法可借鉴，资源版本和复现待核 |
| BEATs | 音频编码器 | ✅[Microsoft入口](https://github.com/microsoft/unilm/tree/master/beats)——unilm 根 LICENSE **MIT**（2026-12-28 直读原文），beats 子目录随 repo | **checkpoint 及依赖待核**——核查2026-12-28：全部 checkpoint 经 OneDrive 链接分发（README 表格直读），**README 未写 checkpoint 许可条款**，代码 MIT 不自动覆盖权重文件；不以代码或论文存在推定商业许可 |
| FilterNet | IMU行为分类方法 | [论文](https://doi.org/10.3390/ani11061549)，无已确认官方开源repo | 无可直接取得部署资源证明 | 方法可借鉴，需自研复现；生产规模不是本项目验收 |

## 工具线索

| 工具 | 用途 | 原始入口／许可与版本状态 |
|---|---|---|
| mem0（mem0ai） | LLM agent 记忆层（向量＋BM25＋实体多信号检索、实体链接、时序检索）；v9「记忆与跨次接续」修订机制候选（12-14 轮） | ✅[GitHub repo](https://github.com/mem0ai/mem0) Apache-2.0（README 徽章，核查2026-12-14）；OSS SDK 自托管（默认 in-memory vector＋SQLite history，Node quickstart 直读）；Python SDK 2.2.1／TS 3.3.1（pyproject 2026-09）；README 自报 benchmark（LoCoMo 92.5 等）为平台版口径、明示开源用户数字不同——⚠️来源自报不采信。**核查2026-12-14（README＋quickstart 文档级＋最新提交标题级）：2026-04 新算法文档明示 "Single-pass ADD-only extraction — one LLM call, no UPDATE/DELETE. Memories accumulate; nothing is overwritten"**，最新 docs 提交（2026-12-08）"document search hiding superseded memories by default"——**"删除的实际覆盖"在该工件当前形态＝检索层屏蔽过时记忆而非物理删除**；quickstart API 面（add/search）未展示 delete；**核查2026-12-28（main 分支 mem0/memory/main.py 代码级直读，未实跑不称复现）**：API 层 `update`／`delete`／`delete_all`／`history` 在 main 分支**全部现存**（main.py:1829/1883/1904/1960 同步版＋async 对应版）——**12-14"是否仍保留待核"闭合为"现存"**；delete 行为＝`vector_store.delete` 物理删除该条＋`db.add_history` 写入 'DELETE' 事件且**保留 prev_value 原文**（`_delete_memory`，main.py:2116–2134 直读）——**该工件"删除语义"＝物理删向量＋审计表留原值并存**，不是"仅检索屏蔽"；活跃维护（2026-11~12 连续提交）；复杂记忆框架必要性仍不判定——与 papers ⑤ Claude memory tool／ChatGPT Memory FAQ（简单做法）对照，mem0 为专用框架侧候选锚 |
| Voxaboxen | 动物声音标注 | [ESP组织](https://github.com/earthspecies)，具体repo、license、维护日期待核 |
| Biodenoising | 生物声学去噪 | [ESP组织](https://github.com/earthspecies)，具体repo、license、维护日期待核 |
| BEANS／BEBE评测脚本 | 基准评估 | [ESP组织](https://github.com/earthspecies)，脚本与子数据许可分开核对 |
| Hugging Face Audio栈 | 数据与训练 | [HF文档](https://huggingface.co/docs)，具体包／版本许可待核，不笼统写Apache-2.0系 |

## 传感器选型问题

| 方案 | 可研究任务 | 必须核验的宠物适配条件 |
|---|---|---|
| IMU | 行为分类 | 位置、项圈松紧、犬种、采样／功耗、人与宠物接触混淆；不能泛称佩戴位置无影响 |
| 声学生理检测 | 脉搏／HRV | PetPace官方机制说明，具体型号和独立性能待核 |
| PPG | 生理候选 | 毛发、贴合、肤色及运动伪影；不能用PetPace当PPG实证 |
| 60GHz雷达 | 静息呼吸／心率候选 | 姿态、遮挡、距离、多宠和织物条件，不能泛称穿织物无碍 |
| 麦克风 | 声学分类 | 风／摩擦／电视人声、多宠声源归属及未见家庭测试 |
| 摄像头 | 行为／如厕 | 夜视、遮挡、多宠识别、人像隐私和数据可导出性 |
| GPS／通信 | 户外定位 | 具体模块、功耗、覆盖与无线规则，不与健康识别性能混用 |

首次复现前固定硬件／软件版本、任务样本、基线与许可。参数或厂商宣传不替代宠物场景实测。
