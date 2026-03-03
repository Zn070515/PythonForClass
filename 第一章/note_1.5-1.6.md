# 电气自动化02 Python学习笔记参考（三）

## 一. 1.5 编写简单代码
### 学习建议
1.5是编写简单代码和熟悉开发环境，大家可以参考教材和之前C语言的内容。

## 二. 1.6 熟悉开发环境
### 学习建议
下面以笔者使用的 **VSCode + Python3.13** 为例，带大家快速熟悉开发环境。

### 1. 确认基础环境
先确认本机已经安装 Python3.13 和 VSCode，没安装的推荐使用winget安装：

```powershell
winget install Python.Python.3.13
winget install Microsoft.VisualStudioCode
```

下载好后在新终端执行：

```powershell
python --version
```

若显示 `Python 3.13.x`，说明安装正常。

### 2. 打开项目文件夹
在 VSCode 中点击“文件 -> 打开文件夹”，选择课程代码目录（例如 `PythonForClass`）。

后续所有运行、调试、创建虚拟环境，都建议在这个项目目录下进行。

### 3. 安装并检查 Python 扩展
在 VSCode 扩展市场安装官方扩展：
- `Python`（发布者：Microsoft）

安装后重启 VSCode，一般会自动识别 Python 文件语法高亮与运行按钮。

### 4. 创建并激活虚拟环境（推荐）
在项目根目录终端执行：

```powershell
python -m venv .venv
```

激活（PowerShell）：

```powershell
.\.venv\Scripts\Activate.ps1
```

激活成功后，终端前面通常会出现 `(.venv)` 标记。

### 5. 在 VSCode 里选择解释器
按 `Ctrl+Shift+P`，输入并选择 `Python: Select Interpreter`，然后选中项目里的：

```text
.venv\Scripts\python.exe
```

这一步非常关键，能保证“运行代码”和“安装包”都在同一环境里。

### 6. 运行第一个脚本
新建 `script.py`，输入：

```python
print("Hello, Python 3.13 in VSCode!")
```

运行方式：
- 右上角点击 `Run Python File`
- 或在终端执行：`python script.py`

### 7. 学会最基本调试
在代码行号左侧点击可打断点（红点），然后按 `F5` 启动调试。

调试时重点看三个区域：
- 变量（Variables）
- 调用堆栈（Call Stack）
- 调试控制按钮（继续/单步/步入/步出）

### 8. 常见问题排查
- **问题1：终端能运行，VSCode 不能运行**  
	通常是解释器没选对，重新执行 `Python: Select Interpreter`。
- **问题2：`activate` 命令报错**  
	请使用 PowerShell 对应命令：`.\.venv\Scripts\Activate.ps1`。
- **问题3：模块找不到（ModuleNotFoundError）**  
	先确认已激活 `.venv`，再执行 `pip install 包名`。

### 9. 本节目标
完成本节后，你应当能够：
- 独立创建并激活虚拟环境
- 在 VSCode 中选择正确解释器
- 正常运行与调试一个 Python 脚本