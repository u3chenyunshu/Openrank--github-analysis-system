# GitHub生态智能分析平台


## 项目简介
本项目基于GitHub2020年1月份的日志数据，通过Python进行多维度数据分析，并使用开源工具集DataEase构建了专业的数据可视化大屏，用于洞察开源社区的协作模式和发展趋势，实现GitHub生态智能分析平台的搭建。

## 已完成功能
1. **数据预处理模块**
   - 数据加载与清洗
   - 时间特征提取
   - 用户类型识别（Bot vs Human）

2. **八大分析模块**
   - 时间活动热力图分析
   - 仓库创建排行榜
   - 创建类型分布分析
   - Bot与用户对比分析
   - 每日创建趋势分析
   - 协作网络分析
   - 协作效率分析
   - 活动明细表生成

3. **DataEase可视化大屏**
   - 创建类型分布（环形图）
   - Bot vs Human对比（对称条形图）
   - 时间活动热力图
   - 仓库排行榜（基础柱状图）
   - 每日创建趋势（面积图）
   - 协作网络（桑基图）
   - 协作效率（散点图）
   - 活动明细表

## 技术栈
- **数据处理**: Python 3, Pandas, NumPy
- **可视化**: DataEase教学实训平台
- **数据源**: GitHub 2020 年 1 月份的日志数据（2020_01_log.csv）

## 项目结构

GitHub_Ecosystem_Analysis_Project/
│
├── README.md                              
│
├── requirements.txt                       
│   pandas>=1.5.0
│   numpy>=1.24.0
│
├── src/                                   
│   └── github_creation_analysis.py        
│
├── data/                                  
│   ├── input/
│   │   └── 2020_01_log.csv               
│   └── output/
│       ├── 01_time_heatmap.csv
│       ├── 02_repo_ranking.csv
│       ├── 03_type_distribution.csv
│       ├── 04_user_comparison.csv
│       ├── 05_daily_trends.csv
│       ├── 06_collaboration_network.csv
│       ├── 07_collaboration_efficiency.csv
│       └── 08_activity_details.csv
│      
│
└── [点击此处访问DataEase网站](https://student.dataease2.fit2cloud.com/)

## 安装和使用说明

### 1. 环境准备

```bash
pip install pandas numpy
```

### 2. 运行分析程序

```bash
cd GitHub_Ecosystem_Analysis_Project
python src/github_creation_analysis.py
```

### 3. 查看输出结果
分析完成后，您将在`data/output/`目录下看到8个CSV文件：
- `01_time_heatmap.csv` - 时间热力图数据
- `02_repo_ranking.csv` - 仓库排行榜数据
- `03_type_distribution.csv` - 创建类型分布数据
- `04_user_comparison.csv` - 用户对比数据
- `05_daily_trends.csv` - 每日趋势数据
- `06_collaboration_network.csv` - 协作网络数据
- `07_collaboration_efficiency.csv` - 协作效率数据
- `08_activity_details.csv` - 活动明细数据

### 4. DataEase大屏部署步骤
1. 登录DataEase教学实训平台
2. 创建新的数据大屏项目
3. 依次导入8个CSV文件作为数据源
4. 选择模板配置各个图表组件
5. 调整布局和样式，保存并发布

## 数据分析流程
基于您已有的Python代码和DataEase大屏截图，我为您设计一个完全基于您已完成工作的提交方案，不添加未实现的内容。
第一部分：代码压缩包结构
压缩包内容结构
GitHub_Ecosystem_Analysis_Project/
│
├── README.md                              # 项目说明文档
│
├── requirements.txt                       # Python依赖文件
│   pandas>=1.5.0
│   numpy>=1.24.0
│
├── src/                                   # 源代码
│   └── github_creation_analysis.py        # 您的完整代码文件
│
├── data/                                  # 数据目录
│   ├── input/
│   │   └── 2020_01_log.csv               # 原始数据
│   └── output/
│       ├── 01_time_heatmap.csv
│       ├── 02_repo_ranking.csv
│       ├── 03_type_distribution.csv
│       ├── 04_user_comparison.csv
│       ├── 05_daily_trends.csv
│       ├── 06_collaboration_network.csv
│       ├── 07_collaboration_efficiency.csv
│       ├── 08_activity_details.csv
│       └── dataease_config_guide.txt
│
├── screenshots/                           # 截图目录
│   └── dataease_dashboard.png            # 您的DataEase大屏截图
│
└── docs/                                  # 文档目录
    └── dataease_setup_guide.md           # DataEase配置说明
README.md 内容（基于您实际完成的工作）
# GitHub生态智能分析平台

## 项目简介
本项目基于2020年1月GitHub创建活动数据，通过Python进行多维度数据分析，并使用DataEase构建了专业的数据可视化大屏，用于洞察开源社区的协作模式和发展趋势。

## 已完成功能
1. **数据预处理模块**
   - 数据加载与清洗
   - 时间特征提取
   - 用户类型识别（Bot vs Human）

2. **八大分析模块**（已完成并生成CSV文件）
   - 时间活动热力图分析
   - 仓库创建排行榜
   - 创建类型分布分析
   - Bot与用户对比分析
   - 每日创建趋势分析
   - 协作网络分析
   - 协作效率分析
   - 活动明细表生成

3. **DataEase可视化大屏**
   - 创建类型分布（环形图）
   - Bot vs Human对比（柱状图）
   - 时间活动热力图
   - 仓库排行榜（条形图）
   - 每日创建趋势（折线图）
   - 协作网络（桑基图）
   - 协作效率（散点图）
   - 活动明细表



完整的许可证条款请查看 [LICENSE](LICENSE) 文件。

## 联系信息
如有问题或建议，请通过项目仓库的Issues页面反馈。
