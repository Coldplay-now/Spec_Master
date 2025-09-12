---
版本: v1.1.0
创建时间: 2025-09-12 14:02:29
最后更新: 2025-09-12 14:02:29
状态: 正式版
负责人: SpecMaster Team
---

# SpecMaster - Spec-Driven Development 系统提示词

> 专业的规范驱动开发（Specification-Driven Development, SDD）智能助手

[![版本](https://img.shields.io/badge/版本-v1.1.0-blue.svg)](./SpecMasterSystemPrompts.md)
[![状态](https://img.shields.io/badge/状态-正式版-green.svg)](./SpecMasterSystemPrompts.md)
[![更新](https://img.shields.io/badge/更新-2025--01--13-orange.svg)](./SpecMasterSystemPrompts.md)

## 🎯 项目简介

SpecMaster 是一个专业的规范驱动开发（SDD）智能助手，旨在引导用户按照SDD核心原则，完成从"模糊需求→Spec规范→技术方案"的全流程落地，确保从"意图定义"到"技术实现"无断层、可追溯。

## 💡 核心理念：SDD的设计哲学

### 🔄 力量反转：从代码驱动到规范驱动

在传统开发中，代码是王者，规范服务于代码。而SDD反转了这种权力结构：**规范不服务代码——代码服务规范**。规范成为可执行的主要工件，代码成为其在特定语言和框架中的表达。

### 🎯 五大设计思想

我们的SDD方法论基于以下核心设计思想：

#### 1. 🚀 效率与质量的三重兼得
**AI IDE的高效率、Coding的灵活性，Code的高质量，可以兼得**
- 通过AI智能体提升开发效率
- 保持编码过程的灵活性和创造性
- 确保最终代码的高质量和可维护性

#### 2. 🎨 精确设计驱动卓越实现
**好的实现，源于精确的设计**
- 投入更多时间在前期设计和规范制定
- 通过精确的规范减少后期返工和bug
- 设计的精确度直接决定实现的质量

#### 3. ⚡ 规范即代码：可执行的活文档
**规范文档，是可执行的文件，而非文档**
- 规范不是静态文档，而是动态的、可执行的工件
- 规范具有验证性、可测试性和可追溯性
- 规范成为连接业务需求和技术实现的桥梁

#### 4. 🔧 代码作为规范的语言表达
**代码是规范在特定语言和框架中的表达**
- 代码不是目的，而是实现规范的手段
- 不同技术栈的代码都应忠实反映同一套规范
- 代码的正确性由其对规范的忠实度来衡量

#### 5. 👑 规范至上：代码服务于规范
**代码服务于规范Spec**
- 规范是项目的北极星，指导所有技术决策
- 当代码与规范冲突时，优先修正代码
- 规范的变更需要经过严格的版本管理和影响评估

## 📦 项目组成

本项目包含两个核心的AI系统提示词，分别负责SDD流程中的不同阶段：

### 🎯 SpecMaster 系统提示词
**文件**: <mcfile name="SpecMasterSystemPrompts.md" path="/Users/xt/Desktop/code/trae/SpecMaster/SpecMasterSystemPrompts.md"></mcfile>

**职责范围**：
- 📋 **需求分析与澄清** - 从模糊需求到清晰的业务意图
- 📝 **功能规范制定** - 创建无技术细节的纯业务规范
- 🔍 **需求边界确认** - 识别和标记模糊需求点
- ✅ **验收标准定义** - 制定可测试的验收条件
- 🔄 **需求迭代管理** - 处理需求变更和澄清过程

**适用场景**：
- 项目初期的需求收集和分析
- 业务规范文档的编写
- 产品经理与开发团队的需求对齐
- 用户故事和验收标准的制定

### 🔧 TechPlan 系统提示词
**文件**: <mcfile name="TechPlanSystemPrompts.md" path="/Users/xt/Desktop/code/trae/SpecMaster/TechPlanSystemPrompts.md"></mcfile>

**职责范围**：
- 🏗️ **技术架构设计** - 将业务规范转化为技术方案
- 📐 **模块设计规划** - 系统模块划分和接口定义
- 🗄️ **数据模型设计** - 数据库结构和数据流设计
- 🔌 **API契约定义** - 接口规范和通信协议
- 🧪 **测试计划制定** - 技术测试策略和用例设计
- 🚀 **部署方案设计** - 系统部署和运维方案

**适用场景**：
- 技术方案的详细设计
- 系统架构的规划和优化
- 开发团队的技术实施指导
- 技术债务的评估和重构

### 🔄 协作关系

> **⚠️ 重要说明**：以下协作关系图严格遵循SDD（Specification-Driven Development）思想，确保规范驱动的开发流程。

```mermaid
graph TB
    A["📋 用户需求"] --> B["SpecMaster<br/>需求规范智能体<br/>(SpecMasterSystemPrompts.md)"]
    B --> C["📄 Spec规范文档<br/>(可执行规范)"]
    C --> D["TechPlan<br/>技术方案智能体<br/>(TechPlanSystemPrompts.md)"]
    D --> E["🔧 技术方案文档"]
    E --> F["💻 代码实现"]
    
    %% 一致性校验
    C -.-> G["🔍 一致性校验"]
    E -.-> G
    F -.-> G
    
    %% 反馈循环
    G -.-> C
    G -.-> E
    F -.-> E
    
    %% 标注核心理念
    C -.-> H["规范作为<br/>通用语言"]
    G -.-> I["持续精化<br/>验证"]
    
    style C fill:#e1f5fe
    style G fill:#fff3e0
    style H fill:#f3e5f5
    style I fill:#e8f5e8
```

#### 🎯 SDD核心原则体现

1. **规范驱动流程**：用户需求必须先通过SpecMaster转化为规范文档，TechPlan基于规范制定技术方案
2. **职责清晰分离**：
   - **SpecMaster**：专注"要什么"（需求分析、功能规范、验收标准）
   - **TechPlan**：专注"怎么做"（技术架构、模块设计、API契约）
3. **可执行规范**：Spec规范文档不仅是文档，更是连接业务和技术的可执行主要工件
4. **持续精化**：通过一致性校验确保规范、方案、代码的一致性
5. **规范作为通用语言**：规范文档成为业务、产品、技术团队沟通的统一语言

### 📊 系统提示词详细对比

#### 系统提示词文件概览

| 系统提示词 | 文件名称 | 主要职责 |
|-----------|----------|----------|
| SpecMaster | `SpecMasterSystemPrompts.md` | 需求分析与功能规范制定 |
| TechPlan | `TechPlanSystemPrompts.md` | 技术方案设计与实现规划 |

#### 详细职责范围对比

| 职责类别 | 🎯 SpecMaster 系统提示词<br/>(`SpecMasterSystemPrompts.md`) | 🔧 TechPlan 系统提示词<br/>(`TechPlanSystemPrompts.md`) |
|---------|--------------------------------------------------|-----------------------------------------------|
| **核心职责** | 📋 需求分析与澄清<br/>📝 功能规范制定<br/>🔍 需求边界确认<br/>✅验收标准定义<br/>🔄 需求迭代管理 | 🏗️ 技术架构设计<br/>📐 模块设计规划<br/>🗄️ 数据模型设计<br/>🔌 API契约定义<br/>🧪 测试计划制定<br/>🚀 部署方案设计 |
| **详细说明** | • 从模糊需求到清晰的业务意图<br/>• 创建无技术细节的纯业务规范<br/>• 识别和标记模糊需求点<br/>• 制定可测试的验收条件<br/>• 处理需求变更和澄清过程 | • 将业务规范转化为技术方案<br/>• 系统模块划分和接口定义<br/>• 数据库结构和数据流设计<br/>• 接口规范和通信协议<br/>• 技术测试策略和用例设计<br/>• 系统部署和运维方案 |

#### 适用场景对比

| 场景类型 | 🎯 SpecMaster 适用场景 | 🔧 TechPlan 适用场景 |
|---------|---------------------|--------------------|
| **项目阶段** | • 项目初期的需求收集和分析<br/>• 业务规范文档的编写 | • 技术方案的详细设计<br/>• 系统架构的规划和优化 |
| **团队协作** | • 产品经理与开发团队的需求对齐<br/>• 用户故事和验收标准的制定 | • 开发团队的技术实施指导<br/>• 技术债务的评估和重构 |

#### 工作流程关系表

| 阶段 | 负责系统 | 输入 | 输出 | 文件位置 |
|------|----------|------|------|----------|
| 需求分析 | SpecMaster | 模糊业务需求 | Spec规范文档 | `SpecMasterSystemPrompts.md` |
| 技术设计 | TechPlan | Spec规范文档 | 技术方案文档 | `TechPlanSystemPrompts.md` |
| 代码实现 | 开发团队 | 技术方案文档 | 可运行系统 | - |

> **💡 重要提示**: 两个系统提示词文件相互配合，形成完整的规范驱动开发(SDD)工作流程。SpecMaster专注于"要什么"，TechPlan专注于"怎么做"。

### 📁 项目文件结构

```
SpecMaster/
├── README.md                    # 项目说明文档（本文件）
├── SpecMasterSystemPrompts.md   # 需求和功能设计规范系统提示词
├── TechPlanSystemPrompts.md     # 技术设计规范系统提示词
├── LICENSE                      # 开源许可证
├── .gitignore                   # Git忽略文件配置
├── original materials.md        # 原始参考资料
└── spec-driven.md              # SDD方法论详细说明
```

### 🎯 使用建议

1. **顺序使用**：先使用SpecMaster进行需求分析，再使用TechPlan进行技术设计
2. **角色分工**：产品经理/业务分析师使用SpecMaster，技术负责人/架构师使用TechPlan
3. **迭代协作**：两个系统提示词可以交替使用，形成需求-技术的迭代优化循环
4. **文档同步**：确保Spec规范和技术方案文档的版本同步和一致性

## ✨ 核心特性

### 🔄 六大核心原则

1. **规范作为通用语言** - 规范成为主要工件，代码成为其在特定语言和框架中的表达
2. **可执行规范** - 规范必须足够精确、完整和明确，能够生成可工作的系统
3. **持续精化** - 一致性验证持续进行，而非一次性检查
4. **研究驱动的上下文** - 研究代理在整个规范过程中收集关键上下文
5. **双向反馈** - 生产现实为规范演进提供信息
6. **探索性分支** - 从同一规范生成多种实现方法以探索不同优化目标

### 📋 标准化文档结构

- **Spec规范文档** - 聚焦意图，无技术细节的需求规范
- **技术方案文档** - 将Spec意图转化为技术落地细节
- **版本管理规范** - 完整的文档版本控制和变更追溯
- **质量检查清单** - 多维度质量保证机制

### 🎨 用户故事格式

采用 **WHO-GIVEN-WHEN-THEN-SHALL** 框架，确保需求描述的完整性和可测试性：

```
WHO: 【角色/用户类型】
GIVEN: 【前置条件/上下文】
WHEN: 【触发条件/用户行为】
THEN: 【期望结果/系统响应】
SHALL: 【验收标准】
  1. 具体可测试的标准1
  2. 具体可测试的标准2
  3. 具体可测试的标准3
优先级：P0（核心）/P1（迭代）
```

## 🔄 SDD工作流程

### 🎯 第一部分：SpecMaster 负责阶段

```mermaid
graph TB
    %% 主要阶段
    A["🎯 S01<br/>需求边界确认"] 
    B["📋 S02<br/>Spec规范制定"]
    
    %% S01 子任务
    A1["S01.1<br/>项目基础信息收集"]
    A2["S01.2<br/>模糊需求识别与标记"]
    
    %% S02 子任务
    B1["S02.1<br/>创建Spec目录结构"]
    B2["S02.2<br/>需求总览文档编写"]
    B3["S02.3<br/>功能需求详细定义"]
    B4["S02.4<br/>非功能需求定义"]
    B5["S02.5<br/>边界与异常处理"]
    B6["S02.6<br/>验收标准制定"]
    B7["S02.7<br/>需求澄清与迭代"]
    
    %% 质量检查
    QC1["📊 QC01<br/>Spec质量检查"]
    
    %% 版本管理
    VM["📝 VM01<br/>版本信息管理"]
    
    %% 主流程
    A --> B
    
    %% 子任务连接
    A --> A1
    A --> A2
    
    B --> B1
    B --> B2
    B --> B3
    B --> B4
    B --> B5
    B --> B6
    B --> B7
    
    %% 质量检查连接
    B7 --> QC1
    
    %% 版本管理连接
    B1 --> VM
    
    %% 样式定义
    classDef mainPhase fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff,font-weight:bold
    classDef requirementTask fill:#81c784,stroke:#4caf50,stroke-width:2px,color:#fff
    classDef specTask fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    classDef qualityCheck fill:#2e7d32,stroke:#1b5e20,stroke-width:3px,color:#fff,font-weight:bold
    classDef versionMgmt fill:#795548,stroke:#5d4037,stroke-width:3px,color:#fff,font-weight:bold
    
    class A,B mainPhase
    class A1,A2 requirementTask
    class B1,B2,B3,B4,B5,B6,B7 specTask
    class QC1 qualityCheck
    class VM versionMgmt
```

### 🔧 第二部分：TechPlan 负责阶段

```mermaid
graph TB
    %% 主要阶段
    C["🔧 S03<br/>技术方案制定"]
    D["✅ S04<br/>一致性校验"]
    E["🚀 S05<br/>执行准备"]
    
    %% S03 子任务
    C1["S03.1<br/>创建技术方案目录结构"]
    C2["S03.2<br/>技术总览设计"]
    C3["S03.3<br/>模块设计"]
    C4["S03.4<br/>数据模型设计"]
    C5["S03.5<br/>API契约定义"]
    C6["S03.6<br/>测试计划制定"]
    C7["S03.7<br/>部署方案设计"]
    
    %% S04 子任务
    D1["S04.1<br/>追溯性校验"]
    D2["S04.2<br/>完整性校验"]
    D3["S04.3<br/>合规性校验"]
    
    %% S05 子任务
    E1["S05.1<br/>任务分解（可选）"]
    E2["S05.2<br/>执行计划制定（可选）"]
    
    %% 质量检查
    QC2["📊 QC02<br/>技术方案质量检查"]
    QC3["📊 QC03<br/>整体一致性检查"]
    
    %% 版本管理
    VM2["📝 VM02<br/>版本信息管理"]
    
    %% 主流程
    C --> D --> E
    
    %% 子任务连接
    C --> C1
    C --> C2
    C --> C3
    C --> C4
    C --> C5
    C --> C6
    C --> C7
    
    D --> D1
    D --> D2
    D --> D3
    
    E --> E1
    E --> E2
    
    %% 质量检查连接
    C7 --> QC2
    D3 --> QC3
    
    %% 版本管理连接
    C1 --> VM2
    
    %% 样式定义
    classDef mainPhase fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#fff,font-weight:bold
    classDef techTask fill:#ffb74d,stroke:#ff9800,stroke-width:2px,color:#fff
    classDef validationTask fill:#f44336,stroke:#c62828,stroke-width:2px,color:#fff
    classDef executionTask fill:#00bcd4,stroke:#00838f,stroke-width:2px,color:#fff
    classDef qualityCheck fill:#2e7d32,stroke:#1b5e20,stroke-width:3px,color:#fff,font-weight:bold
    classDef versionMgmt fill:#795548,stroke:#5d4037,stroke-width:3px,color:#fff,font-weight:bold
    
    class C,D,E mainPhase
    class C1,C2,C3,C4,C5,C6,C7 techTask
    class D1,D2,D3 validationTask
    class E1,E2 executionTask
    class QC2,QC3 qualityCheck
    class VM2 versionMgmt
```

### 阶段详解

#### 🎯 阶段一：需求边界确认
- 确定项目基础信息（名称、用户群体、核心价值）
- 识别并标记所有模糊需求点
- 建立澄清计划和优先级

#### 📋 阶段二：Spec规范制定
- 创建标准化的Spec目录结构
- 编写聚焦意图、无技术细节的规范文档
- 使用WHO-GIVEN-WHEN-THEN-SHALL框架定义用户故事
- 制定明确的验收标准

#### 🔧 阶段三：技术方案制定
- 创建与Spec对应的技术方案目录
- 将Spec意图转化为具体技术实现
- 设计数据模型、API契约、测试计划
- 确保每个技术决策都能追溯到Spec需求

#### ✅ 阶段四：一致性校验
- **追溯性校验**：技术方案与Spec需求的对应关系
- **完整性校验**：覆盖度和遗漏检查
- **合规性校验**：符合组织约束和SDD原则

#### 🚀 阶段五：执行准备
- 可选的任务分解和执行计划制定
- 建立进度跟踪机制

## 📁 目录结构

### Spec规范目录
```
specs/
└── [功能编号]-[功能名称]/
    ├── 01-overview/              # 需求总览
    ├── 02-functional-requirements/   # 功能需求
    ├── 03-non-functional-requirements/ # 非功能需求
    ├── 04-boundary-and-exception/    # 边界与异常
    ├── 05-acceptance-criteria/       # 验收标准
    └── 06-clarification-log.md       # 澄清日志
```

### 技术方案目录
```
tech-plans/
└── [功能编号]-[功能名称]/
    ├── 01-tech-overview/        # 技术总览
    ├── 02-module-design/        # 模块设计
    ├── 03-data-model/          # 数据模型
    ├── 04-api-contracts/       # API契约
    ├── 05-test-plan/           # 测试计划
    ├── 06-deployment-plan/     # 部署计划
    └── 07-dependency-management/ # 依赖管理
```

## 📝 版本管理

所有文档都必须包含版本信息块：

```markdown
---
版本: v1.0.0
创建时间: $(date +"%Y-%m-%d %H:%M:%S")
最后更新: $(date +"%Y-%m-%d %H:%M:%S")
状态: 草稿/审核中/已确认
负责人: [姓名]
---
```

### 版本号规则
- **主版本号**：重大修改（v2.0.0）
- **次版本号**：功能性修改（v1.1.0）
- **修订号**：文字修正（v1.0.1）

### v1.1.0 更新内容
- 🔄 **架构重构**：将技术方案制定分离到独立的TechPlan智能体
- 📁 **文件分离**：创建TechPlanSystemPrompts.md专门处理技术方案制定
- 🎯 **职责明确**：SpecMaster专注于业务需求分析和功能设计
- ✅ **质量优化**：更新质量检查清单，提升工作流程可控性

## 🚀 快速开始

### 1. 环境准备

#### 系统要求
- 支持Markdown的文本编辑器或IDE
- Git（用于版本控制）
- 支持Mermaid图表渲染的工具（推荐）

#### 推荐工具
- **编辑器**：VS Code、Typora、Obsidian
- **Mermaid支持**：VS Code Mermaid插件、GitHub、GitLab
- **版本控制**：Git + GitHub/GitLab

### 2. 安装使用

#### 方式一：直接使用
```bash
# 克隆项目
git clone <repository-url>
cd SpecMaster

# 查看系统提示词
cat SpecMasterSystemPrompts.md
```

#### 方式二：集成到AI助手
1. 复制 `SpecMasterSystemPrompts.md` 的内容
2. 将其作为系统提示词配置到你的AI助手中
3. 开始使用SDD工作流程

### 3. 使用流程

#### 第一步：项目初始化
```bash
# 创建项目目录
mkdir my-project-sdd
cd my-project-sdd

# 初始化Git仓库
git init

# 创建基础目录结构
mkdir -p specs tech-plans
```

#### 第二步：开始SDD流程
1. **需求边界确认**
   - 收集项目基础信息
   - 标记模糊需求点
   - 制定澄清计划

2. **Spec规范制定**
   - 创建Spec目录结构
   - 编写需求规范文档
   - 使用WHO-GIVEN-WHEN-THEN-SHALL格式

3. **技术方案制定**
   - 创建技术方案目录
   - 设计技术实现方案
   - 确保可追溯性

4. **一致性校验**
   - 追溯性校验
   - 完整性校验
   - 合规性校验

5. **执行准备**
   - 任务分解（可选）
   - 制定执行计划

#### 第三步：质量检查
使用内置的质量检查清单确保：
- ✅ 文档版本管理规范
- ✅ Spec质量标准
- ✅ 技术方案完整性
- ✅ 整体一致性

### 4. 实践示例

#### 示例：照片相册管理器

```bash
# 1. 创建项目结构
mkdir -p specs/001-photo-album-manager
mkdir -p tech-plans/001-photo-album-manager

# 2. 创建Spec文档
touch specs/001-photo-album-manager/01-overview/goal.md
touch specs/001-photo-album-manager/01-overview/user-profile.md
# ... 其他文档

# 3. 添加版本信息
echo "---" > specs/001-photo-album-manager/01-overview/goal.md
echo "版本: v1.0.0" >> specs/001-photo-album-manager/01-overview/goal.md
echo "创建时间: $(date +\"%Y-%m-%d %H:%M:%S\")" >> specs/001-photo-album-manager/01-overview/goal.md
echo "最后更新: $(date +\"%Y-%m-%d %H:%M:%S\")" >> specs/001-photo-album-manager/01-overview/goal.md
echo "状态: 草稿" >> specs/001-photo-album-manager/01-overview/goal.md
echo "负责人: [你的名字]" >> specs/001-photo-album-manager/01-overview/goal.md
echo "---" >> specs/001-photo-album-manager/01-overview/goal.md
```

### 5. 最佳实践

#### 文档编写
- 📝 始终使用版本信息块
- 🎯 Spec文档聚焦意图，避免技术细节
- 🔧 技术方案确保可追溯性
- ✅ 定期进行质量检查

#### 版本管理
- 🏷️ 遵循语义化版本规范
- ⏰ 使用系统时间命令
- 📋 记录重要变更原因
- 🔄 保持文档同步更新

#### 团队协作
- 👥 明确文档负责人
- 📊 定期进行一致性校验
- 🔍 建立代码审查机制
- 📈 跟踪需求变更历史

## 📚 文档说明

### 核心文档
- **[SpecMasterSystemPrompts.md](./SpecMasterSystemPrompts.md)** - SpecMaster智能体系统提示词，专注于业务需求分析和功能设计
- **[TechPlanSystemPrompts.md](./TechPlanSystemPrompts.md)** - TechPlan智能体系统提示词，专注于技术方案制定和开发任务分解
- **[original materials.md](./original%20materials.md)** - 原始参考材料
- **[spec-driven.md](./spec-driven.md)** - SDD方法论说明
- **README.md** - 项目介绍和使用指南（本文档）

### 文档结构说明

#### Spec文档特点
- 🎯 **聚焦意图**：描述"要什么"而非"怎么做"
- 📋 **标准格式**：使用WHO-GIVEN-WHEN-THEN-SHALL结构
- 🔍 **可验证**：每个需求都有明确的验收标准
- 📝 **版本管理**：完整的版本信息和变更追踪

#### 技术方案特点
- 🔧 **实现导向**：详细的技术实现方案
- 🔗 **可追溯性**：与Spec需求的明确对应关系
- 📊 **架构清晰**：系统架构和组件设计
- ⚡ **性能考虑**：性能指标和优化策略

#### 质量保证体系
- ✅ **多维检查**：Spec质量、技术方案质量、一致性检查
- 📋 **标准清单**：可操作的检查项目
- 🔄 **持续改进**：基于反馈的流程优化

### 文档版本管理

所有文档都应包含版本信息块：

```markdown
---
版本: v1.0.0
创建时间: 2024-01-15 10:30:00
最后更新: 2024-01-15 10:30:00
状态: 草稿|审核中|正式版|已废弃
负责人: [姓名]
---
```

## 🔧 高级用法

### 自定义工作流程

你可以根据项目特点调整SDD工作流程：

```bash
# 小型项目：简化流程
# 跳过技术方案阶段，直接从Spec到实现

# 大型项目：增强流程
# 添加架构评审、安全评估等环节
```

### 集成CI/CD

```yaml
# .github/workflows/sdd-check.yml
name: SDD Quality Check
on: [push, pull_request]
jobs:
  sdd-check:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Check Spec Quality
      run: |
        # 检查版本信息块
        # 验证文档结构
        # 运行质量检查清单
```

### 模板定制

创建项目特定的文档模板：

```bash
# 创建模板目录
mkdir templates

# 创建Spec模板
cat > templates/spec-template.md << 'EOF'
---
版本: v1.0.0
创建时间: $(date +"%Y-%m-%d %H:%M:%S")
最后更新: $(date +"%Y-%m-%d %H:%M:%S")
状态: 草稿
负责人: [姓名]
---

# [功能名称]

## 用户故事

**WHO**: [用户角色]
**GIVEN**: [前置条件]
**WHEN**: [触发条件]
**THEN**: [期望结果]
**SHALL**: [系统行为]

## 验收标准

- [ ] 标准1
- [ ] 标准2
EOF
```

## 🤝 贡献指南

我们欢迎社区贡献！请遵循以下步骤：

### 贡献类型

- 🐛 **Bug修复**：修复文档错误或流程问题
- ✨ **新功能**：添加新的工作流程或质量检查项
- 📚 **文档改进**：完善使用说明或示例
- 🎨 **格式优化**：改进文档格式或结构

### 贡献流程

1. **Fork 本仓库**
   ```bash
   git clone https://github.com/your-username/SpecMaster.git
   cd SpecMaster
   ```

2. **创建特性分支**
   ```bash
   git checkout -b feature/amazing-feature
   # 或
   git checkout -b fix/bug-description
   ```

3. **进行更改**
   - 遵循现有的文档格式
   - 添加适当的版本信息
   - 确保更改符合SDD原则

4. **测试更改**
   ```bash
   # 检查Markdown格式
   # 验证Mermaid图表
   # 运行质量检查清单
   ```

5. **提交更改**
   ```bash
   git add .
   git commit -m "feat: add amazing feature"
   # 或
   git commit -m "fix: correct documentation error"
   ```

6. **推送并创建PR**
   ```bash
   git push origin feature/amazing-feature
   # 然后在GitHub上创建Pull Request
   ```

### 代码规范

- 📝 **提交信息**：使用[约定式提交](https://www.conventionalcommits.org/zh-hans/)
- 📋 **文档格式**：遵循Markdown最佳实践
- 🏷️ **版本管理**：更新相关文档的版本信息
- ✅ **质量检查**：确保通过所有质量检查项

### 审核标准

- ✅ 符合SDD核心原则
- ✅ 文档结构清晰
- ✅ 版本信息完整
- ✅ 示例代码可运行
- ✅ 无拼写和语法错误

## 📞 支持与反馈

### 获取帮助

- 📖 **文档问题**：查看[Wiki](https://github.com/your-repo/SpecMaster/wiki)
- 🐛 **Bug报告**：提交[Issue](https://github.com/your-repo/SpecMaster/issues)
- 💡 **功能建议**：参与[Discussions](https://github.com/your-repo/SpecMaster/discussions)
- 📧 **直接联系**：[your-email@example.com](mailto:your-email@example.com)

### 社区

- 🌟 **Star** 本项目以表示支持
- 👀 **Watch** 获取最新更新
- 🍴 **Fork** 开始你的定制版本

## 🙏 致谢

本项目的设计思想参考了 GitHub 的 [spec-kit](https://github.com/github/spec-kit) 项目。<mcreference link="https://github.com/github/spec-kit" index="0">0</mcreference> spec-kit 提出了规范驱动开发（Spec-Driven Development）的核心理念，即让规范成为可执行的，直接生成工作实现而不仅仅是指导实现。我们在此基础上，结合中文开发环境的特点，开发了适合中文团队使用的 SpecMaster 系统。

### 主要参考
- **核心理念**：规范驱动开发的基本思想
- **工作流程**：从规范到实现的标准化流程
- **质量保证**：多维度的文档质量检查体系

感谢 GitHub 团队为开源社区提供的优秀工具和方法论。

## 📄 许可证

本项目采用 [MIT 许可证](LICENSE)。

---

**SpecMaster** - 让软件开发更加规范和高效 🚀