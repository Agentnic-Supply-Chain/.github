## Hi there 👋



**Agentnic-Supply-Chain** 是一个面向供应链、智能制造、物流与企业运营的开源项目组织。其核心目标是探索如何用多智能体、数据本体、运筹优化和现代企业系统，将传统供应链的需求预测、采购、生产排程、库存、物流和质量管理变得更智能、更自动化。

组织的项目不是孤立工具，而形成了较完整的能力矩阵：

- 供需与采购决策
- ChatBI 与自然语言数据分析
- 工厂本体与知识图谱
- 智能高级排产 APS
- ERP/MES/QMS 一体化制造系统
- 物流与配送操作平台
- 供应链研究、算法与 Agent 技能
- 开源规划与预测平台

---

## 项目全景

| 项目 | 定位 | 核心用途 |
|---|---|---|
| [awesome-supply-chain](https://github.com/Agentnic-Supply-Chain/awesome-supply-chain) | 供应链知识与 Agent 技能库 | 汇集论文、算法、行业方案和 133 个供应链技能 |
| [Smart-SupplyChain-Agent](https://github.com/Agentnic-Supply-Chain/Smart-SupplyChain-Agent) | 智能采购与库存优化 Agent | 多智能体协作，结合需求预测和线性规划生成采购建议 |
| [mutli-agent-bi](https://github.com/Agentnic-Supply-Chain/mutli-agent-bi) | 多智能体 ChatBI | 用户使用自然语言查询数据库并生成图表和分析 |
| [carbon](https://github.com/Agentnic-Supply-Chain/carbon) | 离散制造 ERP/MES/QMS 平台 | 报价、采购、计划、库存、质量、制造、追溯与财务 |
| [agentic-aps](https://github.com/Agentnic-Supply-Chain/agentic-aps) | 智能高级计划与排程系统 | 需求预测、有限产能排产、插单重排和智能补货 |
| [factory-ontology](https://github.com/Agentnic-Supply-Chain/factory-ontology) | 工厂本体与数据问答框架 | 将台账、MES、ERP 数据转成可自然语言查询的知识图谱 |
| [fleetbase](https://github.com/Agentnic-Supply-Chain/fleetbase) | 物流与配送操作系统 | 调度、车队、运单、仓储、客户、财务和实时追踪 |
| [frepple](https://github.com/Agentnic-Supply-Chain/frepple) | 开源需求预测与供应链计划系统 | 需求预测、生产计划、物料计划和有限能力排程 |
| [StaffDeck](https://github.com/Agentnic-Supply-Chain/StaffDeck) | 企业数字员工平台 | 为企业构建数字化员工和智能业务协作能力 |
| [food-delivery-multivendor](https://github.com/Agentnic-Supply-Chain/food-delivery-multivendor) | 多商家配送平台 | 支持餐饮、生鲜、到家服务、快递和多商家管理 |
| [.github](https://github.com/Agentnic-Supply-Chain/.github) | 组织配置与首页仓库 | 存放组织级说明和品牌资料 |

---

## 核心项目介绍

### [awesome-supply-chain](https://github.com/Agentnic-Supply-Chain/awesome-supply-chain)

这是组织的知识入口，也是供应链领域的精选资源库。

主要包含：

- 需求预测、S&OP 和产能规划
- 库存管理、安全库存和多级库存
- VRP、TSP、选址和切割下料等运筹问题
- 仓储、交通运输、采购和制造
- 供应链韧性、可持续性和数字化转型
- 适用于多种 AI 编程助手的 Supply Chain Skills

项目意义在于帮助开发者、研究人员和企业快速获得供应链领域的方法、论文、算法和可复用实现。

---

### [Smart-SupplyChain-Agent](https://github.com/Agentnic-Supply-Chain/Smart-SupplyChain-Agent)

这是一个将确定性优化与多智能体推理结合的库存采购系统。

工作流程包括：

1. 获取库存、历史需求、成本和交期。
2. 使用统计方法或模型预测需求。
3. 采用 PuLP 建立预算约束线性规划。
4. 检查是否超出财务预算。
5. 超预算时进入协商节点重新调整采购方案。
6. 生成采购建议并持久化到 PostgreSQL。
7. 通过 SSE 实时向前端展示执行过程。

它解决的关键问题不是让大模型直接“猜”采购数量，而是让语言模型负责理解、协商和解释，由数学求解器严格保证预算、库存和约束。

---

### [mutli-agent-bi](https://github.com/Agentnic-Supply-Chain/mutli-agent-bi)

这是面向企业的数据问答和生成式 BI 项目。

用户可以：

- 使用自然语言提问
- 查询多个业务数据源
- 自动生成 SQL
- 查看表格与图表
- 获得运营建议
- 下载受权限保护的查询结果

其核心架构由多个 Agent 协作：

- Prompt Engineer Agent：分析表结构并生成提示模板。
- Data Engineer Agent：生成并执行 SQL。
- Test Engineer Agent：评估 SQL 正确性并反馈优化。
- 最终提示模板：作为后续推理上下文，提高回答准确性。

项目还包含本体知识引擎，用于：

- 审核数据源、数据集和字段
- 管理指标口径
- 描述表间关系
- 保存模板版本
- 实现确定性的知识召回
- 防止提示词随数据变化失控

它的意义是降低企业数据分析门槛，同时避免传统 Text-to-SQL 随意生成错误查询。

---

### [sunshine](https://github.com/Agentnic-Supply-Chain/carbon)

`sunshine` 是一个面向离散制造企业的一体化 ERP/MES/QMS 平台。

核心能力包括：

- 报价、销售、采购与库存
- MRP 需求与供应计划
- 版本化 BOM 和工艺路线
- 有限产能排程
- 工单、电子流转卡和工时采集
- 检验、FAI、CAPA 和量具管理
- 批次与序列号追溯
- 多级 BOM 和工程变更
- 总账、凭证和多币种
- REST API、Webhook 和 MCP
- 租户隔离和行级安全

项目基于 PostgreSQL、React Router、TypeScript、PostgREST、Inngest 等技术构建。其意义是为制造企业提供从报价到交付、从采购到质量追溯的完整数字化基础。

---

### [agentic-aps](https://github.com/Agentnic-Supply-Chain/agentic-aps)

这是面向制造企业的智能高级计划与排程系统。

主要功能：

- 销售需求预测
- 新品预测与专家评审
- 基于齐套性的交期承诺 CTP
- 有限产能排程
- 紧急插单和异常局部重排
- 物料短缺、设备停机和交期变更处理
- 甘特图显示与人工确认
- 工单冻结、拆分、合并和移动
- 智能补货与采购建议
- 阶梯报价和采购成本优化
- 多工厂资源协调
- 排程结果版本化和审计

项目结合小模型、Timefold/OR-Tools 求解器和人工干预：

- 小模型负责理解自然语言事件并提出候选。
- 专业求解器负责约束满足和组合优化。
- 人员负责审核、确认和发布。

这样既利用了语言模型的灵活性，也保留了排产结果的可确定性和可追溯性。

---

### [factory-ontology](https://github.com/Agentnic-Supply-Chain/factory-ontology)

这是一个面向中小制造企业的工厂本体数据问答框架。

典型流程：

```text
CSV / ERP / MES / 台账
→ 本体建模
→ 实体与关系图谱
→ 自然语言问答
→ 确定性规则计算
→ 证据溯源
→ 可选 LLM 总结
```

系统重点解决：

- 不会 SQL 的业务人员无法直接使用数据。
- 数据分散在 MES、ERP 和台账中。
- 模糊检索容易产生幻觉。
- 老员工经验难以沉淀。
- 数据不能上传云端。

项目优先使用确定性规则、公理推理和证据链，而不是让大模型直接猜答案。它适合设备台账、批次、质检、原料、客户、销售等结构化数据。

意义在于为中小工厂提供一个可本地部署、可换行业、可解释的工厂数据认知底座。

---

### [fleetbase](https://github.com/Agentnic-Supply-Chain/fleetbase)

这是一个模块化的物流与供应链操作系统。

平台模块包括：

- `Fleet-Ops`：调度、订单、车辆、司机和实时追踪
- `Pallet`：库存和仓库管理
- `Storefront`：多商家电商和配送
- `Ledger`：发票、支付和账务
- `IAM`：身份、角色和权限
- `AI`：自然语言创建订单和运营查询
- Navigator：司机端
- Storefront App：客户购物端
- Passenger App：乘车服务端

适用于：

- 卡车运输
- 快递配送
- 食品生鲜配送
- 仓储物流
- 医疗配送
- 危废回收
- 集装箱运输
- 政府与国防物流

它的意义是提供可扩展、可自托管的物流操作底座，而不是只能解决某个运输环节的孤立工具。

---

### [frepple](https://github.com/Agentnic-Supply-Chain/frepple)

`frepple` 是成熟的开源供应链计划平台。

功能聚焦：

- 销量与需求预测
- 主生产计划 MPS
- 物料需求计划 MRP
- 粗能力与有限能力规划
- 约束理论和拉动式计划
- 生产排程优化
- 不确定性和例外处理
- 与 ERP 数据集成

相比智能化但相对实验性的项目，frepple 更偏向成熟、通用的供应链计划系统，可作为组织项目的传统 APS、MRP 和预测基准。

---

## 项目之间的关系

这些项目可以组合成一条完整的供应链智能化链路：

```text
frepple / agentic-aps
        ↓ 需求与生产计划
Smart-SupplyChain-Agent
        ↓ 采购与库存决策
carbon / mutli-agent-bi
        ↓ ERP、质量与数据分析
factory-ontology
        ↓ 工厂数据知识化与自然语言问答
fleetbase
        ↓ 运输、仓储和订单执行
food-delivery-multivendor
        ↓ 最终客户履约
```

同时：

- `awesome-supply-chain` 提供方法论、算法与知识参考。
- `mutli-agent-bi` 提供跨业务系统的会话式分析。
- `factory-ontology` 提供确定性本体和数据溯源。
- `frepple` 提供成熟的预测与计划能力。
- `sunshine` 提供制造业核心运行系统。
- `agentic-aps` 提供高级排程和动态重排。
- `fleetbase` 提供物流执行与可视化。
- `Smart-SupplyChain-Agent` 提供采购预算协商和自动决策示例。

---

## 组织的意义

这个组织代表了供应链领域中一种正在形成的实践路线：

1. **传统供应链系统保留确定性**
   ERP、MRP、APS 和线性规划负责真实约束与可审计计算。

2. **大模型负责理解与协作**
   自然语言、事件解释、提示优化和跨系统交互由 Agent 完成。

3. **本体负责约束语义**
   字段、指标、实体、关系和业务规则统一管理，减少幻觉。

4. **人与系统共同决策**
   自动生成方案，但关键采购、排程和质量决策仍可由人审核。

5. **数据尽量本地化**
   工厂、MES、ERP 和制造数据可以保留在企业内部。

因此，**Agentnic-Supply-Chain 的价值不是简单复制 AI 供应链概念，而是尝试把 AI、运筹优化、业务知识图谱、ERP/MES 和物流系统串成可以落地的完整生态**。

