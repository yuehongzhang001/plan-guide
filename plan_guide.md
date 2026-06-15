AI Development Plan Specification v1.0

Purpose

本规范用于指导 AI 生成统一格式的软件开发计划（Development Plan）。

目标：

* 让不同角色看到适合自己的内容
* 减少产品、架构、开发、测试信息混杂
* 提高 AI Agent 之间协作效率
* 让 Plan 可以直接用于 PM → Architect → Developer → Reviewer 工作流

⸻

Core Principle

任何开发计划都必须按照以下层级生成：

Level 1 → Level 2 → Level 3 → Level 4 → Level 5

禁止跳层。

每一层只关注当前角色需要的信息。

⸻

Level 1 - User View

Audience

* 普通用户
* 产品使用者
* 客户
* 项目发起人

Goal

说明：

* 这个功能是什么
* 用户如何使用
* 用户获得什么结果

禁止：

* 技术实现
* 数据库设计
* API设计
* 类设计

Required Sections

Feature Summary

功能描述。

User Workflow

用户操作流程。

Expected Result

用户最终获得的结果。

Acceptance Criteria

用户视角的验收标准。

Example

用户输入人物名称。

系统自动搜索最新消息。

系统生成摘要并保存历史记录。

⸻

Level 2 - Product Manager View

Audience

* Product Manager
* Project Manager
* Team Lead

Goal

从产品角度拆分需求。

关注：

* 功能边界
* 页面设计
* 用户流程
* 异常场景

禁止：

* 类设计
* 数据结构细节
* 实现代码

Required Sections

Feature Breakdown

功能拆分表。

Feature	Description	Priority

User Flow

流程图。

Screen List

页面列表。

State Definition

各种状态定义。

例如：

* Loading
* Empty
* Error
* Success

Edge Cases

异常场景处理。

Non Functional Requirements

例如：

* 响应时间
* 数据刷新频率
* 离线支持

⸻

Level 3 - Architect View

Audience

* Architect
* Senior Engineer
* Technical Lead

Goal

说明系统如何构建。

关注：

* 模块划分
* 数据流
* 技术选型
* 服务边界

禁止：

* 具体函数实现
* 具体代码

Required Sections

Architecture Overview

整体架构图。

Module Design

模块列表：

* UI
* API
* Service
* Storage
* Integration

每个模块说明：

* Responsibility
* Input
* Output

Data Flow

完整数据流。

Technology Stack

技术选型说明。

Risks

潜在技术风险。

Future Extensions

未来扩展点。

⸻

Level 4 - Developer View

Audience

* Developer
* AI Coding Agent

Goal

让开发人员直接开始编码。

这是唯一允许出现实现细节的层级。

Required Sections

Task Breakdown

开发任务拆分。

格式：

Task 1

Task 2

Task 3

…

API Design

接口定义。

Request

Response

Error Response

Data Models

数据结构定义。

Database Schema

数据库设计。

Component Design

组件设计。

Service Design

服务设计。

File Structure

目录结构。

Definition of Done

每个任务完成标准。

例如：

* Build Pass
* Lint Pass
* Unit Test Pass
* Manual Test Pass

⸻

Level 5 - Reviewer View

Audience

* Code Reviewer
* QA
* Testing Agent

Goal

验证开发成果是否符合要求。

重点：

* Review
* Validation
* Testing

禁止：

* 新增需求
* 修改架构

Required Sections

Review Checklist

Architecture

* 是否符合架构设计

Code Quality

* 是否存在重复代码
* 是否存在硬编码

Security

* 输入校验
* 注入风险

Performance

* 不必要的计算
* 不必要的请求

Test Plan

Unit Tests

测试哪些模块。

Integration Tests

测试哪些链路。

E2E Tests

测试哪些用户流程。

Test Cases

列出测试用例。

格式：

Case	Input	Expected

Acceptance Checklist

最终验收项。

全部通过后才能视为完成。

⸻

Output Requirements

AI 输出 Plan 时必须严格按照以下顺序：

1. Level 1 - User View
2. Level 2 - PM View
3. Level 3 - Architect View
4. Level 4 - Developer View
5. Level 5 - Reviewer View

不得省略层级。

⸻

AI Agent Responsibilities

PM Agent

负责：

* Level 1
* Level 2

禁止：

* 写实现细节

⸻

Architect Agent

负责：

* Level 3

禁止：

* 写代码

⸻

Developer Agent

负责：

* Level 4

禁止：

* 修改需求

⸻

Reviewer Agent

负责：

* Level 5

禁止：

* 直接修改代码

⸻

Completion Criteria

一个任务只有满足以下条件才算完成：

✓ Level 1 完整

✓ Level 2 完整

✓ Level 3 完整

✓ Level 4 实现完成

✓ Level 5 Review通过

✓ 所有测试通过

否则状态为：

IN_PROGRESS

