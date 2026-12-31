# Unit 2C — Cluster

Homelab Kubernetes 集群基础设施（`home-ops`）设定与资产记录。

---

## 基础档案

- **名称**：`Cluster`（仓库：`home-ops`）
- **Unit 代号**：`2C`（Code `2`, Type **C**luster）
- **所属编队**：`1S 0L 2C 2D` → **`One soul to see today`**（「一缕灵魂，见证今日」），详见 [Unit 编队代号体系](../README.md)
- **对应仓库**：`home-ops`（Flux GitOps 驱动的 Talos Linux Kubernetes 集群）

---

## 命名与代号释义

- **`2C`**：Code `2`，Type **C**luster（兼指承载所有自建服务与 [Unit 1S（Agent Swarm）](../agent-swarm/README.md) 的核心集群底座）。
- 在编队连读 **`1S 0L 2C 2D`** 中承担 **`to see`**——作为观测、运行与承载一切数字领地的基座。

---

## 集群概览

- **宿主机与节点**：单台 Proxmox VE 9.2 宿主机（Intel CC150 / 62.6 GiB RAM）托管三节点 Talos Linux 控制面/工作节点（`cp-0`、`cp-1`、`cp-2`，其中 `cp-1` 直通 NVIDIA Tesla P4）。
- **网络与边缘**：Cilium CNI（替代 kube-proxy）+ Envoy Gateway（`edge`）+ Cloudflare Tunnel + Tailscale tailnet + VoidAuth（OIDC 与 ProxyAuth 门禁）。
- **存储与数据**：TrueNAS SCALE VM（`nova` ZFS 存储池 + `truenas-csi` NFS / iSCSI 分级快照策略）+ CloudNativePG（Postgres）。
- **GitOps 与自动化**：Flux Operator（Infra Pivot、App Registry、Hardlink Substrate 三大 ResourceSet）+ 后量子 age SOPS 加密 + Terraform + Renovate 校验与自动合并。
- **可观测性**：Vector + VictoriaMetrics 统一收集日志与指标。

---

## 视觉资产

沿用 [blog/brand.md](../blog/brand.md) 定义的 **NieR / YoRHa × Catppuccin Mocha / Latte** 双主题配色体系（顶部微标为 `UNIT 2C`，底部标识为 `CLUSTER`）。

| 文件 | 规格 | 说明 |
| --- | --- | --- |
| `avatar.png` | `1024 × 1024` PNG | Unit 2C（Cluster）专属 `2C` 徽章头像（Mocha 深色底，适配圆形与方形裁切，由 `avatar.svg` 渲染） |
| `avatar.svg` | `1024 × 1024` SVG | `avatar.png` 矢量源文件（顶部微标 `UNIT 2C`、纯矢量 `2C` 几何标识与薄荷绿菱形核心）；修改后执行 `rsvg-convert -w 1024 -h 1024 avatar.svg -o avatar.png` 重新导出 |
| `avatar-latte.png` | `1024 × 1024` PNG | Unit 2C（Cluster）专属 `2C` 徽章头像（Catppuccin Latte 浅色底，适配浅色主题页面，由 `avatar-latte.svg` 渲染） |
| `avatar-latte.svg` | `1024 × 1024` SVG | `avatar-latte.png` 矢量源文件；修改后执行 `rsvg-convert -w 1024 -h 1024 avatar-latte.svg -o avatar-latte.png` 重新导出 |
