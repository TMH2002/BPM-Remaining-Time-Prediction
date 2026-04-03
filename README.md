# 🎯 BPM-RTP: Business Process Management - Remaining Time Prediction

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch 2.0+](https://img.shields.io/badge/PyTorch-2.0+-red.svg)](https://pytorch.org/)

一个**完整的深度学习框架**，用于预测业务流程（BPM）的**剩余执行时间**。基于BPIC系列数据集构建。

## ✨ 核心特性

- ✅ **时空注意力机制** - 捕捉流程中的时间依赖和活动交互
- ✅ **分层递进式解码器** - 多任务学习框架
- ✅ **业务感知损失函数** - 低估和高估的非对称成本
- ✅ **不确定性估计** - 提供置信区间
- ✅ **在线自适应学习** - 完成的流程实例实时反馈
- ✅ **对抗鲁棒性测试** - 5种异常场景测试

## 🚀 快速开始

### 1️⃣ 环境安装

```bash
git clone https://github.com/TMH2002/BPM-Remaining-Time-Prediction.git
cd BPM-Remaining-Time-Prediction

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

### 2️⃣ 准备数据

下载BPIC数据集并放到data目录

### 3️⃣ 快速训练

```bash
python main.py --config_path configs/config.yaml
```

## 📁 项目结构

- configs/ - 配置文件
- data/ - 数据处理模块
- models/ - 模型架构
- losses/ - 损失函数
- training/ - 训练模块
- evaluation/ - 评估模块
- experiments/ - 实验脚本
- scripts/ - 工具脚本
- notebooks/ - Jupyter笔记本

## 📝 许可证

MIT License

## 🤝 联系方式

Author: TMH2002