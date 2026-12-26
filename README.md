# 推文帖子创作智能体 (agent-short-post-creator)

> **专职负责 X (Twitter) 单贴/Thread、微信朋友圈、即刻、微头条等短贴型轻量动态创作的标准化智能体。**  
> 本智能体由原 `agent-image-text-note-creator` 按平台生态差异独立拆出；当前处于 **`🚧 框架已立、独立 3.6 规范待沉淀`** 阶段。  
> 注：**长文发布后顺手产出的微信群推荐配文**仍由 `agent-image-text-note-creator`（`knowledge/09`）负责。

## 目录结构

```text
agent-short-post-creator/
├── AGENT.md                                         # ★智能体定义总纲（元信息、边界、红线、工作流、System Prompt）
├── README.md                                        # 本说明手册
├── configs/
│   └── default_template.json                        # 运行路径、成熟度标记与挂载技能配置
└── knowledge/
    ├── 01_短贴型图文笔记创作框架与边界.md             # 图文三分类定位与跨智能体边界说明
    └── 02_多平台短贴轻量写作参考与缺口.md             # X / 朋友圈 / 即刻轻量参考与待补 3.6 清单
```

## 目录分工

- **草稿工作区（统一扁平）**：`E:\BaiduSyncdisk\WorkSpace\社交媒体\草稿箱\<选题名称>\`
- **发布归档库**：`E:\BaiduSyncdisk\WorkSpace\社交媒体\图文笔记\社媒动态\<选题名称>\`
