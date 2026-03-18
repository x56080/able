# Able - 系统架构设计

## 一、架构核心理念

Able 是一个 **Agent 编排管理平台**（Agent of Agents），不从头造轮子，而是：
- **数字员工** = 基于 OpenClaude（或同类 Agent）的实例，每个实例通过 Skill 机制持续扩展能力
- **能力助手** = Claude Code / Codex / Gemini CLI 等外部 Agent，被数字员工调用来执行编码、工具开发、Skill 开发等具体任务
- **Able 平台** = 负责角色管理、记忆、知识库、渠道接入、环境克隆、协作调度、Skill 管理，以及对所有 Agent 的编排集成
- **自我进化** = 能力助手可以帮助 Able 自身开发新 Skill、安装新 Agent、扩展整体能力

---

## 二、架构总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                        接入层 (Channel Layer)                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐  │
│  │  Email   │ │   IM    │ │  Phone  │ │   Web   │ │  Open API   │  │
│  │ Adapter  │ │ Adapter │ │ Adapter │ │ Adapter │ │   Adapter   │  │
│  └────┬─────┘ └────┬────┘ └────┬────┘ └────┬────┘ └──────┬──────┘  │
│       └─────────┬──┴──────────┬┴───────────┬┘            │         │
│                 ▼             ▼             ▼             ▼         │
│          ┌──────────────────────────────────────────────────┐       │
│          │         统一消息总线 (Unified Message Bus)         │       │
│          └──────────────────────┬───────────────────────────┘       │
└─────────────────────────────────┼───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      多模态处理层 (Multimodal Layer)                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │   Text   │ │  Image   │ │  Audio   │ │  Video   │ │   File   │ │
│  │Processor │ │Processor │ │Processor │ │Processor │ │Processor │ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 Able 核心平台层 (Core Platform)                      │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │              Agent 编排引擎 (Agent Orchestrator)                │  │
│  │  ┌─────────────┐ ┌──────────────┐ ┌────────────────────────┐ │  │
│  │  │  任务规划器   │ │   工作流引擎  │ │     协作调度器          │ │  │
│  │  │Task Planner │ │Workflow Eng. │ │Collaboration Scheduler│ │  │
│  │  └─────────────┘ └──────────────┘ └────────────────────────┘ │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌───────────┐ │
│  │   角色引擎    │ │   权限引擎    │ │   审批引擎    │ │ Skill 管理│ │
│  │ Role Engine  │ │Perm. Engine  │ │Approval Eng. │ │ Skill Mgr │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └───────────┘ │
│                                                                     │
│  ┌──────────────────────────────┐ ┌─────────────────────────────┐  │
│  │    主动行为引擎               │ │    文档与输出物管理           │  │
│  │    Proactive Engine          │ │    Document Manager          │  │
│  └──────────────────────────────┘ └─────────────────────────────┘  │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  数字员工层 (Digital Employee Layer)                  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  数字员工实例 (基于 OpenClaude / 同类 Agent 实例)               │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │  Agent Runtime (OpenClaude Instance)                    │  │  │
│  │  │  ├── 角色配置 (职责/要求/工作流程/技能)                   │  │  │
│  │  │  ├── Skill 插槽 (可扩展的能力模块)                       │  │  │
│  │  │  ├── 长期记忆接口 (对接 Able 记忆层)                     │  │  │
│  │  │  └── 知识库接口 (对接 Able RAG 层)                       │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  能力助手 (Capability Assistants) — 被数字员工调用               │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ │  │
│  │  │Claude Code │ │   Codex    │ │ Gemini CLI │ │  其他Agent  │ │  │
│  │  │(编码/开发)  │ │(编码/分析)  │ │(编码/推理)  │ │ (可扩展)   │ │  │
│  │  └────────────┘ └────────────┘ └────────────┘ └────────────┘ │  │
│  │  职责: 编码、工具开发、Skill开发、环境搭建脚本、安装Agent等     │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      知识与记忆层 (Knowledge & Memory)                │
│                                                                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐    │
│  │   知识库      │ │   长期记忆    │ │     经验库               │    │
│  │Knowledge Base│ │ Long-term    │ │  Experience Store        │    │
│  │  (RAG)       │ │   Memory     │ │                          │    │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘    │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │              记忆管理器 (Memory Manager)                       │   │
│  │  记忆加强 · 记忆重塑 · 关联检索 · 遗忘机制 · 记忆巩固          │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    工具与环境层 (Tool & Environment)                  │
│                                                                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐    │
│  │   工具集      │ │  环境克隆引擎 │ │    脚本生成器             │    │
│  │  Tool Kit    │ │  Env Cloner  │ │  Script Generator        │    │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘    │
│                                                                     │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────────────┐    │
│  │  验证执行器   │ │  产品环境模板 │ │    Skill 开发框架         │    │
│  │  Validator   │ │  Env Template│ │  Skill Dev Framework     │    │
│  └──────────────┘ └──────────────┘ └──────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                      基础设施层 (Infrastructure)                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │PostgreSQL│ │  Redis   │ │Vector DB │ │  MinIO   │ │ MQ/Kafka │ │
│  │(主数据库) │ │ (缓存)   │ │(向量检索) │ │(文件存储) │ │(消息队列) │ │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 三、核心模块详细设计

### 3.1 接入层 (Channel Layer)

统一抽象所有交互渠道，所有渠道平等接入，无优先级之分。

```python
# 渠道适配器抽象接口
class ChannelAdapter(ABC):
    async def receive_message(self) -> UnifiedMessage: ...
    async def send_message(self, message: UnifiedMessage) -> None: ...
    async def send_file(self, file: FileAttachment) -> None: ...
    async def send_script(self, script: Script) -> None: ...
```

| 渠道 | 协议/SDK | 支持的消息类型 |
|------|---------|-------------|
| Email | IMAP/SMTP | 文本、附件、HTML |
| 企业微信 | WeWork SDK | 文本、图片、文件、语音、视频 |
| 钉钉 | DingTalk SDK | 文本、图片、文件、语音 |
| Slack | Slack API | 文本、文件、富文本 |
| 电话 | VoIP/ASR/TTS | 语音（实时转写） |
| Web | WebSocket/REST | 全类型 |
| Open API | REST/gRPC | 结构化数据 |

**统一消息格式 (UnifiedMessage)**：
```python
class UnifiedMessage:
    id: str                    # 消息唯一ID
    channel: ChannelType       # 来源渠道
    sender: ContactInfo        # 发送者信息
    conversation_id: str       # 会话ID（跨渠道统一）
    content: MessageContent    # 消息内容（多模态）
    attachments: list[Attachment]  # 附件
    timestamp: datetime
    metadata: dict             # 渠道特定元数据
```

### 3.2 多模态处理层 (Multimodal Layer)

将不同模态的输入转换为统一的内部表示，供核心引擎处理。

| 处理器 | 输入 | 输出 | 技术方案 |
|--------|------|------|---------|
| TextProcessor | 自然语言文本 | 结构化意图+实体 | LLM |
| ImageProcessor | 图片/截图 | 图片描述+结构化数据 | 多模态 LLM (GPT-4V/Qwen-VL) |
| AudioProcessor | 语音/电话录音 | 文本转写 | Whisper/ASR |
| VideoProcessor | 视频文件 | 关键帧+描述 | 多模态 LLM |
| FileProcessor | 文档/日志/配置 | 结构化内容 | 文档解析+LLM |

### 3.3 核心引擎层 (Core Engine)

#### 3.3.1 Agent 编排引擎 (Orchestrator)

核心调度中心，负责任务的分解、分配、执行和监控。

```
接收消息 → 意图识别 → 任务规划 → 角色匹配 → 工作流编排 → 执行监控 → 结果交付
```

**任务规划器 (Task Planner)**：
- 将用户需求分解为可执行的子任务树
- 识别任务间的依赖关系
- 评估每个子任务的复杂度和所需能力
- 动态调整计划（当子任务失败或有新信息时）

**工作流引擎 (Workflow Engine)**：
- 支持预定义工作流模板（如故障排查流程、变更管理流程）
- 支持动态生成工作流（LLM 根据任务自动规划步骤）
- 支持条件分支、循环、并行、等待人工介入等节点
- 支持企业自定义业务流程的导入和执行

**协作调度器 (Collaboration Scheduler)**：
```
协作模式:
├── 自动协作: 基于角色职责自动流转
├── 流程协作: 基于企业流程定义自动流转
├── 人工干预: 人类主动调整任务分配
└── 主动求援: 数字人识别到能力不足时主动请求支援
    └── 需人工授权后生效
```

**错误处理与升级策略**（多策略组合）：
```
数字员工遇到无法解决的问题:
1. 自我评估 → 识别当前能力边界
2. 尝试求助 → 向其他角色请求协助（需授权）
3. 若仍无法解决 → 自动升级到人工
   ├── 附上已分析的上下文
   ├── 附上已尝试的方案和失败原因
   └── 坦诚告知客户已转交处理
4. 记录学习 → 将失败经验记录为学习材料
   └── 用于后续 Skill 开发和知识库补充
```

#### 3.3.2 角色引擎 (Role Engine)

**角色完整定义模型**（像定义真人岗位一样定义数字员工）：

```python
class Role:
    id: str
    name: str                          # 角色名称

    # --- 岗位说明书 ---
    responsibilities: str              # 职责描述（做什么）
    requirements: str                  # 工作要求（怎么做的约束和标准）
    work_processes: list[WorkProcess]  # 工作流程（按什么步骤做）
    skills: list[Skill]                # 技能集（会什么）

    # --- 资源绑定 ---
    product_bindings: list[Product]    # 绑定的产品
    tools: list[Tool]                  # 可用工具集
    knowledge_bases: list[KnowledgeBase]  # 知识库（自有+共享）
    shared_resources: list[SharedResource]  # 从其他角色共享的知识/技能

    # --- 组织与权限 ---
    permissions: PermissionSet         # 权限集
    org_position: OrgPosition          # 组织架构位置

    # --- 主动行为 ---
    proactive_plans: list[ProactivePlan]  # 主动工作计划（巡检、报告等）
    event_subscriptions: list[EventSub]   # 事件订阅（触发主动行为）

    # --- 内部配置 ---
    system_prompt: str                 # 角色系统提示词
    workflow_templates: list[Workflow]  # 工作流模板
```

**角色定义示例（技术支撑工程师）**：
```yaml
name: 产品技术支持工程师
responsibilities: |
  负责处理前方客户的咨询、售前以及售后等各种问题，
  及时响应并提供经验证的解决方案和操作手册。
  自动确保客户环境的运行稳定和正确性，
  定期向客户提供检测脚本确保对客户环境进行体检，
  并给出相应的检测报告和风险处置措施。
requirements: |
  需要确保基于客户环境进行相应的验证后，再回复。
  提供给客户的脚本和操作手册不能对环境造成数据丢失、
  系统不稳定等风险，对涉及的风险项必须明确列出。
work_processes:
  - 通过 IM、电话、邮件监听客户反馈
  - 通过知识库进行相关技能查询
  - 根据客户环境进行环境搭建
  - 根据环境生成分析或操作手册，并在环境中验证
  - 如需客户提供信息，生成相应脚本或手册让客户执行并反馈
  - 分析和处理问题时，根据需要及时向其它角色求助
  - 分析和处理问题时，及时申请相应技能、经验库、权限等
  - 制定对客户定期的环境确保计划（如巡检）
  - 定期向客户主动推送产品相关风险
  - 定期总结客户项目工作报告
proactive_plans:
  - type: scheduled   # 数字人自主规划的定期任务
    name: 客户环境巡检
    description: 生成巡检脚本交由客户执行，分析结果并出具报告
  - type: scheduled
    name: 客户项目工作报告
    description: 定期总结客户项目的工作情况
  - type: event_driven  # 事件驱动的主动行为
    trigger: product_vulnerability_published
    action: 评估影响范围并主动推送风险通知给相关客户
```

**角色模板体系**：
```
预置模板:
├── 产品技术支持工程师 (Technical Support)
├── 产品研发工程师 (Product Developer)
├── 产品销售人员 (Sales)
├── 运维工程师 (Operations Engineer)
├── 测试工程师 (QA Engineer)
├── 项目经理 (Project Manager)
├── 产品经理 (Product Manager)
├── DBA (Database Administrator)
├── 架构师 (Architect)
└── 自定义角色 (Custom Role)
```

#### 3.3.2.1 知识与技能共享机制 (Knowledge Sharing)

组织内的知识和技能可以跨角色共享，就像真人员工之间的能力互通。

```python
class SharedResource:
    resource_type: str      # "knowledge_base" | "skill" | "experience" | "tool"
    resource_id: str        # 资源 ID
    source_role: str        # 来源角色
    access_level: str       # "read" | "read_write" | "full"
    conditions: list[str]   # 共享条件

class SharingTemplate(Enum):
    """内置共享模板"""
    PRODUCT_TEAM = "product_team"     # 产品团队共享：同产品所有角色共享产品知识
    ORG_WIDE = "org_wide"             # 组织全局共享：公共知识对所有角色开放
    SKILL_CHAIN = "skill_chain"       # 技能链共享：研发→技术支持→运维的技能传递
    PEER_SHARE = "peer_share"         # 同级共享：相同角色类型间的经验共享
    CUSTOM = "custom"                 # 自定义共享规则
```

**共享逻辑**：
- 任何粒度（知识库/技能/经验/工具）都可以灵活共享
- 内置常用共享模板，快速配置
- 由管理员或角色自身决定共享范围和权限
- 示例：研发人员构建的调试技能 → 共享给技术支持人员使用

#### 3.3.2.2 主动行为引擎 (Proactive Engine)

数字人像真人一样具备自主规划和主动行为能力。

```
触发方式:
├── 自主规划 (Self-Planning)
│   ├── 数字人根据职责自主制定工作计划
│   ├── 自主决定巡检频率、报告周期等
│   └── 根据工作负荷动态调整计划
└── 事件驱动 (Event-Driven)
    ├── 产品漏洞/更新发布 → 主动评估并推送风险
    ├── 客户环境异常指标 → 主动发起排查
    ├── 工单超时未关闭 → 主动跟进
    └── 新知识入库 → 主动学习和关联
```

```python
class ProactiveEngine:
    """主动行为引擎"""
    async def plan_work(self, role: Role) -> list[PlannedTask]:
        """数字人自主规划工作计划"""
        # 基于职责、当前任务、客户情况等自主规划
        ...

    async def handle_event(self, event: Event, role: Role) -> Action:
        """事件驱动的主动响应"""
        ...

    async def self_assess(self, role: Role) -> Assessment:
        """自我评估：是否需要学习新技能、申请新权限等"""
        ...
```

#### 3.3.3 权限引擎 (Permission Engine)

拟人化权限模型：

```python
class Permission:
    id: str
    name: str
    scope: PermissionScope       # 权限范围
    granted_by: GrantSource      # 授权来源
    grant_type: GrantType        # 授权类型
    expires_at: datetime | None  # 过期时间（None=永久）
    conditions: list[Condition]  # 附加条件

class GrantType(Enum):
    ORG_STRUCTURE = "org_structure"    # 组织架构授权
    INDIVIDUAL = "individual"          # 个人单独授权
    TEMPORARY = "temporary"            # 临时授权（带时效）
    AUTO_REQUEST = "auto_request"      # 自动申请获得

class PermissionCheck:
    """权限检查流程"""
    # 1. 检查组织架构授权
    # 2. 检查个人单独授权
    # 3. 检查临时授权（是否在有效期内）
    # 4. 若无权限 → 自动发起权限申请
    # 5. 等待审批 / 向上级角色咨询
```

#### 3.3.4 LLM 智能路由 (Model Router)

```python
class ModelRouter:
    """根据任务类型和需求自动选择最合适的模型"""

    def route(self, task: Task) -> LLMProvider:
        # 评估因素:
        # - 任务类型（推理/生成/代码/多模态）
        # - 所需精度
        # - 延迟要求
        # - 成本预算
        # - 数据敏感性（是否需要本地模型）
        # - 上下文长度需求
        ...

class LLMProvider(ABC):
    """统一的 LLM 接口抽象"""
    async def complete(self, messages: list, tools: list = None) -> Response: ...
    async def stream(self, messages: list) -> AsyncIterator[str]: ...
    async def embed(self, text: str) -> list[float]: ...
```

### 3.4 知识与记忆层 (Knowledge & Memory)

#### 3.4.1 知识库 (Knowledge Base - RAG)

```
知识库结构:
├── 产品知识库 (Product KB)
│   ├── 产品文档
│   ├── 安装部署指南
│   ├── 配置手册
│   ├── 故障排查手册
│   └── 最佳实践
├── 角色知识库 (Role KB)
│   ├── 角色专属知识
│   └── SOP 标准操作流程
├── 企业知识库 (Enterprise KB)
│   ├── 企业流程文档
│   ├── 组织架构
│   └── 规章制度
└── 公共知识库 (Public KB)
    ├── 通用技术知识
    └── 行业标准
```

**RAG 管线**：
```
文档摄入 → 分块(Chunking) → 向量化(Embedding) → 索引存储
                                                      ↓
查询 → 意图增强 → 向量检索 → 重排序(Reranking) → 上下文注入 → LLM 生成
```

#### 3.4.2 长期记忆系统 (Long-term Memory)

**类人记忆机制**：

```
记忆类型:
├── 工作记忆 (Working Memory)
│   └── 当前任务的临时上下文（会话级）
├── 情景记忆 (Episodic Memory)
│   └── 具体的任务经历和交互历史
├── 语义记忆 (Semantic Memory)
│   └── 提炼的知识和规律（从经验中抽象）
└── 程序记忆 (Procedural Memory)
    └── 学会的操作流程和技巧
```

**记忆管理机制**：
- **记忆加强**：频繁使用或被验证正确的记忆，提升其检索权重
- **记忆重塑**：根据新信息更新和修正已有记忆
- **关联检索**：基于语义相似度和时间相关性进行关联
- **记忆巩固**：定期将短期经验整合为长期知识
- **遗忘机制**：降低过时或低价值记忆的权重（不删除，降低优先级）

### 3.5 工具与环境层 (Tool & Environment)

#### 3.5.1 环境克隆引擎 (Environment Cloner)

```
环境克隆流程:
1. 收集客户环境信息
   ├── 生成信息收集脚本
   ├── 交由客户执行
   └── 接收反馈的环境信息
2. 匹配产品环境模板
   ├── 产品类型 + 版本
   ├── 部署架构（单机/集群/分布式）
   └── 操作系统和硬件规格
3. 生成环境配置
   ├── IaC 配置文件（Terraform/Ansible/Docker Compose）
   └── 参数定制（基于客户实际参数）
4. 搭建仿真环境
   ├── 创建基础设施（容器/VM/云实例）
   ├── 安装部署产品
   └── 导入模拟数据
5. 验证环境就绪
   └── 健康检查 + 功能验证
```

**产品环境模板**：
```python
class ProductEnvironmentTemplate:
    product: str                    # 产品名称
    version_range: str              # 支持的版本范围
    architectures: list[str]        # 支持的部署架构
    os_requirements: list[str]      # 操作系统要求
    resource_requirements: Resources  # 资源需求
    setup_playbook: str             # 搭建脚本/Playbook
    health_check: str               # 健康检查脚本
    teardown_playbook: str          # 清理脚本
    env_manual: str                 # 环境操作手册
```

#### 3.5.2 验证执行器 (Validator)

```
验证流程:
1. 准备验证 → 在仿真环境中准备测试条件
2. 执行验证 → 运行脚本/配置/变更操作
3. 结果检查 → 对比预期结果与实际结果
4. 回归测试 → 检查是否影响现有功能
5. 生成报告 → 输出详细验证报告
6. 环境清理 → 销毁或重置仿真环境
```

### 3.6 数字员工层 (Digital Employee Layer)

#### 3.6.1 数字员工实例 (Agent Runtime)

每个数字员工是一个 **OpenClaude（或同类 Agent）实例**，由 Able 平台管理其生命周期和配置。

```python
class DigitalEmployeeInstance:
    id: str
    name: str
    role: Role                          # 绑定的角色定义
    customer_org: CustomerOrg           # 一对一专属客户组织
    agent_runtime: AgentRuntime         # 底层 Agent 实例 (OpenClaude)
    skills: list[Skill]                 # 已安装的 Skill 列表
    capability_assistants: list[Assistant]  # 可调用的能力助手
    memory_interface: MemoryInterface   # 对接 Able 记忆层
    knowledge_interface: KnowledgeInterface  # 对接 Able RAG 层
    status: EmployeeStatus              # running / paused / error

class AgentRuntime:
    """底层 Agent 实例的抽象"""
    type: str                  # "openclaude" | "custom" | ...
    instance_id: str           # 实例 ID
    config: dict               # 实例配置
    system_prompt: str         # 由角色定义动态生成
    tools: list[Tool]          # 可用工具（含 Skill 注册的工具）
```

**数字员工与 Able 平台的关系**：
```
Able 平台 (管理和编排)
├── 提供角色定义 → 注入到 Agent Runtime 的 system_prompt
├── 提供知识库 → 作为 Agent 的 RAG 工具
├── 提供长期记忆 → 作为 Agent 的记忆检索/存储工具
├── 提供 Skill → 注册为 Agent 的可调用工具
├── 提供渠道消息 → 转发给 Agent 处理
├── 监控推理过程 → 实时记录 Agent 的思考和决策链路
└── 管理生命周期 → 创建/暂停/恢复/销毁实例
```

#### 3.6.2 能力助手 (Capability Assistants)

能力助手是被数字员工调用的外部 Agent，负责执行具体的专业任务。
通过 **CLI 方式调用**（如 `claude code` 命令行），简单直接。

```python
class CapabilityAssistant:
    id: str
    name: str                    # "claude_code" | "codex" | "gemini_cli" | ...
    type: AssistantType          # coding | analysis | search | ...
    cli_command: str             # CLI 调用命令（如 "claude", "codex"）
    cli_args_template: str       # 命令行参数模板
    capabilities: list[str]      # 支持的能力列表
    cost_model: CostModel        # 成本模型

class AssistantType(Enum):
    CODING = "coding"            # 编码类: Claude Code, Codex, Gemini CLI
    ANALYSIS = "analysis"        # 分析类: 数据分析、日志分析
    SEARCH = "search"            # 搜索类: 知识搜索、网络搜索
    DEVOPS = "devops"            # 运维类: 环境搭建、部署
    CUSTOM = "custom"            # 自定义
```

**能力助手的职责**：
- **编码/开发**：编写脚本、配置文件、操作手册中的代码部分
- **工具开发**：为数字员工开发新工具
- **Skill 开发**：开发新的 Skill 模块，扩展数字员工能力
- **环境搭建**：生成环境搭建脚本（Ansible/Terraform/Docker Compose）
- **Agent 安装**：安装和配置新的外部 Agent
- **自我进化**：帮助 Able 平台自身开发新功能

#### 3.6.3 Skill 系统 (Skill System)

Skill 是数字员工的可扩展能力模块，类似于人的"专业技能"。

```python
class Skill:
    id: str
    name: str                    # 技能名称
    description: str             # 技能描述
    version: str                 # 版本号
    category: str                # 分类 (troubleshooting/deployment/analysis/...)
    tools: list[Tool]            # 该 Skill 提供的工具
    prompts: list[PromptTemplate]  # 该 Skill 的专用 Prompt
    knowledge_refs: list[str]    # 关联的知识库引用
    dependencies: list[str]      # 依赖的其他 Skill
    developed_by: str            # 开发者 (human / capability_assistant)
    shared: bool                 # 是否在组织内共享
```

**Skill 生命周期**：
```
开发 → 测试 → 发布 → 安装 → 使用 → 更新/废弃
  ↑                                      │
  └── 能力助手可自动开发新 Skill ──────────┘
```

**Skill 开发方式**：
- **人工开发**：开发者手动编写 Skill 定义和工具代码
- **AI 辅助开发**：能力助手（Claude Code / Codex）根据需求自动开发 Skill
- **经验提炼**：从数字员工的历史任务中自动提炼出可复用的 Skill
- **Skill 市场**：预置和社区贡献的 Skill 可直接安装使用

---

## 四、数据模型

### 4.1 组织层级模型

根据部署模式不同，层级结构有所差异：

**私有化部署**（如巨杉自己部署）：
```
产品 (Product: SequoiaDB)
└── 客户组织 (CustomerOrg: 长沙银行)
    └── 服务团队 (ServiceTeam: 虚拟巨杉公司)
        └── 数字员工实例 (DigitalEmployee: SequoiaDB技术支持-长沙银行专属)
            ├── 绑定客户联系人 (email: xxx@bank.com, IM: 微信xxx)
            └── 客户环境信息 (Environment)
```

**SaaS 部署**（如 MongoDB 公共服务）：
```
平台 (Platform: Able)
└── 租户 (Tenant: 某企业)
    └── 产品 (Product: MongoDB)
        └── 客户组织 (CustomerOrg)
            └── 服务团队 (ServiceTeam)
                └── 数字员工实例 (DigitalEmployee)
```

**关键设计原则**：
- 每个数字员工实例**一对一专属**服务一个客户组织（数据隔离）
- 客户联系人可在组织级别或角色级别设定（email/IM/电话等）
- 数字员工**7x24 持续工作**，始终在线响应
- 身份展示方式（数字员工/真人身份）**由企业自行配置**
- 思考过程和决策链路**完全透明**，管理员可实时查看

### 4.2 核心实体关系

```
Platform (平台，SaaS模式)
└── Tenant (租户，私有化部署时省略)
    ├── Product (产品)
    │   ├── KnowledgeBase (产品知识库)
    │   └── EnvironmentTemplate (环境模板)
    ├── CustomerOrg (客户组织)
    │   ├── CustomerContact (客户联系人: email/IM/phone)
    │   ├── CustomerEnvironment (客户环境信息)
    │   └── ServiceTeam (服务团队)
    │       └── DigitalEmployee (数字员工实例, 一对一专属客户)
    │           ├── Role (角色定义)
    │           ├── Permission (权限集)
    │           ├── Memory (长期记忆)
    │           ├── Experience (经验库)
    │           ├── ProactivePlan (主动工作计划)
    │           └── SharedResource (共享的知识/技能)
    ├── Organization (内部组织架构)
    │   ├── Department (部门)
    │   └── Position (职位/层级)
    ├── Task (任务)
    │   ├── SubTask (子任务)
    │   ├── Workflow (工作流)
    │   ├── Verification (验证记录)
    │   └── Deliverable (输出物/交付物)
    ├── Document (文档管理)
    │   ├── Solution (解决方案)
    │   ├── OperationManual (操作手册)
    │   ├── InspectionReport (巡检报告)
    │   ├── WorkReport (工作报告)
    │   └── DeliveryRecord (发送记录)
    ├── SharingRule (共享规则)
    └── AuditLog (审计日志)
```

### 4.3 管理平台用户角色

管理后台支持多角色用户访问：

| 角色 | 职责 | 可见范围 |
|------|------|---------|
| 平台管理员 | 系统配置、租户管理、基础设施 | 全部 |
| 业务管理员 | 产品管理、客户组织管理、角色配置 | 所辖产品/客户 |
| 知识管理员 | 知识库维护、文档管理、共享配置 | 所辖知识库 |
| 监督员 | 查看数字员工工作过程、审核输出 | 所辖数字员工的完整推理链路 |
| 审批员 | 权限审批、关键操作审批 | 审批相关内容 |

### 4.4 存储策略

| 数据类型 | 存储方案 | 说明 |
|---------|---------|------|
| 业务数据 | PostgreSQL | 角色、权限、组织架构、任务等结构化数据 |
| 向量数据 | Milvus/Qdrant/pgvector | 知识库向量、记忆向量 |
| 会话缓存 | Redis | 工作记忆、会话上下文、临时数据 |
| 文件/附件 | MinIO/S3 | 文档、脚本、验证报告等文件 |
| 消息队列 | RabbitMQ/Kafka | 渠道消息、任务队列、事件通知 |
| 审计日志 | PostgreSQL + ElasticSearch | 操作日志、决策追溯 |

---

## 五、技术栈选型

| 层级 | 技术选型 | 说明 |
|------|---------|------|
| **开发语言** | Python 3.12+ | AI 生态最丰富，Agent 框架成熟 |
| **Web 框架** | FastAPI | 高性能异步框架，OpenAPI 支持 |
| **数字员工运行时** | OpenClaude / 同类 Agent | 数字员工底层 Agent 实例 |
| **能力助手** | Claude Code / Codex / Gemini CLI | 编码、Skill 开发、工具开发 |
| **Agent 编排** | LangGraph | 多 Agent 编排、工作流、状态管理 |
| **LLM 抽象** | LiteLLM | 统一 100+ LLM API 的调用接口 |
| **RAG 框架** | LlamaIndex | 知识库构建、检索增强生成 |
| **向量数据库** | Milvus / pgvector | 向量检索，知识和记忆的语义搜索 |
| **关系数据库** | PostgreSQL | 核心业务数据存储 |
| **缓存** | Redis | 会话缓存、工作记忆、分布式锁 |
| **消息队列** | RabbitMQ | 异步消息、任务队列 |
| **对象存储** | MinIO | 文件、文档、附件存储 |
| **容器化** | Docker + K8s | 环境克隆、服务部署 |
| **IaC** | Ansible + Terraform | 仿真环境的自动化搭建 |
| **前端管理** | React + TypeScript | 管理平台前端 |
| **监控** | Prometheus + Grafana | 系统监控、性能指标 |
| **日志** | ELK Stack | 日志收集、分析、审计 |

---

## 六、部署架构

### 6.1 私有化部署

```
客户私有环境
├── K8s Cluster
│   ├── Able Core Services (核心服务)
│   ├── Able Worker Pods (任务执行)
│   ├── PostgreSQL (数据库)
│   ├── Redis (缓存)
│   ├── Milvus (向量库)
│   ├── MinIO (对象存储)
│   └── RabbitMQ (消息队列)
├── 仿真环境资源池
│   └── 动态创建/销毁的仿真环境 (Docker/VM)
└── LLM 接入
    ├── 私有部署模型 (vLLM/Ollama)
    └── 外部 API (可选)
```

### 6.2 SaaS 部署

```
云环境 (多租户)
├── K8s Cluster (共享基础设施)
│   ├── API Gateway (租户路由)
│   ├── Able Core Services (核心服务，多实例)
│   ├── Able Worker Pods (任务执行，按租户隔离)
│   └── 基础中间件 (共享)
├── 数据隔离
│   ├── PostgreSQL (Schema 级/数据库级隔离)
│   ├── Milvus (Collection 级隔离)
│   └── MinIO (Bucket 级隔离)
├── 仿真环境资源池
│   └── 按租户配额动态分配
└── LLM 接入
    └── 多模型 API Pool
```

---

## 七、安全架构

### 7.1 认证与授权
- **租户隔离**：数据、计算资源严格按租户隔离
- **身份认证**：JWT + OAuth2.0
- **RBAC + ABAC**：基于角色和属性的混合访问控制
- **API 安全**：Rate Limiting、API Key、签名验证

### 7.2 数据安全
- **传输加密**：TLS 1.3
- **存储加密**：AES-256 加密敏感数据
- **密钥管理**：HashiCorp Vault / 云 KMS
- **数据脱敏**：客户数据在日志和调试中自动脱敏

### 7.3 操作安全
- **审计日志**：所有操作记录完整审计日志
- **不触碰客户环境**：仅通过脚本间接获取信息
- **仿真隔离**：仿真环境与核心服务网络隔离
- **人工审批**：关键操作必须经人工审批
