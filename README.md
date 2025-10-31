# Python 项目初始化模板

这是一个使用 **uv** 和 **ruff** 的现代 Python 项目初始化模板，旨在帮助开发者快速启动新项目。

## 特性

- 🚀 **uv** - 极速的 Python 包管理器
- 🔍 **ruff** - 高性能的 Python linter 和 formatter
- 📦 **hatchling** - 现代 Python 打包工具
- 📁 **src 布局** - 推荐的项目结构
- ✅ **类型提示** - 支持类型注解
- 🎯 **Python 3.13+** - 支持最新的 Python 特性

## 快速开始

### 前置要求

确保已安装 [uv](https://github.com/astral-sh/uv)：

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# 或使用 pip
pip install uv
```

### 使用模板

1. 克隆或使用此模板创建新项目

2. 安装依赖和初始化项目：

```bash
# 同步依赖
uv sync

# 或创建虚拟环境
uv venv
source .venv/bin/activate  # Linux/macOS
# 或 .venv\Scripts\activate  # Windows
```

3. 运行项目：

```bash
uv run python -m awesome_app.main
```

## 项目结构

```
.
├── pyproject.toml      # 项目配置和依赖管理
├── uv.lock            # uv 锁文件
├── README.md          # 项目说明文档
└── src/
    └── awesome_app/   # 主包目录
        ├── __init__.py
        ├── main.py    # 入口文件
        └── utils.py   # 工具函数
```

## 常用命令

### 依赖管理

```bash
# 添加依赖
uv add <package-name>

# 添加开发依赖
uv add --dev <package-name>

# 同步依赖
uv sync

# 移除依赖
uv remove <package-name>
```

### 代码质量

```bash
# 使用 ruff 检查代码
uv run ruff check .

# 使用 ruff 格式化代码
uv run ruff format .

# 自动修复可修复的问题
uv run ruff check --fix .
```

### 运行项目

```bash
# 使用 uv run 运行（推荐）
uv run python -m awesome_app.main

# 或在激活的虚拟环境中运行
python -m awesome_app.main
```

## 配置说明

### uv 配置

项目使用 `uv` 进行依赖管理，配置文件为 `pyproject.toml`。主要特性：

- 极速的包解析和安装
- 自动锁定依赖版本
- 与 pip 兼容的命令接口

### ruff 配置

项目已配置 `ruff` 进行代码检查和格式化。主要配置项：

- **目标版本**: Python 3.13
- **行宽**: 100 字符
- **规则集**: E (pycodestyle), W (pycodestyle warnings), F (pyflakes), I (isort), N (naming), B (bugbear), UP (pyupgrade), SIM (simplify), C90 (复杂度)

详细配置见 `pyproject.toml` 中的 `[tool.ruff]` 部分。

## 开发建议

1. **代码格式化**: 在提交代码前运行 `uv run ruff format .`
2. **代码检查**: 提交前运行 `uv run ruff check .` 确保代码质量
3. **类型提示**: 尽量为函数添加类型注解
4. **依赖管理**: 使用 `uv add` 而不是直接修改 `pyproject.toml`

## 自定义项目

1. 修改 `pyproject.toml` 中的项目名称和描述
2. 重命名 `src/awesome_app` 目录为你的项目名称
3. 更新所有导入路径
4. 根据需要调整 `ruff` 配置

## 贡献

欢迎提交 Issue 和 Pull Request！

