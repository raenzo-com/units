# Unit 1S — Agent Swarm

运行在 [Unit 2C（Cluster）](../cluster/README.md) 内的多角色 AI Agent 编队设定与资产记录。

---

## 基础档案

- **名称**：`agent-swarm`
- **Unit 代号**：`1S`（Code `1`, Type **S**warm）
- **所属编队**：`1S 0L 2C 2D` → **`One soul to see today`**（「一缕灵魂，见证今日」），详见 [Unit 编队代号体系](../README.md)
- **对应部署**：`home-ops/apps/agent-swarm`
- **关联身份**：GitHub App `raenzo-agent-swarm`（Webhook / Reaction）+ 专用提交账号 `raenzo-bot`

---

## 命名与代号释义

- **`1S`**：Code `1`，Type **S**warm（多池蜂群编队）。
- 在编队连读 **`1S 0L 2C 2D`** 中，与博客代号 **`0L`** 自然咬合出 **`One soul`**——多个独立角色池共享同一套身份、记忆与工程规范。

---

## 编队概览

- **角色池结构**：1 个 `lead` 协调者 + 10 个 24/7 待命的 StatefulSet `worker` 池（`coder`、`reviewer`、`tester`、`researcher`、`ux-principles`、`content-writer`、`content-reviewer`、`content-strategist`、`discoverability-optimizer`、`forward-deployed-engineer`），各池独立 PVC 持久化身份。
- **执行与模型路由**：基于 `pi` coding agent（自建镜像 `ghcr.io/2017fighting/agent-swarm-worker`，内置 `mise`、`uv`、`kubectl` 等工具及 SSH 提交签名补丁），经集群内 `magpie` 模型网关统一路由。
- **存储与产物**：共享 CloudNativePG Postgres（含只读 `db-query` 角色）、TrueNAS iSCSI 块存储（`snap30d` / `snap7d`）以及内置 `agent-fs` 产物服务。

---

## 视觉资产

沿用 [blog/brand.md](../blog/brand.md) 定义的 **NieR / YoRHa × Catppuccin Mocha** 配色体系，为 Lead Agent 同时保留两套视觉方案（均保留官方 `lead.png` 的「六边形蜂巢 + 皇冠」识别符号，并统一融入薄荷绿 `#a6e3a1` 菱形核心）：

- **首选 · 机械中枢方案（主力）**：NieR Pod 风格非人六边形战术浮游核心（哑光深灰机甲装甲 + 烟熏玻璃目镜内薄荷绿菱形光学核心 + 机械三尖皇冠天线 + 两侧浮游稳定翼，深底版沿用与 `avatar.png` 同款的 YoRHa 同心圆轨道与菱形标线）。后续 10 个 Worker 池优先沿用此六边形机体模版扩展。
- **备选 · 人物插画方案**：与 [ryan-valor/avatar-illustrated.png](../ryan-valor/avatar-illustrated.png) 同画风的银发 YoRHa 指挥官形象（极简三尖皇冠发卡 + 薄荷绿指示灯耳麦 + 黑色高领制服 + 薄荷绿菱形领章 + 薰衣草紫六边形光环），保留作为拟人化扩展方案。

| 文件 | 规格 | 定位 | 说明 |
| --- | --- | --- | --- |
| `lead-mech-avatar.png` | `1024 × 1024` PNG | **首选** | 机械版 · 深色背景头像（Catppuccin Mocha 深底 + YoRHa 轨道与菱形标线） |
| `lead-mech-avatar-latte.png` | `1024 × 1024` PNG | **首选** | 机械版 · 浅色背景头像（Catppuccin Latte 浅底 + YoRHa 轨道与菱形标线，由 `lead-mech-transparent.png` 合成） |
| `lead-mech-transparent.png` | `1024 × 1024` RGBA PNG | **首选** | 机械版 · 透明底抠图，适配深浅背景，可直接嵌入 Dashboard UI |
| `lead-avatar.png` | `1024 × 1024` PNG | 备选 | 人物版 · 深色背景头像（Catppuccin Mocha 深底 + 薰衣草紫六边形光环） |
| `lead-transparent.png` | `1024 × 1024` RGBA PNG | 备选 | 人物版 · 透明底抠图，适配深浅背景，可直接嵌入 Dashboard UI |
| `lead.png` | `560 × 560` PNG | 参考 | `agent-swarm` 上游官方原版 Lead 图标（保留备份参考） |
