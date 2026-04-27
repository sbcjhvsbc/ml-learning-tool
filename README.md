# 🤖 机器学习算法可视化交互学习平台  
**Interactive Machine Learning Visualization Tool**

> 🎯 面向零基础学习者的机器学习可视化教学工具  
> An interactive visualization tool designed for beginners to understand machine learning intuitively.

---

## 📌 项目简介 | Introduction

本项目是一个基于 **Python + Gradio + scikit-learn** 开发的机器学习可视化学习平台。  
通过“参数调节 + 实时图像反馈”的方式，将抽象的机器学习算法转化为直观、可操作的学习体验。

This project is an interactive machine learning learning platform built with **Python, Gradio, and scikit-learn**.  
It transforms abstract algorithms into intuitive visual experiences through parameter tuning and real-time visualization.

---

## ✨ 核心特点 | Key Features

- 🎮 **交互式学习（Interactive Learning）**  
  调整参数，实时观察模型变化（Adjust parameters and observe results instantly）

- 📊 **多算法支持（Multiple Algorithms）**  
  分类、回归、降维（Classification, Regression, PCA）

- 📉 **可视化展示（Visualization）**  
  决策边界、拟合曲线、降维效果

- 🧠 **知识讲解 + 测评（Learning + Quiz）**  
  内置算法解释与知识小测试

- 👶 **零基础友好（Beginner-Friendly）**  
  无需编程基础即可使用

---

## 🧩 功能模块 | Modules

### 📊 分类算法实验室
- Logistic回归  
- KNN  
- 决策树  
👉 可调参数：K值、树深、正则化系数  
👉 展示决策边界变化

---

### 📈 回归算法实验室
- 线性回归  
- Ridge / Lasso  
- 随机森林  
👉 展示拟合曲线与误差对比  
👉 理解过拟合与正则化

---

### 🔍 PCA降维实验室
- 3D → 2D 可视化  
- 方差解释率分析  
👉 直观理解降维原理

---

### 🏆 算法对比模块
- 多模型性能对比  
- 自动识别最佳模型  

---

### 📝 知识测评
- 选择题互动  
- 即时反馈解析  

---

## 🚀 快速开始 | Getting Started

### 1️⃣ 环境准备
```bash
pip install gradio numpy matplotlib scikit-learn pillow
