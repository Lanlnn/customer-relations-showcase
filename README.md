<h1 align="center">关系维护型客情管理系统</h1>

<p align="center">
  <strong>Customer Relations CRM</strong><br>
  面向政企客情团队的档案、关系图谱和拜访协作工作台。
</p>

<p align="center">
  <a href="#客户需求与产品目标">客户需求</a> ·
  <a href="#功能需求">功能需求</a> ·
  <a href="#目前已交付">目前已交付</a> ·
  <a href="#界面演示">15 张实拍</a> ·
  <a href="#技术路线">技术路线</a> ·
  <a href="#合作与内推">联系</a>
</p>

## 客户需求与产品目标

**客户要在交接时找对人、看清关系、知道下一步由谁处理。** 产品目标是让更换经办人后，同一件事仍能从档案查到关系、拜访和跟进安排。

| 客户最在意什么 | 产品怎样解决 |
| --- | --- |
| 找到正确的人 | 用姓名、单位和职务定位档案，由经办人核对并确认疑似重复项。 |
| 知道关系从何而来 | 线索记录来源和可信度。核验后可转成正式关系，路径逐跳可查。 |
| 拜访后有人接手 | 拜访保留沟通结果，任务明确负责人、期限和进度。 |
| 跨部门协作又不扩大资料范围 | 按角色校验动作，按记录归属和分派确定可见范围。 |
| 汇总数字能找到依据 | 检索、报表下钻和导出按筛选条件与授权范围核对。 |

## 功能需求

| 模块 | 完整需求 |
| --- | --- |
| **登录认证** | <sub>FR-001</sub> 使用账号和密码登录，获得账号异常提示。<br><sub>FR-002</sub> 查看账号可用角色并选择本次会话角色。<br><sub>FR-003</sub> 建立登录会话，支持退出及会话失效处理。 |
| **首页工作台** | <sub>FR-004</sub> 查看业务指标、待办和预警，并进入各业务模块、检索和报表。<br><sub>FR-005</sub> 保持首页入口一致，确保原有首页访问和操作可用。 |
| **人物档案** | <sub>FR-006</sub> 按权限查看、新增、编辑或删除档案，维护人员与任职资料。<br><sub>FR-007</sub> 为同一人物维护多个联系方式并标记主要联系方式。<br><sub>FR-008</sub> 排查重复档案并按权限执行合并。 |
| **关系网络** | <sub>FR-009</sub> 新增和维护关系线索，记录来源、类型、可信度与状态。<br><sub>FR-010</sub> 维护正式关系及其类型、说明、状态和建立时间。<br><sub>FR-011</sub> 将线索关联到已有档案，并在核验后转成正式关系。<br><sub>FR-012</sub> 查看关系强度与预警，通过图谱和分析工作台探索关系。 |
| **拜访跟进** | <sub>FR-013</sub> 维护拜访时间、地点、参与人、主题、反馈、成效和附件。<br><sub>FR-014</sub> 跟踪拜访状态与记录阶段，保存评估和后续安排。 |
| **协同任务与日志** | <sub>FR-015</sub> 创建、分派、更新和完成任务，维护负责人、期限和进展。<br><sub>FR-016</sub> 记录维护与审计日志，按人员、对象和模块查询。 |
| **多维检索** | <sub>FR-017</sub> 跨人物、关系、拜访和日志统一检索。<br><sub>FR-018</sub> 组合使用关键词、单位、部门、类型及时间筛选。<br><sub>FR-019</sub> 对结果排序、分页，并按权限导出 CSV 或 JSON。 |
| **统计报表** | <sub>FR-020</sub> 查看总览或专项报表，按周期、组织、类型和状态筛选。<br><sub>FR-021</sub> 从图表或汇总分区下钻，核对相关业务记录。<br><sub>FR-022</sub> 对报表明细排序、分页并按权限导出。 |
| **系统管理** | <sub>FR-023</sub> 管理用户、重置密码、分配主角色与可选角色。<br><sub>FR-024</sub> 管理角色，配置角色对应的菜单权限和业务动作权限。<br><sub>FR-025</sub> 维护基础设置、业务配置和界面配置。<br><sub>FR-026</sub> 将系统管理入口及操作限定在管理员角色。 |

**非功能需求**涵盖五类：角色与服务端访问控制、分页及服务端统计、单一首页和一致的筛选导出交互、前后端职责分层，以及权限与报表维度扩展。

## 目前已交付

| 交付物 | 现有成果 |
| --- | --- |
| **CRM 工作台** | 档案、图谱、拜访计划、任务、检索、报表和角色管理，可沿对象 A 的演示记录完成一次交接。 |
| **v1.0.0 发布制品** | 包含前端静态资源、后端可执行 JAR、数据库迁移、部署样例和运维手册。已核对压缩包 SHA-256，以及发布目录中 87 个文件的清单校验。 |
| **验收记录** | v1.0.0 历史验收记录包含生产构建、前端单测 13/13、Chromium 回归 2/2、Java 测试 5/5，以及独立空库迁移复验。 |

生产上线以目标环境的权限、备份恢复、告警和现场验收为准。[查看交付清单与验收明细](docs/technical-delivery.md#交付与验收)

## 界面演示

从「对象 A」的档案开始，查一段关系、安排和记录拜访，再把下一步交给负责人。以下 15 张截图均来自程序实拍，使用虚构演示数据。点击图片可看原图。

### 查找人物与关系

用单位、职务等信息确认对象 A 的身份。图谱以 A 为起点，逐段显示 A 经 B 到 E 的关系路径，方便对照记录。

<table>
<tr>
<td width="50%" valign="top">
<strong>人物档案与检索</strong><br>
<a href="screenshots/03-contact-directory.png"><img src="screenshots/03-contact-directory.png" alt="按关键词定位人物并查看档案列表" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>人物档案详情</strong><br>
<a href="screenshots/07-profile-detail.png"><img src="screenshots/07-profile-detail.png" alt="人物档案详情界面" width="100%"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>关系图谱</strong><br>
<a href="screenshots/01-relationship-network.png"><img src="screenshots/01-relationship-network.png" alt="关系图谱画布和当前对象的直接关系" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>关系路径分析</strong><br>
<a href="screenshots/02-network-analysis.png"><img src="screenshots/02-network-analysis.png" alt="对象 A 经对象 B 到对象 E 的两跳路径" width="100%"></a>
</td>
</tr>
</table>

### 拜访与协同跟进

在日历中安排拜访，在详情里核对沟通结果和后续计划。事项需要交办时，可到协同模块看负责人、期限及进展。

<table>
<tr>
<td width="50%" valign="top">
<strong>拜访跟进列表</strong><br>
<a href="screenshots/05-visit-follow-up.png"><img src="screenshots/05-visit-follow-up.png" alt="计划和已完成拜访的状态、效果评分与后续计划" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>拜访日历</strong><br>
<a href="screenshots/08-visit-calendar.png"><img src="screenshots/08-visit-calendar.png" alt="拜访安排的日历视图" width="100%"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>拜访详情</strong><br>
<a href="screenshots/09-visit-detail.png"><img src="screenshots/09-visit-detail.png" alt="拜访记录及其详情界面" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>协同任务</strong><br>
<a href="screenshots/06-collaboration.png"><img src="screenshots/06-collaboration.png" alt="协同任务列表显示负责人、期限和进度" width="100%"></a>
</td>
</tr>
</table>

**任务详情**

<a href="screenshots/10-task-detail.png"><img src="screenshots/10-task-detail.png" alt="单个协同任务的详情界面" width="690"></a>

### 检索、报表与权限

从首页工作台回看进度，用检索定位业务记录，从报表核对授权明细。管理员可以设置角色，并通过操作日志回查变更。

<table>
<tr>
<td width="50%" valign="top">
<strong>首页工作台</strong><br>
<a href="screenshots/04-workbench.png"><img src="screenshots/04-workbench.png" alt="首页工作台中的拜访趋势、待办和预警" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>跨对象检索</strong><br>
<a href="screenshots/12-unified-search.png"><img src="screenshots/12-unified-search.png" alt="多维统一检索界面" width="100%"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>统计报表总览</strong><br>
<a href="screenshots/13-report-overview.png"><img src="screenshots/13-report-overview.png" alt="统计报表指标与汇总视图" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>报表下钻明细</strong><br>
<a href="screenshots/14-report-drilldown.png"><img src="screenshots/14-report-drilldown.png" alt="从统计汇总打开业务记录明细" width="100%"></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong>角色与权限</strong><br>
<a href="screenshots/15-system-roles.png"><img src="screenshots/15-system-roles.png" alt="系统管理中的角色和权限界面" width="100%"></a>
</td>
<td width="50%" valign="top">
<strong>操作日志</strong><br>
<a href="screenshots/11-audit-log.png"><img src="screenshots/11-audit-log.png" alt="协同维护模块中的系统操作日志" width="100%"></a>
</td>
</tr>
</table>

[打开 15 张高清截图与逐图说明](docs/screenshots.md)

## 技术路线

| 层次 | 用什么 | 怎样实现关键流程 |
| --- | --- | --- |
| 工作台 | Vue 3、Vite、Element Plus、ECharts | 档案与关系转为图谱节点和连线。查询从起点逐层向外找，按最少跳数展示路径及每段关系。 |
| 业务服务 | Java 17、Spring Boot、RuoYi、MyBatis | 使用记录标识关联人物、拜访和任务。服务端分别校验动作权限和记录范围。 |
| 数据与会话 | MySQL 8、Redis、Flyway | 保留业务记录与审计日志，管理登录会话，并按版本升级数据库结构。 |
| 构建与验证 | Vitest、Playwright、Java 自动化测试 | 覆盖主要业务校验与界面回归，前后端分别构建并生成可校验的制品。 |

[看架构图与实现细节](docs/technical-delivery.md#技术路线) · [读产品取舍和验收用例](docs/product-case.md)

## 方案图解

<a href="diagrams/01-customer-journey.png"><img src="diagrams/01-customer-journey.png" alt="从维护专员查档、参与人记录拜访到负责人分派和接手人复查的流程" width="780"></a>

从业务流程、系统交互和验收三个角度查看方案。

<details>
<summary>需求映射、业务对象与核心流程 · 5 张</summary>

**需求与能力映射**

<a href="diagrams/02-requirement-map.png"><img src="diagrams/02-requirement-map.png" alt="五类客户需求与对应能力" width="436"></a>

**业务对象关系**

<a href="diagrams/11-domain-model.png"><img src="diagrams/11-domain-model.png" alt="人物档案与关系、线索、拜访、任务和审计日志的关联" width="780"></a>

**档案查重与合并**

<a href="diagrams/03-profile-dedup.png"><img src="diagrams/03-profile-dedup.png" alt="疑似重复、人工确认、核对影响、取消或合并的流程" width="318"></a>

**线索核验与关系建立**

<a href="diagrams/04-clue-confirmation.png"><img src="diagrams/04-clue-confirmation.png" alt="待核实线索与正式关系的处理流程" width="391"></a>

**拜访与后续事项**

<a href="diagrams/05-visit-lifecycle.png"><img src="diagrams/05-visit-lifecycle.png" alt="安排、记录、完成拜访后分流到回访、协作或归档的流程" width="559"></a>

</details>

<details>
<summary>路径查询、跨部门协作与数据权限 · 4 张</summary>

**关系路径查询时序**

<a href="diagrams/06-path-sequence.png"><img src="diagrams/06-path-sequence.png" alt="路径查询的起点、终点、有路径和无路径时序" width="764"></a>

**跨部门任务分派时序**

<a href="diagrams/07-cross-team-sequence.png"><img src="diagrams/07-cross-team-sequence.png" alt="分派、获取任务摘要与更新进度的时序" width="780"></a>

**动作权限与数据范围**

<a href="diagrams/08-access-decision.png"><img src="diagrams/08-access-decision.png" alt="操作权限与记录范围双重判断" width="434"></a>

**从检索和汇总核对明细**

<a href="diagrams/09-search-drilldown.png"><img src="diagrams/09-search-drilldown.png" alt="在授权范围内检索、从汇总下钻、按权限导出的流程" width="418"></a>

</details>

<details>
<summary>验收路径与度量口径 · 2 张</summary>

**验收路径**

<a href="diagrams/10-acceptance.png"><img src="diagrams/10-acceptance.png" alt="主流程、异常场景和权限的验收方式" width="670"></a>

**度量口径**

<a href="diagrams/12-measurement.png"><img src="diagrams/12-measurement.png" alt="查找用时、待办可追踪率和越权通过数" width="760"></a>

</details>

[查看全部 12 张流程与时序图](docs/diagrams.md)

---

[界面图集](docs/screenshots.md) · [产品案例](docs/product-case.md) · [面试讲解](docs/walkthrough.md) · [完整交付说明](docs/technical-delivery.md)

本仓库公开项目文档、流程图和脱敏界面。程序源码为私有。

## 合作与内推

产品合作、项目交流与岗位内推，请联系 [wanlann93@gmail.com](mailto:wanlann93@gmail.com)。
