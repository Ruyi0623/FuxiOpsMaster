<h1 align="center">伏羲 (Fuxi-OM)</h1>

<div align="center">

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Model Size](https://img.shields.io/badge/Parameters-3B-green)]()
[![ModelScope](https://img.shields.io/badge/魔搭-Fuxi--OM-blue)]((https://www.modelscope.cn/models/Ruyi0623/Fuxi-OM-1.0))

**面向服务器运维与自动化脚本生成的大型语言模型**  
*An LLM purpose‑built for server operations and automation scripting*

由 **星核网络工作室 (SparkCore)** 开发并开源

</div>

---

## 📌 项目简介

**伏羲 (Fuxi-OM)** 是星核网络工作室（SparkCore）推出的一款专门服务于服务器运维与自动化脚本开发的大型语言模型。  
模型深入学习了海量运维文档、Shell/Python/Ansible 脚本、云平台 API 手册以及真实生产环境下的排障案例，能够：

- 根据自然语言需求直接生成安全、可执行的运维脚本
- 对现有配置、日志进行分析并提出优化建议
- 模拟排障过程，辅助快速定位线上问题
- 支持交互式命令生成，无缝嵌入日常运维工作流

本项目为 Fuxi-OM 的**开源权重、推理代码与配套工具**，旨在降低自动化运维门槛，推动智能运维 (AIOps) 技术民主化。

---

## ✨ 特性

- **专为运维调优**：在基础语言模型之上进行了大规模运维领域持续预训练与指令微调，理解 `crontab`、`systemd`、`iptables`、`docker`、`k8s` 等核心概念
- **多语言脚本生成**：支持 Bash、PowerShell、Python、Ansible YAML、Terraform HCL 等
- **高安全性提醒**：生成的每条脚本均附带风险提示与权限说明，防止误操作（如 `rm -rf` 高危命令会显式警告）
- **交互式对话**：支持多轮对话，可逐步细化需求，例如“先写一个监控脚本，再帮我加上钉钉告警”
- **轻量化可选**：提供 4‑bit 量化和 GGUF 版本，可在普通服务器甚至树莓派上运行
- **本地化 & 可离线**：所有推理均在本地完成，无需将敏感运维数据上传至第三方

---

## 📥 模型下载

| 版本                | 参数量 | 下载链接                                                              | 备注                 |
|---------------------|--------|-----------------------------------------------------------------------|----------------------|
| Fuxi-OM-1.0     | 3B     | [Model Scope]((https://www.modelscope.cn/models/Ruyi0623/Fuxi-OM-1.0)      | 基座模型，可二次微调 |

> 所有模型均采用 **Apache 2.0** 协议开源，可商用。


---

## 📊 性能与基准

我们在内部运维基准测试 **OpsBench** 上进行评估，包含脚本生成正确率、排障建议匹配度等指标：

| 模型              | 脚本可执行率 | 排障准确率 | 安全建议覆盖率 |
|-------------------|--------------|------------|----------------|
| Fuxi-OM-1.0   | 83.7%        | 79.2%      | 91.5%          |
| 通用 3B 模型      | 61.2%        | 55.8%      | 42.3%          |

> 测试环境：1000 条来自真实工单的运维任务。

---

## ⚠️ 注意事项

- **仔细审查输出**：模型生成的任何脚本或命令，在生产环境执行前务必由专业人员审核。
- **最小权限原则**：运行模型推荐的环境应限制对外网络与系统权限，避免潜在风险。
- **非官方认证**：本模型为研究及辅助工具，不为因使用其输出造成的损失承担责任。

---

## 📄 许可证

本项目所有模型权重、源码与文档均基于 **Apache License 2.0** 开源。  
详细信息见 [LICENSE](./LICENSE) 文件。

---

## 🤝 贡献与反馈

欢迎通过 Issue 或 Pull Request 参与贡献！  
您可以在以下渠道找到我们：

- GitHub 仓库：[https://github.com/Ruyi0623/FuxiOpsMaster](https://github.com/Ruyi0623/FuxiOpsMaster)
- 邮件：yhwnb66@gmail.com

---

## 🌟 致谢

感谢所有为开源大模型社区做出贡献的研究者与工程师。  
Fuxi-OM 的诞生离不开 [LLaMA](https://arxiv.org/abs/2302.13971)、[Qwen](https://github.com/QwenLM/Qwen)、[LlamaFactory](https://github.com/hiyouga/LLaMA-Factory) 等出色工作的启发。

---
*伏羲 · 让运维言出法随*
