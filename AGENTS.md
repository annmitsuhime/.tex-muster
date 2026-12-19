# AGENTS.md — LaTeX 双语模板规范

本仓库所有 `.tex` 文档均基于 **Tectonic (XeTeX 引擎)** 编译，面向 **中德双语（Deutsch / 中文）** A4 速查表与学习笔记。AI 在生成、重构或修改任何 LaTeX 文件时，必须严格遵守以下规则。

## 1. 编译环境与硬性禁忌

- **唯一目标引擎**：Tectonic (XeTeX)。
- **禁止使用 LuaLaTeX 专属特性**：
  - 禁止添加 `\babelprovide[import, onchar=ids fonts]{...}` 或 `bidi=basic` 等仅支持 LuaTeX 的选项。
  - 禁止使用 `% !TeX program = lualatex` 误导编辑器。
- **禁止修改已确认可用的导言区字体方案**：
  - 西文/德语不要写本机未安装的字体（例如 `Noto Sans`）。
  - 不要在 `\setCJKmainfont` 中使用 `Path=C:/Windows/Fonts/` 拼接 `.ttc` 文件名，避免触发 Tectonic 的 `[...]/OT` 路径报错（os error 123）。
- **保持纯中文与德语 UTF-8 编码**：不要用转义符或随意删除德语变音（`ä`, `ö`, `ü`, `ß`）。