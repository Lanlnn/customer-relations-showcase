<h1 align="center">关系维护型客情管理系统</h1>

<p align="center">
  <strong>Customer Relations CRM</strong><br>
  从查找联系人、了解关系，到拜访后的分工与跟进。
</p>

<p align="center">
  <a href="#跟着一次拜访看系统">场景演示</a> ·
  <a href="docs/design.md">设计取舍</a> ·
  <a href="docs/requirements.md">功能需求</a> ·
  <a href="docs/screenshots.md">界面导览</a> ·
  <a href="docs/walkthrough.md">讲解提纲</a>
</p>

<p align="center">
  <a href="screenshots/01-relationship-network.png">
    <img src="screenshots/01-relationship-network.png" alt="关系图谱工作台，左侧展示人物及关系，右侧展示当前对象的档案和直接关系" width="840">
  </a>
</p>

## 为什么做这个项目

在政企客情维护场景里，一次拜访可能由不同同事筹备、参与和复盘。接手的人通常要回答三个问题：**这次找谁？团队里有哪些可核对的关系？上次聊完，谁来负责下一步？** 当资料分散在表格、聊天记录和个人笔记里，这三个问题往往需要重新问一遍。

系统以人物档案为入口，把关系、沟通记录和后续任务留在同一个工作流程里。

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

## 设计取舍

| 设计决定 | 对工作流程的影响 |
| --- | --- |
| **图谱浏览与详情核对同时进行** | 画布保留关系全貌，侧栏跟随选中人物。优先显示直接关系，用层级和类型筛选控制密度。 |
| **关系线索经过核验再转成正式关系** | 记录来源、可信度和状态。路径分析展示每一跳，方便使用者核对图上的连接。 |
| **拜访记录沟通，任务记录责任** | 拜访页填写反馈和下一步计划，任务页跟踪负责人、期限和完成进展。 |
| **按角色和具体记录授权** | 角色决定可执行的操作。跨部门协作者可查看获分配的事项及所需人物摘要。 |

[阅读设计说明与权限边界](docs/design.md)

## 功能需求

需求覆盖登录与工作台、人物档案、关系网络、拜访跟进、协同任务与日志、多维检索、统计报表和系统管理。详细清单记录了 26 条编号需求、六类用户职责及验收关注点。

[查看功能需求清单](docs/requirements.md)

---

本仓库公开项目文档与界面截图。截图中的人物、单位和业务记录为虚构演示数据，项目源码为私有。
