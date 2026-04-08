# RobotWin 标注软件实施指南（给新接手工程师）

本文件给不熟悉 LingBot-VA/RobotWin 背景的工程师使用。目标是快速实现可用的 chunk 标注工具，并保证输入输出能对接现有实验链路。

## 1. 要做什么

你要做的是一个本地标注工具，用于给 `chunk` 打二分类标签：

- `coarse`
- `fine`

UI 最低要求：

- 上方：播放当前 chunk 视频
- 右侧：动作各维度随时间变化曲线
- 下方：`Replay`、`Coarse`、`Fine` 按钮
- 页面可见：标注进度（总进度 + 当前任务进度）
- 可筛选：只标某些任务（如 `adjust_bottle`、`open_microwave`）

---

## 2. 数据从哪里来

当前项目已有扫描结果，建议先直接使用这些结果生成标注池：

- 扫描结果目录示例：
  - `/home/ZGGY/lingbotva/train_out/phase_loss_scan/*`
- 关键输入文件（每个 scan 目录下）：
  - `per_state_loss.pt`（chunk 粒度主数据）
  - `scan_args.json`（参数记录）
  - `summary.csv`（聚合统计，可忽略）

原始 LeRobot 数据集路径（历史运行示例）：

- `/mnt/sda/syr/lerobot_datasets/robotwin-clean-and-aug-lerobot`

说明：工具本身不必直接依赖训练代码，可先读 `per_state_loss.pt` + 预渲染视频文件做标注。

---

## 3. 关键概念与 chunk 划分规则

### 3.1 基本单位

- 原始样本：一个 episode 的一段轨迹（dataset sample）
- 标注单位：从该样本切出的短 `chunk`

### 3.2 现有切分参数（默认）

- `window_frames = 2`
- `stride_frames = 2`（或 1，取决于扫描配置）
- `action_per_frame = 16`

### 3.3 划分公式

设父样本 action frame 总长为 `F`：

- `chunk_frame_start` 遍历：`0, stride_frames, 2*stride_frames, ...`
- `chunk_frame_end = chunk_frame_start + window_frames`
- `chunk_slot_start = chunk_frame_start * action_per_frame`
- `chunk_slot_end = chunk_frame_end * action_per_frame`
- `local_start_frame = parent_local_start_frame + chunk_slot_start`
- `local_end_frame = parent_local_start_frame + chunk_slot_end`（再与父样本末尾取 min）

`state_uid` 规则（已在现有结果中提供）：

- `parent_state_uid|chunk_f{start}_{end}`

不需要你重新实现切分；直接使用已有 `state_uid` 和 chunk 元信息即可。

---

## 4. 输入格式（你要消费）

建议先产出一个统一 `manifest`（CSV/Parquet 均可），每行一个 chunk。

最小字段：

- `state_uid`（主键）
- `task_name`
- `dataset_repo_id`
- `episode_index`
- `chunk_frame_start`
- `chunk_frame_end`
- `chunk_abs_frame_start`
- `local_start_frame`
- `local_end_frame`
- `video_path`（该 chunk 对应视频）
- `action_series_path` 或 `action_series_json`（动作曲线数据）
- `auto_phase`（可选，仅参考）

建议额外字段：

- `is_transition`
- `phase_segments`
- `matched_segments`

这些字段在 `per_state_loss.pt` 的 `phase_definition` 中可找到。

---

## 5. 输出格式（你必须产出）

最终需要导出 `manual_labels.csv`，每行一个 `state_uid` 的当前有效标签：

- `state_uid` (string, required)
- `manual_phase` (`coarse|fine`, required)
- `label_confidence` (`high|medium|low`, optional)
- `annotator` (string, required)
- `task_name` (string, required)
- `episode_index` (int, required)
- `labeled_at` (ISO timestamp, required)
- `comment` (string, optional)

要求：

- `state_uid` 全局唯一定位一个 chunk
- 重复标注以最新记录为准，保留更新时间
- 导出时保证 UTF-8 编码

---

## 6. 动作曲线显示要求

输入动作序列建议统一为 `T x D`：

- `T`：时间步（chunk 内 action 步）
- `D`：动作维度（通常 16，若含 padding 维则按配置隐藏）

前端最低功能：

- 全部维度可见
- 可按维度开关显隐
- hover 显示该时刻各维值
- `Replay` 时曲线指针回到起点

---

## 7. 任务筛选与进度统计

任务名来源：

- 可从 `dataset_repo_id` 推导（常见规则：`<task>-...`）
- 或从 manifest 显式字段 `task_name` 读取

进度统计最低项：

- `total_labeled / total_chunks`
- `task_labeled / task_total`
- `remaining`

建议 UI 置顶实时显示。

---

## 8. 最小后端接口（建议）

- `GET /api/tasks`：任务列表 + 每任务进度
- `GET /api/chunks?task=...&status=unlabeled`：拉取待标注样本
- `GET /api/chunks/{state_uid}`：chunk 详情（视频 + 动作）
- `POST /api/labels`：提交 `coarse/fine`
- `GET /api/progress`：总体进度
- `POST /api/export`：导出 `manual_labels.csv`

---

## 9. 本地目录建议

```text
robotwin-annotator/
  app/                    # 前端或后端代码
  data/
    manifest/             # chunks manifest
    media/                # chunk 视频
  outputs/
    labels.sqlite
    manual_labels.csv
```

---

## 10. 验收标准（必须满足）

1. 能按任务筛选并完成 `coarse/fine` 标注。
2. 每条标注能回溯到唯一 `state_uid`。
3. 进度统计正确。
4. 导出的 `manual_labels.csv` 能直接用于后续分析脚本。
5. 软件崩溃或关闭后可断点续标，不丢标注。

---

## 11. 常见坑

- 不要用 `index` 作为主键，必须用 `state_uid`。
- 不要把自动标签当最终标签，`auto_phase` 仅参考。
- 不要把不同任务混成单一进度条，至少要有任务内进度。
- 不要依赖训练环境才能运行标注工具；标注工具应独立可启动。

---

## 12. 对接联系人需要你确认的仅两件事

1. chunk 视频是“现成给你”还是“你需要从原视频按 chunk 裁剪生成”。
2. 动作曲线数据来源是 manifest 内嵌还是单独文件路径。

其余按本文件默认约定即可开工。

---

## 13. Codex 追溯信息（供后续续接）

以下信息可用于后续让 Codex 快速接续本次工作：

- 仓库：`/home/ZGGY/robotwin-annotator`
- 远程：`git@github.com:GuangyuZhuge/robotwin-annotator.git`
- 分支：`master`
- 初始化提交：`724c718` (`chore: initialize robotwin annotator project`)
- 指南提交：`3d3f697` (`docs: add implementation guide for annotation tool`)

本次需求来源文档（上游项目）：

- `/home/ZGGY/lingbotva/doc/robotwin数据集标注软件生成方案.md`
- `/home/ZGGY/lingbotva/doc/阶段动作误差与cutoff_idx关系_证明实验完整方案.md`

说明：

- 当前环境无法提供独立“对话会话码”供外部检索。
- 如需续接，请在新对话中提供上述仓库路径 + 提交哈希，Codex 可直接定位上下文并继续开发。
