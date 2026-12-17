---
title: "AgentSandboxBench 02 · 如何确认 Python 环境"
category: "Agent Systems"
---

## 为什么激活环境后仍然找不到 uv？

激活虚拟环境会调整命令搜索路径。如果 uv 只安装在另一个环境里，当前终端仍可能提示找不到它。

## 分别检查工具和解释器

```bash
command -v uv
uv --version
python -c "import sys; print(sys.executable)"
```

前两条命令确认系统找到了哪个 uv，以及它能否启动。第三条命令输出当前 Python 解释器的路径。即使 uv 能正常运行，也要核对解释器是否属于目标项目。

## 复盘

记录工具版本和解释器所属环境，能帮助复现实验。公开笔记里可以用变量代替个人目录。
