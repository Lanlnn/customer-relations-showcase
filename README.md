<h1 align="center">关系维护型客情管理系统</h1>

<p align="center">
  <strong>Customer Relations CRM</strong><br>
  从查找联系人、了解关系，到拜访后的分工与跟进。
</p>

<p align="center">
  <a href="#跟着一次拜访看系统">场景演示</a> ·
  <a href="docs/product-case.md">产品案例</a> ·
  <a href="docs/diagrams.md">流程与时序图</a> ·
  <a href="docs/requirements.md">功能需求</a> ·
  <a href="docs/walkthrough.md">讲解提纲</a>
</p>

<p align="center">
  <a href="screenshots/01-relationship-network.png">
    <img src="screenshots/01-relationship-network.png" alt="关系图谱工作台，左侧展示人物及关系，右侧展示当前对象的档案和直接关系" width="840">
  </a>
</p>

## 客户想解决什么

在政企客情维护场景里，一次拜访可能由不同同事筹备、参与和复盘。接手的人通常要回答三个问题：**这次找谁？团队里有哪些可核对的关系？上次聊完，谁来负责下一步？** 当资料分散在表格、聊天记录和个人笔记里，这三个问题往往需要重新问一遍。

| 客户需求 | 产品怎么解决 |
| --- | --- |
| 维护专员要找对人，避免同一个人被重复建档 | 统一档案入口，结合单位和职务核对，提示疑似重复项并由经办人确认合并。 |
| 团队要知道一段关系的来由和可信度 | 记录线索来源、可信度和状态，核验后转为正式关系。路径分析逐跳展示中间人物与关系类型。 |
| 部门负责人要把拜访承诺交给明确的人 | 拜访记录保留反馈和计划，协同任务记录负责人、期限与进度。 |
| 跨部门同事要接手工作，也要控制资料可见范围 | 分别校验操作权限和记录范围，按分配开放具体任务与所需的人物摘要。 |
| 管理者要能从汇总追到具体事项 | 支持带着周期和业务条件下钻明细，按相同授权核对列表与导出。 |

<a href="diagrams/01-customer-journey.png"><img src="diagrams/01-customer-journey.png" alt="维护专员、拜访参与者、部门负责人、协同人员和接手者的工作交接流程" width="780"></a>

[阅读客户场景、实现思路和验收用例](docs/product-case.md)

## 跟着一次拜访看系统

以「对象 A」的演示记录为例，从查找档案开始，到把拜访后的事项交给负责人。

<table>
<tr>
<td width="35%" valign="middle">

### 查到对象 A 的档案

按关键词定位档案，在列表里核对单位和职务，再进入个人详情。高级筛选适合处理同名人物或范围较大的查询。

</td>
<td width="65%" valign="middle">
<a href="screenshots/03-contact-directory.png"><img src="screenshots/03-contact-directory.png" alt="档案筛选区与演示人物列表" width="100%"></a>
</td>
</tr>
<tr>
<td width="35%" valign="middle">

### 看清关系是怎么连起来的

从 A 出发查看直接关系，再选 E 为终点。界面显示 **A → B → E**，并逐段标明关系类型，方便回看已有记录。

</td>
<td width="65%" valign="middle">
<a href="screenshots/02-network-analysis.png"><img src="screenshots/02-network-analysis.png" alt="对象 A 经由对象 B 到对象 E 的两跳路径" width="100%"></a>
</td>
</tr>
<tr>
<td width="35%" valign="middle">

### 把沟通结果留在拜访记录里

A 的拜访完成后，记录沟通反馈、效果评分和后续计划。列表里可以看到待执行的拜访与已完成记录。

</td>
<td width="65%" valign="middle">
<a href="screenshots/05-visit-follow-up.png"><img src="screenshots/05-visit-follow-up.png" alt="拜访列表中的状态、效果评分和后续计划" width="100%"></a>
</td>
</tr>
<tr>
<td width="35%" valign="middle">

### 把后续事项交给负责人

以「整理联合调研提纲」为例，在协同页查看负责人、截止时间和进度。接手人可以追踪这项工作的执行情况。

</td>
<td width="65%" valign="middle">
<a href="screenshots/06-collaboration.png"><img src="screenshots/06-collaboration.png" alt="显示待办、负责人、期限和进度的协同任务页" width="100%"></a>
</td>
</tr>
</table>

[查看六张高清截图](docs/screenshots.md)

## 产品方案怎么落地

| 设计决定 | 对工作流程的影响 |
| --- | --- |
| **图谱浏览与详情核对同时进行** | 画布保留关系全貌，侧栏跟随选中人物。优先显示直接关系，用层级和类型筛选控制密度。 |
| **关系线索经过核验再转成正式关系** | 记录来源、可信度和状态。路径分析展示每一跳，方便使用者核对图上的连接。 |
| **拜访记录沟通，任务记录责任** | 拜访页填写反馈和下一步计划，任务页跟踪负责人、期限和完成进展。 |
| **按角色和具体记录授权** | 角色决定可执行的操作。跨部门协作者可查看获分配的事项及所需人物摘要。 |

[阅读设计说明与权限边界](docs/design.md)

<details>
<summary>展开看需求映射、业务对象和核心流程 · 5 张</summary>

**需求与能力映射**

<a href="diagrams/02-requirement-map.png"><img src="diagrams/02-requirement-map.png" alt="五类客户需求与对应能力" width="436"></a>

**业务对象关系**

<a href="diagrams/11-domain-model.png"><img src="diagrams/11-domain-model.png" alt="人物档案与关系、线索、拜访、任务和审计日志如何关联" width="780"></a>

**档案查重与合并**

<a href="diagrams/03-profile-dedup.png"><img src="diagrams/03-profile-dedup.png" alt="疑似重复、人工确认、核对影响、取消或合并的流程" width="318"></a>

**线索核验与关系建立**

<a href="diagrams/04-clue-confirmation.png"><img src="diagrams/04-clue-confirmation.png" alt="待核实线索与正式关系的处理流程" width="391"></a>

**拜访与后续事项**

<a href="diagrams/05-visit-lifecycle.png"><img src="diagrams/05-visit-lifecycle.png" alt="安排、记录、完成拜访后分流到回访、协作或归档的流程" width="559"></a>

</details>

<details>
<summary>展开看系统交互与数据权限 · 4 张</summary>

**关系路径查询时序**

<a href="diagrams/06-path-sequence.png"><img src="diagrams/06-path-sequence.png" alt="路径查询的起点、终点、有路径和无路径时序" width="764"></a>

**跨部门任务分派时序**

<a href="diagrams/07-cross-team-sequence.png"><img src="diagrams/07-cross-team-sequence.png" alt="分派、获取任务摘要与更新进度的时序" width="780"></a>

**动作权限与数据范围**

<a href="diagrams/08-access-decision.png"><img src="diagrams/08-access-decision.png" alt="操作权限与记录范围双重判断" width="434"></a>

**从检索和汇总核对明细**

<a href="diagrams/09-search-drilldown.png"><img src="diagrams/09-search-drilldown.png" alt="在授权范围内检索、从汇总下钻、按权限导出的流程" width="418"></a>

</details>

## 怎样验收

用同一组演示记录，分别验证主流程、异常分支和角色权限。先让另一位经办人找到对象 A、核对关系和拜访结果，再测试同名档案、无路径、未授权记录，以及报表和导出范围的一致性。实施计划和指标定义见 [产品案例](docs/product-case.md#怎样证明方案可用)。

<details>
<summary>展开看验收路径、度量口径和首页工作台 · 3 张</summary>

**验收路径**

<a href="diagrams/10-acceptance.png"><img src="diagrams/10-acceptance.png" alt="一组演示数据如何用于主流程、异常场景和权限验收" width="670"></a>

**度量口径**

<a href="diagrams/12-measurement.png"><img src="diagrams/12-measurement.png" alt="查找用时、待办可追踪率、越权通过数" width="760"></a>

**首页工作台**

![演示环境中的拜访趋势、任务状态和待办提醒](screenshots/04-workbench.png)

</details>

## 功能需求

需求覆盖登录与工作台、人物档案、关系网络、拜访跟进、协同任务与日志、多维检索、统计报表和系统管理。详细清单记录了 26 条编号需求、六类用户职责及验收关注点。

[功能需求清单](docs/requirements.md) · [12 张产品图解](docs/diagrams.md) · [6 张界面截图](docs/screenshots.md)

---

本仓库公开项目文档与界面截图。截图中的人物、单位和业务记录为虚构演示数据，项目源码为私有。
