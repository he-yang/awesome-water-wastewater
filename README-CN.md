# awesome-water-wastewater

水与废水处理相关应用精选清单

[English](README.md) | [简体中文](README-CN.md)

## 污泥模型

* [**活性污泥模型 (Activated-Sludge-Models)**](https://github.com/wwtmodels/Activated-Sludge-Models) 由隆德大学与丹麦技术大学合作开发的活性污泥模型实现。
    1. 在 BSM1 中实现的 ASM1、ASM2d 与 ASM3
    2. 在 BSM1 中实现的 ASM1、ASM2d 与 ASM3（含 pH 计算）

* [**pyADM1**](https://github.com/CaptainFerMag/PyADM1) 厌氧消化 1 号模型（ADM1）的 Python 实现

* [**ADM1F**](https://github.com/lanl/ADM1F) 厌氧消化 1 号模型（ADM1）是一个描述厌氧消化（AD）中关键生化反应化学计量与动力学的数学模型。厌氧消化 1 号模型快速版（ADM1F）是该模型的 C++ 版本，在计算效率上优于其 Matlab/Simulink 前身。我们将该版本称为 Anaerobic Digestion Model 1 Fast（ADM1F）。

* [**QSDsan**](https://github.com/QSD-Group/QSDsan) QSDsan 是一个开源、社区主导的平台，用于卫生与资源回收系统的定量可持续设计（QSD）。该平台基于 Python 构建，集成过程建模、系统仿真、技术经济分析（TEA）与生命周期评价（LCA），以支持对新兴技术的透明、可复现和全面的评估。借助 BioSTEAM，平台提供模块化、可扩展的工具，用于比较处理工艺配置、评估资源回收机会，并分析能源、成本与可持续性之间的权衡。平台内置一系列单元操作与系统，包括常用的处理工艺和生物动力学模型。这些能力支持推进可持续水资源管理与循环资源回收的早期技术研发、开发与部署（RD&D）。所有基于 QSDsan 开发的系统都包含在 EXPOsan（卫生与资源回收系统展示）包中。

## 水处理模型
* [**离子交换模型 (Ion Exchange Model)**](https://github.com/USEPA/Water_Treatment_Models/tree/master/IonExchangeModel) 用于固定床离子交换（IX）柱的均相表面扩散模型（HSDM）与孔隙表面扩散模型（PSDM）

* [**孔隙与表面扩散模型 (PSDM)**](https://github.com/USEPA/Water_Treatment_Models/tree/master/PSDM) 由 AdDesignS™（来自环境技术设计选项工具 ETDOT）的 Fortran 版本转换而来的 Python 实现

* [**WaterTAP**](https://github.com/watertap-org/watertap) WaterTAP 是由美国国家水创新联盟（NAWI）资助的项目，旨在创建一个开源的水处理模型库，与先进的过程系统工程工具 IDAES 平台兼容。

* [**tidywater**](https://github.com/BrownandCaldwell-Public/tidywater) Tidywater 以标准格式集成了已发表的水化学和经验模型。其模块化函数可用于构建自定义、全面的饮用水处理工艺。函数设计为可在 tidyverse 工作流中使用。

## 水力
* [**EPANET**](https://github.com/OpenWaterAnalytics/EPANET) EPANET 是用于模拟给水管网水力与水质行为的工业标准程序。

* [**epanet-js**](https://github.com/modelcreate/epanet-js) 用于给水管网建模，可在浏览器或 Node.js 环境中使用。使用编译为 WebAssembly 的 OWA-EPANET 工具包，并提供 JavaScript 和 TypeScript 绑定。

* [**EPANET-MSX**](https://github.com/USEPA/EPANETMSX) EPANET 的多物种扩展（EPA 2.0 版），支持给水管网中任意相互作用的化学/生物多物种的对流、弥散与反应运移建模。

* [**EPyT (EPANET Python 工具包)**](https://github.com/OpenWaterAnalytics/EPyT) EPANET-MSX 2.0 是一款免费软件程序，可用于对涉及多组分的水质问题进行建模。

* [**WNTR**](https://github.com/USEPA/WNTR) 与 EPANET 兼容的 Python 包，用于在灾害场景下模拟与分析给水管网。

* [**ORD 雨水管理模型求解器 (Stormwater-Management-Model Solver)**](https://github.com/USEPA/Stormwater-Management-Model) 动态水文-水力水质模拟模型

* [**PySWMM**](https://github.com/OpenWaterAnalytics/PySWMM) SWMM 的 Python 封装

## 地下水

* [**MODFLOW 6**](https://github.com/MODFLOW-ORG/modflow6) USGS（美国地质调查局）模块化水文模型，用于地下水流动（GWF）与溶质运移（GWT）模拟，是地下水建模的国际标准。

* [**FloPy**](https://github.com/modflowpy/flopy) 用于构建、运行与后处理 MODFLOW 系列地下水模型的 Python 包，支持 MODFLOW 6、MODFLOW-2005、MODFLOW-NWT、MT3DMS、SEAWAT 与 MODPATH。

## 流域

* [**SWAT+**](https://github.com/swat-model/swatplus) 土壤与水质评估工具 Plus（SWAT+）是由美国农业部农业研究局（USDA-ARS）与德州 A&M AgriLife Research（德州 A&M 大学系统的一部分）联合开发的开源模型。科罗拉多州立大学等也参与了模型贡献。SWAT+ 是一个小流域到河流盆地尺度的模型，用于模拟地表水和地下水的质量与数量，并预测土地利用、土地管理实践和气候变化的环境影响。SWAT 广泛应用于评估水土流失防治、非点源污染控制和流域区域管理。

## 设计工具

* [**环境技术设计选项工具 (ETDOT)**](https://github.com/USEPA/Environmental-Technologies-Design-Option-Tool) 为工程师提供评估与设计颗粒活性炭或离子交换树脂去除饮用水和废水中污染物（含 PFAS）系统能力的软件模型
    1. Windows 版吸附设计软件 (AdDesignS) 1.0 版
    2. 高级氧化工艺软件 (AdOx) 1.0.2 版
    3. 曝气系统分析程序 (ASAP) 1.0 版
    4. 生物滤池设计软件 1.0.27 版
    5. 用于粉末活性炭建模的连续流孔隙表面扩散模型
    6. 染料示踪研究程序 (DyeStudy) 1.0.0 版
    7. 城市污水处理厂中挥发性有机物归宿预测软件 (FaVOr) 1.0.11 版
    8. 离子交换设计软件 (IonExDesign) 1.0.0 版
    9. 物理性质估算软件 (StEPP) 1.0 版

## 数据库

* [**CompTox 化学物质仪表盘**](https://comptox.epa.gov/dashboard/) 可检索 1,200,059 种化学物质
* [**饮用水可处理性数据库 (TDB)**](https://www.epa.gov/water-research/drinking-water-treatability-database-tdb) 提供用于控制污染物的处理工艺信息
