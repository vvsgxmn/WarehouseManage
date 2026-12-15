# 基于SpringBoot+Vue的仓储WMS管理系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向企业采购与仓储协同作业场景的仓储 WMS 管理系统，针对传统仓储管理依赖手工台账、单据流转跟踪难、货位账实不符及安全库存预警滞后等痛点，将采购申请、单据审核、收货上架、拣货出库、移库盘点与可视化库存监控整合于统一平台，构建“采购申请—单据审核—收货上架—拣货出库—盘点预警”的仓储作业闭环。

系统采用 Spring Boot + Vue 3 + TypeScript 前后端分离架构，基于 JWT 实现管理员、采购员与仓管员三端角色协同与权限隔离；支持货架库位精细化绑定、安全库存低量预警与盘点账实核销规则，并配备 ECharts 运营看板，适合作为毕业设计、课程设计与供应链仓储信息化实践参考。

## 主要功能模块

- **三角色认证与权限隔离**：支持管理员、采购员与仓管员统一登录，基于 JWT 令牌鉴权实现管理后台、采购工作台与仓储操作台的权限隔离
- **采购申请与退货流转**：采购员可发起采购入库申请与退货申请，关联供应商供货商品并实时跟踪单据审批与入库执行进度
- **单据审核与流程管控**：管理员在单据审核中心对采购入库、出库及退货单据进行合规核查与驳回审批，保障出入库作业规范受控
- **入库收货与出库拣货**：仓管员依据审核通过的入库单完成收货上架与库位绑定，同时支持销售或领用出库单的拣货核验与出库确认
- **移库调拨与库存盘点**：支持库位间商品移库调拨及周期性库存盘点作业，自动比对账实差异并生成盘盈盘亏库存调整记录
- **实时库存与货架网格图**：提供多维度实时库存台账查询与可视化货架网格视图，直观呈现各仓库及库位的商品存放分布与占用情况
- **安全库存与低库存预警**：支持为商品配置安全库存阈值，系统自动监测低库存状态并向管理员与采购员推送预警提示以便及时补货
- **基础主数据统一维护**：支持管理员集中管理仓库信息、库位编码、商品档案分类、客户供应商往来单位以及用户账号与系统公告
- **仓储运营可视化看板**：结合 ECharts 在仪表盘展示各角色待办指标、库存结构占比与出入库作业趋势，辅助企业仓储精细化决策

## 技术架构

- **后端**：Spring Boot 2.6.13 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3.4 + TypeScript + Vue Router + Pinia + Element Plus + Vite 5 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E7%99%BB%E5%BD%95%E9%A1%B5.png" alt="登录页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E9%87%87%E8%B4%AD%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="采购工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E4%BE%9B%E5%BA%94%E5%95%86%E5%95%86%E5%93%81%E6%9F%A5%E8%AF%A2.png" alt="供应商商品查询" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E4%BB%93%E7%AE%A1%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="仓管工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E5%85%A5%E5%BA%93%E6%94%B6%E8%B4%A7%E4%B8%8A%E6%9E%B6.png" alt="入库收货上架" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E5%AE%9E%E6%97%B6%E5%BA%93%E5%AD%98%E6%9F%A5%E8%AF%A2.png" alt="实时库存查询" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E8%B4%A7%E6%9E%B6%E7%BD%91%E6%A0%BC%E5%9B%BE.png" alt="货架网格图" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E5%8D%95%E6%8D%AE%E5%AE%A1%E6%A0%B8%E7%AE%A1%E7%90%86.png" alt="单据审核管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/warehousemanage/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
