# 基于SpringBoot+Vue的实验室管理系统的设计与实现

**项目编号** `A-115`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-115，基于SpringBoot+Vue的实验室管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于B/S架构的高校实验室管理系统，采用Spring Boot + MyBatis作为后端框架，Vue3 + Element Plus作为前端框架，MySQL作为数据库。系统支持管理员、教师、学生三种角色，实现实验室与设备的实时管理、预约流程自动化、使用数据可视化等功能。

为管理员提供用户、仪表盘、菜单、借阅、预约、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统最高权限，管理所有模块，包括用户管理、实验室管理、设备管理、审批等。
- **教师**　可预约实验室、借用设备、管理课程安排、提交维修报修等。
- **学生**　可预约实验室、借用设备、查看课程安排、查看公告等。
- **编辑角色**　修改角色名称和描述。

#### 核心功能

- **用户注册**　支持学生和教师注册，填写基本信息，管理员审核后生效。

**用户管理（管理员）**

- **用户列表**　分页展示所有用户，支持按角色、姓名、学号/工号搜索。
- **新增用户**　管理员可直接新增用户并分配角色。
- **编辑用户**　修改用户基本信息和角色。

**菜单管理（管理员）**

- **菜单列表**　树形结构展示所有菜单。
- 菜单根据角色权限动态获取。

**实验室信息管理（管理员）**

- **实验室列表**　分页展示所有实验室，支持按名称、位置、状态搜索。
- **新增实验室**　录入实验室名称、位置、容量、设备配置、负责人、图片、状态等。
- **实验室状态管理**　空闲/使用中/维护中。

**设备信息管理（管理员）**

- **设备列表**　分页展示所有设备，支持按名称、类型、状态、所属实验室搜索。
- **新增设备**　录入设备名称、型号、类型、数量、购入日期、所属实验室、图片、状态等。
- **设备状态管理**　正常/维修中/报废。

**设备借用管理**

- **借用申请**　教师/学生提交设备借用申请（设备、数量、借用时间、归还时间、用途）。
- **借用审批**　管理员审批借用申请（通过/驳回）。
- **借用记录**　查看所有借用记录，支持分页和搜索。
- **设备归还**　借用者确认归还，管理员确认接收。

**实验室预约**

- **提交预约**　教师/学生选择实验室、预约时间段、用途，提交预约申请。
- **预约审批**　管理员审批预约申请（通过/驳回），可添加审批意见。
- **我的预约**　查看个人预约记录和状态。
- **预约列表**　管理员查看所有预约记录，支持分页和搜索。
- **取消预约**　用户可取消未审批的预约。

**预约冲突检测**

系统自动检测预约时间是否与已有预约冲突。冲突时给出提示，避免资源分配冲突。

- **课程列表**　分页展示所有课程，支持按名称、教师、学期搜索。

**报修管理**

- **报修列表**　分页展示所有报修记录，支持按状态搜索。
- **报修处理**　管理员处理报修申请（指派维修、完成维修）。
- **报修状态跟踪**　待处理/处理中/已完成。

**耗材信息管理（管理员）**

- **耗材列表**　分页展示所有耗材，支持按名称、类型搜索。
- **库存预警**　库存低于阈值时提醒。

**耗材领用**

- **领用审批**　管理员审批领用申请。
- **领用记录**　查看所有领用记录。

**公告管理（管理员）**

- **公告列表**　分页展示所有公告。
- **发布公告**　录入公告标题、内容、发布时间。

实验室使用率统计图（柱状图）。

**操作日志（管理员）**

- **日志列表**　分页展示系统操作日志。
- 记录关键操作（登录、数据增删改等）。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/02.jpg)

[![演示视频 02:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-115/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-115」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
