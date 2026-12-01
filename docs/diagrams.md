# 流程与时序图

[项目首页](../README.md) · [产品案例](product-case.md) · [六张界面截图](screenshots.md)

12 张图解释业务流程、系统交互、访问规则和验收思路。点击图片查看原尺寸。

## 客户场景和产品范围

### 客户工作流程

从维护人员查档，到拜访参与者留存结果，再到负责人分派或由原经办人自行跟进。接手人沿同一条记录追溯背景。

<a href="../diagrams/01-customer-journey.png"><img src="../diagrams/01-customer-journey.png" alt="客户工作流程" width="780"></a>

### 需求与能力映射

每一行对应一个客户问题和一项解决方式。例如，对汇总数字有疑问时，可下钻至授权范围内的原始记录。

<a href="../diagrams/02-requirement-map.png"><img src="../diagrams/02-requirement-map.png" alt="五类需求与产品能力的映射" width="436"></a>

### 业务对象关系

以人物档案关联正式关系和拜访。线索经核验可转为正式关系，拜访可以关联跟进任务。

<a href="../diagrams/11-domain-model.png"><img src="../diagrams/11-domain-model.png" alt="档案、线索、正式关系、拜访、任务和审计日志" width="780"></a>

## 核心业务流程

### 档案查重与合并

遇到疑似重复档案时，由经办人判断是否是同一人。选定主档案后核对影响，再决定是否执行合并。

<a href="../diagrams/03-profile-dedup.png"><img src="../diagrams/03-profile-dedup.png" alt="档案查重、人工确认及合并流程" width="318"></a>

### 线索核验与关系建立

线索保留来源、类型及可信度，已核实的信息可关联到人物档案并转为正式关系。

<a href="../diagrams/04-clue-confirmation.png"><img src="../diagrams/04-clue-confirmation.png" alt="关系线索的待核实与转化分支" width="391"></a>

### 拜访与后续事项

完成拜访时保留沟通结果和后续计划。后续按业务需要安排回访、进入协同任务或回到档案记录。

<a href="../diagrams/05-visit-lifecycle.png"><img src="../diagrams/05-visit-lifecycle.png" alt="拜访计划、记录、完成与后续分流" width="559"></a>

## 系统交互与授权

### 关系路径查询时序

以对象 A 和 E 为例，面板按跳数寻找最短路径。查到路径时逐跳展示，查不到时提供明确反馈。

<a href="../diagrams/06-path-sequence.png"><img src="../diagrams/06-path-sequence.png" alt="关系路径查询时序及无路径反馈" width="764"></a>

### 跨部门任务分派时序

分派人选择负责人，协作者打开获分派事项，查看完成任务所需的人物摘要，并在授权内更新进度。

<a href="../diagrams/07-cross-team-sequence.png"><img src="../diagrams/07-cross-team-sequence.png" alt="任务分派、读取摘要及进度更新时序图" width="780"></a>

### 动作权限与记录范围

先确认当前角色是否允许操作，再判断记录是否在授权范围内。动作和数据两项均通过，才能读取或更新相应记录。

<a href="../diagrams/08-access-decision.png"><img src="../diagrams/08-access-decision.png" alt="双重权限校验和允许、限制分支" width="434"></a>

### 多维检索与报表下钻

检索和汇总以当前角色的数据范围为基础。汇总可以下钻到授权明细，导出依相应权限执行。

<a href="../diagrams/09-search-drilldown.png"><img src="../diagrams/09-search-drilldown.png" alt="多维检索、报表下钻与导出" width="418"></a>

## 验收与度量

### 验收路径

同一组演示数据覆盖主流程、异常反馈与权限边界。验收时记录每个场景的观察结果。

<a href="../diagrams/10-acceptance.png"><img src="../diagrams/10-acceptance.png" alt="验收场景和执行结果归档方式" width="670"></a>

### 度量口径

用查找时间观察查证成本，用待办可追踪率检查责任是否明确，用越权通过数检查访问边界。这些是验证口径，可用于后续试点。

<a href="../diagrams/12-measurement.png"><img src="../diagrams/12-measurement.png" alt="档案查找用时、待办可追踪率和越权通过数" width="760"></a>
