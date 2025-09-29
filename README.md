# Prism Analyzer 🎮🔬

[![Python Version](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/status-in%20development-orange.svg)]()

**Prism Analyzer 是一个游戏市场多模态洞察引擎。它通过融合分析玩家社区情绪、直播热度与核心游戏指标，旨在从复杂的数据中提取真正有价值的业务洞察。**

---

*Read this in other languages: [English](README.en.md), [中文](README.md)*

![Project Demo GIF]([这里替换成你的项目GIF或截图链接])

## 核心理念：数据无法讲述完整的故事，但洞察可以

在游戏行业，单纯的玩家数量 (CCU) 或收入排名只是冰山一角。一个版本更新是成功还是失败？一次社区活动反响如何？什么样的直播内容最能吸引观众？这些问题的答案隐藏在海量的、非结构化的数据之中。

**Prism Analyzer** 的诞生就是为了解决这个问题。它不仅仅是收集数据，更是通过 AI 技术，将**玩家的“情绪”**、**直播的“热度”**和**游戏的“表现”**这三个维度的数据关联起来，让开发者和运营者能真正“看懂”市场脉搏。

## 主要功能 ✨

* **📈 多源数据管道**: 自动从 Steam 采集海量玩家评论，并从 Twitch API 获取直播热度 (观众人数 CCV) 和直播画面快照。
* **🧠 NLP 情感分析**: 集成 Hugging Face `transformers` 模型，对数以万计的中英文玩家评论进行情感打分，量化社区情绪的起伏。
* **👁️ CV 视觉初探**: 使用 OpenCV 对直播画面进行初步分析，尝试识别游戏UI、战斗场景等不同内容，为探索“内容-热度”关联性提供数据基础。
* **🔗 洞察关联引擎**: 将处理后的多模态数据（情绪分数、视觉标签、CCV等）在数据库中进行关联，揭示“版本更新后社区情绪变化”等深层模式。
* **📊 交互式数据看板**: 基于 Streamlit 和 FastAPI 构建，提供一个简洁的 Web 界面，让用户可以直观地探索和分析数据结果。

## 技术栈 🛠️

* **后端 & 数据处理**: `Python` `Pandas` `PostgreSQL`
* **AI / ML**: `Hugging Face Transformers` `OpenCV`
* **数据采集**: `Requests` `BeautifulSoup`
* **API & 前端看板**: `FastAPI` `Streamlit`
* **容器化**: `Docker`

## 工作流程 🚀
采集 (Collect): 多个独立的 Python 脚本作为数据采集器，通过定时任务从 Steam (玩家评论) 和 Twitch (直播数据)  等公开渠道抓取原始数据。


存储 (Store): 所有采集到的结构化和非结构化数据，被统一存入 PostgreSQL 数据库中，为后续的分析和处理提供一个稳定、单一的数据源。


分析 (Analyze): 核心分析管道读取数据库中的原始数据，调用 Hugging Face transformers (用于NLP情感分析)  和 

OpenCV (用于CV图像分析) 等AI模型库进行深度处理，并将分析结果（如情绪分数、内容标签）写回数据库。

展示 (Present): FastAPI 将最终的分析结果以高性能的 RESTful API 形式暴露出来。Streamlit 构建的前端数据看板则调用这些 API，将复杂的洞察以交互式图表的形式清晰地呈现给用户。
