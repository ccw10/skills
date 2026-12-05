# Skills

收集各种实用的通用 Skill，方便复用。

## 目录结构

```
skills/
├── README.md
└── code/
    └── add-logs/          # 添加日志 Skill
        └── SKILL.md
```

## 可用 Skills

### add-logs

为代码添加结构化日志，统一日志格式，便于追踪方法调用和调试。

**功能特点：**
- 自动检测项目现有日志框架（Log4j、SLF4J、Python logging 等）
- 统一日志格式：`【文件名】[方法名]{msg:消息}{param:参数}{result:返回值}{error:错误信息}`
- 在关键位置添加日志：方法开始/结束、调用前后、异常处
- 保持与项目现有代码风格一致

**使用场景：**
- 为代码添加日志
- 追踪方法调用
- 调试代码

**详情：** [`code/add-logs/SKILL.md`](code/add-logs/SKILL.md)

## 添加新 Skill

在 `code/` 目录下创建新 Skill 目录，并编写 `SKILL.md` 文件。
