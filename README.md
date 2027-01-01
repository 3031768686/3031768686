<div align="center">

<img src="https://avatars.githubusercontent.com/u/181553883?v=4" width="110" alt="Tensinger" />

# 朱添强 · Tensinger

**AI Infra · 大模型推理优化 · 昇腾算子 / 端侧部署**

把算子、访存和流水线压到硬件极限，让模型在真实设备上跑得更快。

<br />

![Focus](https://img.shields.io/badge/Focus-AI%20Infra%20%7C%20LLM%20Inference-1F5FAD?style=for-the-badge)
![Ascend](https://img.shields.io/badge/Ascend%20910B-Ascend%20C-DC2626?style=for-the-badge)
![Edge](https://img.shields.io/badge/Edge%20LLM-RK3576%20%7C%20RKLLM-0F766E?style=for-the-badge)

<br />

[![Email](https://img.shields.io/badge/3031768686%40qq.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:3031768686@qq.com)
[![GitHub](https://img.shields.io/badge/GitHub-3031768686-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/3031768686)
![Location](https://img.shields.io/badge/Zhengzhou%20%C2%B7%20ZZU-0EA5E9?style=flat-square&logo=googlemaps&logoColor=white)

</div>

---

## 👋 关于我

- 🎓 **郑州大学（211）** 物联网工程本科，2027 届
- 🔭 方向：**AI Infra / 大模型推理优化** —— 算子融合与访存优化、推理引擎执行优化、端侧 LLM 性能建模与部署
- 🧮 在 **昇腾 910B** 上做 Ascend C 算子微架构优化与 xLLM 推理优化；在 **RK3576** 上用 llama.cpp / RKLLM 完成从硬件实测到 NPU 加速的性能分析闭环
- 🏆 第十届华为 ICT 大赛中国总决赛挑战赛 **全国三等奖** · 全国大学生物联网设计竞赛 **全国一等奖**
- 💬 对推理系统的性能数字很较真：每个结论都要有 msprof / llama-bench / 微基准的实测数据支撑

---

## 🛠️ 技术栈

**推理与算子**

![Ascend C](https://img.shields.io/badge/Ascend_C-DC2626?style=flat-square)
![CANN](https://img.shields.io/badge/CANN-FF6A00?style=flat-square)
![Triton](https://img.shields.io/badge/Triton-6D28D9?style=flat-square)
![TileLang](https://img.shields.io/badge/TileLang-7C3AED?style=flat-square)
![vLLM](https://img.shields.io/badge/vLLM-2E7D32?style=flat-square)
![xLLM](https://img.shields.io/badge/xLLM-1F5FAD?style=flat-square)
![llama.cpp](https://img.shields.io/badge/llama.cpp-333333?style=flat-square)
![RKLLM](https://img.shields.io/badge/RKLLM-0F766E?style=flat-square)

**语言与工程**

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**端侧与硬件**

![RK3576](https://img.shields.io/badge/RK3576-2B6CB0?style=flat-square)
![RKNPU](https://img.shields.io/badge/RKNPU-0F766E?style=flat-square)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

---

## 🚀 代表项目

| 项目 | 做了什么 | 关键结果 |
| --- | --- | --- |
| **[10th-huawei-ict-competition](https://github.com/3031768686/10th-huawei-ict-competition)**<br>`Ascend C` `CANN` `Triton` `xLLM` | 昇腾 910B 上的算子与推理优化：Cholesky 算子微架构重构（32B 对齐行缓冲 + 双缓冲流水 + Axpy 融合）、xLLM 长上下文推理优化、Triton 大词表 Map-Reduce 融合采样、FlashInfer 算子迁移 | Cholesky 个人 **69.29 → 41.19 ms**，团队方案相对 baseline **28.9×**；融合采样 **86.6 → 3.9 ms（22.2×）**；支持单卡 **128k+** 上下文；算子迁移功能 **100% 对齐** |
| **[ai-infra-handson](https://github.com/3031768686/ai-infra-handson)**<br>`llama.cpp` `RK3576` `Roofline` | RK3576 边缘 LLM 推理性能分析闭环：自写 C/OpenMP Triad 带宽微基准，建立「权重 + KV → 每 token 字节 → 带宽下限 → 理论 tok/s」模型，完成线程 / 绑核 / 量化 / 上下文 / 连续批处理对照实验 | 识别 Qwen2.5-0.5B decode 为带宽受限（理论 21.94 / 实测 15.70~16.55 tok/s，效率 ~72–75%）；`-np 4` 连续批处理并发吞吐 **18.04 tok/s（+20~27%）** |
| **[rk3576-llm-lab](https://github.com/3031768686/rk3576-llm-lab)**<br>`RKLLM` `RKNPU` `Edge LLM` | DshanPi A1（RK3576）上部署轻量 LLM 的实操记录：llama.cpp 编译、量化模型跑通、线程调优、ctypes 直调 librkllmrt.so 上 NPU，每步保留命令、输出与踩坑 | RKLLM NPU vs CPU 基线：prefill **8.53 → 41.80 t/s（≈5×）**，decode **4.89 → 6.69~6.85 t/s（≈1.4×）** |
| **[huxin-cancer-screening](https://github.com/3031768686/huxin-cancer-screening)**<br>`FastAPI` `多模态推理` `嵌入式` | 「护馨」两癌筛查智能检测系统：RK3576 + Arduino 多模块检测终端（TCP 命令服务 + 串口协议调度泵 / 光源 / 电机 / 工业相机），FastAPI 部署 Janus-1.3B / VisualGLM-6B 多模态推理服务 | 全国大学生物联网设计竞赛 **全国一等奖**；项目后期接任队长，负责嵌入式控制、多模态推理接入与跨模块联调 |

> 其他项目：[qce-desktop](https://github.com/3031768686/qce-desktop) —— 把 NapCat + QQ Chat Exporter 的命令行流程封装成一键启动、扫码即用的 Electron 桌面客户端。

---

## 🏆 荣誉与认证

- 🥇 全国大学生物联网设计竞赛 · **全国一等奖**（2026.08）
- 🥉 第十届华为 ICT 大赛中国总决赛挑战赛 · **全国三等奖**（2026）
- 🥉 中国高校计算机大赛 · 网络技术挑战赛 · **全国三等奖**（2026.08）
- 🥉 中国大学生计算机设计大赛 · 省级三等奖（2026.05）
- 🥇 第七届「明石杯」微纳传感技术与智能应用赛 · 河南省一等奖（2026.08）
- 📜 昇腾 Ascend C 算子开发教程（中级）认证（2026.10）

---

## 📊 GitHub

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=3031768686&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&rank_icon=github" alt="GitHub Stats" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=3031768686&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=3031768686&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>

---

<div align="center">

*保持好奇，把每一个 ms 都花在刀刃上。*

</div>
