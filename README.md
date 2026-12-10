<!-- 本文件由 scripts/build.ts 从 data/ 自动生成，请勿直接编辑；修改 data/ 后运行 `npm run build`。 -->

# Magpie Python

> 一份有观点的 Python 工具指南。

**[在线浏览](https://ai-magpie.github.io/magpie-python/)**

框架、库、CLI、数据与 AI，按研发环节整理；每个分类讲清边界，每个项目一句话说清用途。

收录 576 个项目 · 数据更新 2026-12-10

## 目录

- [语言核心与通用库](#语言核心与通用库)
- [语言与运行时](#语言与运行时)
- [包与环境](#包与环境)
- [构建与分发](#构建与分发)
- [编辑器与笔记本](#编辑器与笔记本)
- [代码质量与类型](#代码质量与类型)
- [测试与浏览器自动化](#测试与浏览器自动化)
- [调试与性能](#调试与性能)
- [文档与知识](#文档与知识)
- [命令行与终端](#命令行与终端)
- [Web 与 API](#web-与-api)
- [异步与服务运行](#异步与服务运行)
- [任务队列与消息](#任务队列与消息)
- [网络与爬虫](#网络与爬虫)
- [数据处理与计算](#数据处理与计算)
- [数据库与 ORM](#数据库与-orm)
- [搜索与检索](#搜索与检索)
- [校验与序列化](#校验与序列化)
- [数据管道与质量](#数据管道与质量)
- [可视化与数据应用](#可视化与数据应用)
- [文件与文档处理](#文件与文档处理)
- [地理空间](#地理空间)
- [科学计算](#科学计算)
- [生物信息](#生物信息)
- [机器学习](#机器学习)
- [量化金融](#量化金融)
- [深度学习](#深度学习)
- [计算机视觉](#计算机视觉)
- [自然语言处理](#自然语言处理)
- [LLM 与 Agent](#llm-与-agent)
- [MLOps 与推理服务](#mlops-与推理服务)
- [自动化与云](#自动化与云)
- [日志与可观测](#日志与可观测)
- [安全](#安全)
- [桌面与 GUI](#桌面与-gui)
- [图形与多媒体](#图形与多媒体)
- [嵌入式与硬件](#嵌入式与硬件)
- [社区与学习](#社区与学习)

## 语言核心与通用库

标准库内外最常用的通用件：数据类、类型注解、函数式、日期、缓存与重试。

- [dataclasses](https://docs.python.org/3/library/dataclasses.html) — 标准库的数据类装饰器，自动生成初始化、比较与 repr。
- [attrs](https://www.attrs.org/) — 更完整的类样板库，校验、转换与槽位一并支持。
- [typing-extensions](https://typing-extensions.readthedocs.io/) — 为旧版本 Python 回移新版类型注解特性，实验语法也在这里先行。
- [more-itertools](https://more-itertools.readthedocs.io/) — itertools 的扩展，窗口、分组、分块等迭代器工具齐全。
- [toolz](https://toolz.readthedocs.io/) — 函数式工具箱，curry、管道与字典操作适合数据流。
- [funcy](https://funcy.readthedocs.io/) — 更 Pythonic 的函数式工具，集合与序列操作顺手。
- [returns](https://returns.readthedocs.io/) — 类型安全的容器与 Result/Maybe，把错误收进返回类型。
- [boltons](https://boltons.readthedocs.io/) — 标准库之外的通用工具集，字典、迭代器与字符串都有补强。
- [glom](https://glom.readthedocs.io/) — 声明式地取值与重组嵌套数据，深层字典访问不必层层判断。
- [python-dateutil](https://dateutil.readthedocs.io/) — datetime 的实用扩展，解析、时区与相对时间计算。
- [pendulum](https://pendulum.eustace.io/) — 更顺手的日期时间库，时区处理与人性化解析是卖点。
- [whenever](https://github.com/ariebovenberg/whenever) — 现代日期时间库，类型安全且明确区分时区与本地时间。
- [cachetools](https://cachetools.readthedocs.io/) — 带 TTL 与 LRU 的缓存容器，进程内缓存的首选小工具。
- [diskcache](https://grantjenks.com/docs/diskcache/) — 基于 SQLite 的磁盘缓存，可设容量上限，进程重启后仍然有效。
- [tenacity](https://tenacity.readthedocs.io/) — 重试装饰器，指数退避与异常过滤开箱即用。
- [sortedcontainers](https://grantjenks.com/docs/sortedcontainers/) — 有序容器实现，SortedList/SortedDict 补上标准库缺口。
- [regex](https://github.com/mrabarnett/mrab-regex) — 标准库 re 的增强替代品，支持可变长后行断言与 Unicode 属性。
- [humanize](https://python-humanize.readthedocs.io/) — 把数字、时间差与文件大小转成人类可读的表述。
- [RapidFuzz](https://rapidfuzz.github.io/RapidFuzz/) — 高性能模糊字符串匹配，替代 fuzzywuzzy。
- [Babel](https://babel.pocoo.org/) — 国际化与本地化工具，日期、数字与翻译管理。

## 语言与运行时

版本、解释器与执行环境；从 CPython 到 PyPy、Pyodide，不含打包。

- [Python.org](https://www.python.org/) — Python 语言官网，文档、下载与版本发布信息的第一入口。
- [PEP Index](https://peps.python.org/) — Python 增强提案索引，语言特性与标准化流程都在这里。
- [CPython](https://github.com/python/cpython) — 官方解释器源码仓库，语言行为与实现的最终依据。
- [Free-threaded CPython](https://docs.python.org/3/howto/free-threading-python.html) — 3.13 起可选的自由线程构建，关闭 GIL 后多线程可真正并行。
- [PyPy](https://www.pypy.org/) — 带 JIT 的 Python 实现，纯 Python 长任务通常更快。
- [GraalPy](https://www.graalvm.org/python/) — GraalVM 上的 Python 实现，可与 JVM 生态直接互操作。
- [RustPython](https://rustpython.github.io/) — Rust 编写的 Python 解释器，面向嵌入与 WASM 场景。
- [Pyodide](https://pyodide.org/) — 编译到 WebAssembly 的 Python，浏览器里直接跑科学计算栈。
- [PyScript](https://pyscript.net/) — 在 HTML 里运行 Python，底层可用 Pyodide 或 MicroPython。
- [python-build-standalone](https://github.com/astral-sh/python-build-standalone) — Astral 维护的可重定位 CPython 发行版，uv 等工具直接取用。
- [Python 版本支持矩阵](https://endoflife.date/python) — 各 Python 版本的发布与支持截止时间，选型前先看这张表。

## 包与环境

装包、锁依赖、隔离环境与私有索引，项目开工的第一道地基。

- [PyPI](https://pypi.org/) — Python 官方包索引，找库、看版本与安装量的第一站。
- [pip](https://pip.pypa.io/) — 官方包安装器，虚拟环境里最基础的那条命令。
- [Python Packaging User Guide](https://packaging.python.org/) — PyPA 的打包用户指南，安装、依赖管理与 pyproject 规范的权威说明。
- [pip-tools](https://pip-tools.readthedocs.io/) — 从 requirements 编译锁文件，保持依赖可复现。
- [uv](https://docs.astral.sh/uv/) — Rust 写的极速包与项目管理器，兼容 pip 工作流。
- [Poetry](https://python-poetry.org/) — 依赖解析、锁定与打包一体，pyproject 工作流的代表。
- [PDM](https://pdm-project.org/) — 遵循 PEP 标准的项目管理器，支持锁文件与多环境。
- [Hatch](https://hatch.pypa.io/) — PyPA 的项目管理器，环境、构建与发布一条龙。
- [conda](https://docs.conda.io/) — 跨语言二进制包管理器，科学计算与非 Python 依赖常用。
- [conda-forge](https://conda-forge.org/) — 社区维护的 conda 包频道，科学计算与二进制依赖的主要来源。
- [pixi](https://pixi.sh/) — 基于 conda 生态的现代环境与任务管理器，锁文件可复现。
- [pyenv](https://github.com/pyenv/pyenv) — 按目录切换 Python 版本，同机维护多项目必备。
- [pipx](https://pipx.pypa.io/) — 把 CLI 工具装进独立环境，避免污染项目依赖。
- [venv](https://docs.python.org/3/library/venv.html) — 标准库自带的虚拟环境，隔离依赖无需额外工具。
- [virtualenv](https://virtualenv.pypa.io/) — 成熟的虚拟环境创建工具，比 venv 支持更多 Python 版本。
- [devpi](https://devpi.net/) — 私有 PyPI 服务器与缓存代理，团队内网发布常用。
- [TUNA PyPI 镜像](https://mirrors.tuna.tsinghua.edu.cn/help/pypi/) — 国内 PyPI 镜像配置说明，安装依赖时显著提速。

## 构建与分发

项目脚手架、wheel 构建、PyPI 发布与单文件打包。

- [cookiecutter](https://cookiecutter.readthedocs.io/) — 从模板生成项目骨架，统一团队目录与配置。
- [build](https://build.pypa.io/) — PEP 517 标准构建前端，一条命令产出 sdist 与 wheel。
- [twine](https://twine.readthedocs.io/) — 安全上传发行包到 PyPI，避免明文密码与误传。
- [setuptools](https://setuptools.pypa.io/) — 历史最久、使用最广的构建后端，兼容性最好。
- [setuptools-scm](https://setuptools-scm.readthedocs.io/) — 从 Git 标签推导版本号，构建时自动写入包元数据。
- [hatchling](https://hatch.pypa.io/latest/) — Hatch 的现代构建后端，纯 Python 项目配置简洁。
- [flit](https://flit.pypa.io/) — 极简的纯 Python 构建与发布工具，PEP 621 配置开箱即用。
- [maturin](https://www.maturin.rs/) — Rust 扩展的构建与发布工具，PyO3 项目的标准搭配。
- [scikit-build-core](https://scikit-build-core.readthedocs.io/) — CMake 项目的构建后端，C/C++ 扩展打包更顺。
- [meson-python](https://meson-python.readthedocs.io/) — Meson 的 Python 构建后端，编译型科学计算项目常用。
- [Cython](https://cython.org/) — 把带静态类型的 Python 代码编译成 C 扩展，性能与 C 互操作兼得。
- [cibuildwheel](https://cibuildwheel.pypa.io/) — 在 CI 里批量构建多平台 wheel，覆盖 Linux、macOS 与 Windows。
- [PyInstaller](https://pyinstaller.org/) — 把 Python 程序打成单文件或目录，桌面交付最常用。
- [Nuitka](https://nuitka.net/) — 把 Python 编译成 C 再打包，启动与运行性能更好。
- [Briefcase](https://briefcase.readthedocs.io/) — BeeWare 的打包工具，把 Python 应用变成原生安装包。
- [shiv](https://github.com/linkedin/shiv) — 把项目打成单个可执行 zipapp，适合内部工具分发。
- [pex](https://pex.readthedocs.io/) — 构建自包含的 Python 可执行环境，多版本部署常用。

## 编辑器与笔记本

写代码与交互探索：IDE、补全、notebook 与 REPL。

- [Visual Studio Code](https://code.visualstudio.com/) — 微软的免费编辑器，Python 扩展与 Pylance 补全体验成熟。
- [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) — VS Code 的 Python 语言服务，类型推断与补全速度快。
- [PyCharm](https://www.jetbrains.com/pycharm/) — JetBrains 的 Python IDE，重构、调试与数据库工具完整。
- [Jupyter](https://jupyter.org/) — 交互式计算环境，Notebook 与 Lab 是数据探索的默认入口。
- [marimo](https://marimo.io/) — 响应式 Python notebook，文件可版本控制、可当应用部署。
- [IPython](https://ipython.org/) — 增强的交互式解释器，补全、历史与魔法命令。
- [ptpython](https://github.com/prompt-toolkit/ptpython) — 基于 prompt_toolkit 的 REPL，补全、语法高亮与 vi 键位齐全。
- [Spyder](https://www.spyder-ide.org/) — 面向科学计算的 IDE，变量浏览器与绘图面板顺手。
- [Thonny](https://thonny.org/) — 面向初学者与教学的轻量 IDE，内置调试与变量查看。
- [Zed](https://zed.dev/) — Rust 写的高性能编辑器，通过 LSP 支持 Python 补全与诊断。
- [Neovim](https://neovim.io/) — 终端里的现代 Vim，LSP、treesitter 与插件生态支撑完整 Python 工作流。

## 代码质量与类型

格式化、lint、类型检查与提交前钩子，统一风格与静态正确性。

- [Ruff](https://docs.astral.sh/ruff/) — Rust 写的极速 linter 与格式化器，逐步替代 Flake8、isort 与 Black。
- [Black](https://black.readthedocs.io/) — 不妥协的格式化器，风格统一、争议最少。
- [isort](https://pycqa.github.io/isort/) — 导入排序工具，与 Black 配合良好。
- [mypy](https://mypy-lang.org/) — 静态类型检查器，PEP 484 类型系统的参考实现。
- [Pyright](https://github.com/microsoft/pyright) — 微软的类型检查器，VS Code/Pylance 的底层引擎。
- [basedpyright](https://docs.basedpyright.com/) — Pyright 的社区增强版，更严格的默认检查与规则。
- [ty](https://docs.astral.sh/ty/) — Astral 的新一代类型检查器，速度优先、仍在快速迭代。
- [Pyrefly](https://pyrefly.org/) — Meta 开源的类型检查器与语言服务器，Rust 实现、推断与速度见长。
- [Pylint](https://pylint.readthedocs.io/) — 老牌 lint 工具，规则全、可定制性强。
- [Flake8](https://flake8.pycqa.org/) — pycodestyle 与 pyflakes 的组合，轻量 lint 的经典选择。
- [codespell](https://github.com/codespell-project/codespell) — 检查代码与注释里的拼写错误，pre-commit 流水线常客。
- [pre-commit](https://pre-commit.com/) — Git 提交前钩子框架，把格式化与检查固化进流程。
- [pyupgrade](https://github.com/asottile/pyupgrade) — 自动把代码升级到新版本语法，清理过时写法。
- [deptry](https://deptry.com/) — 检查项目里未使用、缺失或传递依赖，依赖卫生工具。
- [import-linter](https://import-linter.readthedocs.io/) — 约束模块依赖方向，把架构规则写进 CI。
- [vulture](https://github.com/jendrikseipp/vulture) — 找出未使用的代码、变量与导入，清理死代码。

## 测试与浏览器自动化

单元、属性、端到端与压测；覆盖从函数到页面的验证。

- [pytest](https://pytest.org/) — 事实标准的测试框架，fixture 与插件生态最完整。
- [Hypothesis](https://hypothesis.readthedocs.io/) — 基于属性的测试，自动生成边界数据找反例。
- [coverage.py](https://coverage.readthedocs.io/) — 覆盖率统计工具，行覆盖与分支覆盖都支持。
- [pytest-cov](https://pytest-cov.readthedocs.io/) — pytest 的覆盖率插件，与 coverage.py 无缝集成。
- [pytest-mock](https://pytest-mock.readthedocs.io/) — pytest 的 mock 封装，用 fixture 管理打桩与断言。
- [responses](https://pypi.org/project/responses/) — requests 的 HTTP 模拟库，测试里替换真实请求。
- [Faker](https://faker.readthedocs.io/) — 生成测试用假数据，姓名、地址与时间等字段可本地化。
- [factory-boy](https://factoryboy.readthedocs.io/) — 测试对象工厂，声明式构造模型与关联数据。
- [freezegun](https://github.com/spulec/freezegun) — 冻结时间，稳定测试日期、超时与调度逻辑。
- [tox](https://tox.wiki/) — 多环境测试编排，验证不同 Python 与依赖组合。
- [nox](https://nox.thea.codes/) — 用 Python 写测试会话，比 tox 更灵活。
- [pytest-xdist](https://pytest-xdist.readthedocs.io/) — pytest 的并行执行插件，多核跑测试显著提速。
- [pytest-asyncio](https://pytest-asyncio.readthedocs.io/) — pytest 的 asyncio 支持，异步 fixture 与测试用例。
- [pytest-benchmark](https://pytest-benchmark.readthedocs.io/) — pytest 的基准测试插件，统计耗时与抖动。
- [Playwright](https://playwright.dev/python/) — 浏览器端到端测试，自动等待与多浏览器覆盖。
- [Selenium](https://www.selenium.dev/) — 浏览器自动化老牌标准，网格与多语言生态成熟。
- [Robot Framework](https://robotframework.org/) — 关键字驱动的验收测试框架，适合业务与 QA 协作。
- [Testcontainers](https://testcontainers-python.readthedocs.io/) — 测试里临时起容器，集成测试依赖真实服务。
- [schemathesis](https://schemathesis.readthedocs.io/) — 基于 OpenAPI 的自动化 API 测试，自动生成边界请求。
- [Locust](https://locust.io/) — 用 Python 写压测场景，分布式压测与实时报告。
- [mutmut](https://mutmut.readthedocs.io/) — 变异测试工具，用改动代码检验测试是否真的有效。

## 调试与性能

断点、采样、内存与调用链剖析，定位慢、漏与死锁。

- [pdb](https://docs.python.org/3/library/pdb.html) — 标准库调试器，任何环境都能用的最后手段。
- [ipdb](https://github.com/gotcha/ipdb) — 给 pdb 加上 IPython 的补全与语法高亮。
- [pudb](https://github.com/inducer/pudb) — 全屏终端调试器，代码、变量与堆栈同屏查看。
- [debugpy](https://github.com/microsoft/debugpy) — 实现调试适配协议 DAP，VS Code 与多编辑器远程调试的底层。
- [py-spy](https://github.com/benfred/py-spy) — 无需改代码的采样分析器，可直接看运行中进程。
- [Scalene](https://github.com/plasma-umass/scalene) — CPU、GPU 与内存一体的分析器，定位热点很直观。
- [Memray](https://github.com/bloomberg/memray) — Python 内存分析器，能追踪 C 扩展的内存分配。
- [VizTracer](https://github.com/gaogaotiantian/viztracer) — 低开销的调用追踪，生成可交互的时间线。
- [pyinstrument](https://github.com/joerick/pyinstrument) — 统计型性能分析器，输出按调用栈聚合的报告。
- [line_profiler](https://github.com/pyutils/line_profiler) — 逐行耗时分析，定位热点函数内部的慢行。
- [SnakeViz](https://jiffyclub.github.io/snakeviz/) — cProfile 结果的浏览器可视化，调用树与热图。
- [objgraph](https://mg.pov.lt/objgraph/) — 对象引用图与增长统计，排查内存泄漏。
- [memory_profiler](https://github.com/pythonprofilers/memory_profiler) — 逐行内存占用分析，配合装饰器定位内存增长点。

## 文档与知识

API 参考、教程与文档站，让库和项目能被别人用起来。

- [Sphinx](https://www.sphinx-doc.org/) — Python 文档的事实标准，autodoc 从代码生成 API 参考。
- [myst-parser](https://myst-parser.readthedocs.io/) — 让 Sphinx 直接解析 MyST Markdown，与 reST 可混写。
- [MkDocs](https://www.mkdocs.org/) — Markdown 优先的静态文档站，配置简单、主题多。
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) — MkDocs 最流行的主题，功能完整，已进入维护模式。
- [Zensical](https://zensical.org/) — Material for MkDocs 团队的新一代文档站生成器，兼容现有 mkdocs.yml。
- [mkdocstrings](https://mkdocstrings.github.io/) — MkDocs 的 API 文档插件，按语言自动抽取 docstring。
- [pdoc](https://pdoc.dev/) — 零配置 API 文档生成器，直接读模块与类型注解。
- [Read the Docs](https://readthedocs.org/) — 托管文档构建与版本化，开源项目常用。
- [Diátaxis](https://diataxis.fr/) — 文档四象限方法论，教程、指南、参考与解释各司其职。
- [Quarto](https://quarto.org/) — 面向出版的技术文档系统，支持 Python 与多种输出格式。
- [Jupyter Book](https://jupyterbook.org/) — 把 notebook 与 Markdown 编成可出版的书或文档站。
- [Pelican](https://getpelican.com/) — Python 写的静态站点生成器，博客与文档都能做。

## 命令行与终端

参数解析、终端 UI、进度与交互，把脚本做成产品级命令。

- [Typer](https://typer.tiangolo.com/) — 基于类型注解的 CLI 框架，FastAPI 作者出品。
- [cyclopts](https://cyclopts.readthedocs.io/) — 基于类型注解的新式 CLI 框架，参数校验与子命令写法简洁。
- [Click](https://click.palletsprojects.com/) — 组合式命令行框架，子命令与参数校验成熟。
- [Rich](https://rich.readthedocs.io/) — 终端富文本库，表格、进度条与语法高亮。
- [Textual](https://textual.textualize.io/) — 在终端里构建 TUI 应用，CSS 式布局与组件模型。
- [Questionary](https://questionary.readthedocs.io/) — 交互式提问组件，选择、确认与自动补全。
- [Fire](https://github.com/google/python-fire) — 从任意 Python 对象自动生成 CLI，原型期最省事。
- [argparse](https://docs.python.org/3/library/argparse.html) — 标准库参数解析，零依赖脚本的默认选择。
- [prompt_toolkit](https://python-prompt-toolkit.readthedocs.io/) — 构建交互式命令行，补全、历史与快捷键齐全。
- [plumbum](https://plumbum.readthedocs.io/) — shell 组合子与 CLI 工具集，命令调用与管道更 Pythonic。
- [tqdm](https://tqdm.github.io/) — 进度条库，循环与 pandas 都能一行接入。

## Web 与 API

服务端框架与 API 契约：全栈、异步、轻量与 GraphQL/RPC。

- [Django](https://www.djangoproject.com/) — 全栈框架，Admin、ORM 与认证开箱即用。
- [Flask](https://flask.palletsprojects.com/) — 微框架，核心小、扩展生态成熟。
- [Quart](https://quart.palletsprojects.com/) — Flask 风格的 ASGI 框架，异步视图与 WebSocket 支持。
- [FastAPI](https://fastapi.tiangolo.com/) — 类型注解驱动的异步 API 框架，自动生成 OpenAPI。
- [Connexion](https://connexion.readthedocs.io/) — OpenAPI 契约优先的框架，先写 spec 再生成路由与校验。
- [Django REST Framework](https://www.django-rest-framework.org/) — Django 的 REST API 工具包，序列化与权限体系成熟。
- [Litestar](https://litestar.dev/) — 现代 ASGI 框架，依赖注入与插件体系完整。
- [Starlette](https://www.starlette.io/) — 轻量 ASGI 工具箱，FastAPI 的底层基础。
- [Django Ninja](https://django-ninja.dev/) — 用类型注解写 Django API，风格接近 FastAPI。
- [Strawberry](https://strawberry.rocks/) — 代码优先的 GraphQL 库，类型注解直接生成 schema。
- [Ariadne](https://ariadnegraphql.org/) — schema 优先的 GraphQL 服务端，适合已有 SDL 的团队。
- [gRPC](https://grpc.io/docs/languages/python/) — HTTP/2 RPC 框架，跨语言服务契约与流式调用。
- [Sanic](https://sanic.dev/) — 老牌异步 Web 框架，性能取向、API 简洁。
- [Tornado](https://www.tornadoweb.org/) — 异步 Web 框架与网络库，长连接与 WebSocket 场景。
- [Jinja](https://jinja.palletsprojects.com/) — Flask 的默认模板引擎，也可独立用于其他框架。
- [Pyramid](https://trypyramid.com/) — 可裁剪的全栈框架，适合中大型定制应用。
- [Reflex](https://reflex.dev/) — 纯 Python 写全栈 Web 应用，前端由 React 生成。

## 异步与服务运行

事件循环、并发原语、ASGI/WSGI 服务器与 WebSocket。

- [asyncio](https://docs.python.org/3/library/asyncio.html) — 标准库异步 I/O 与事件循环，整个异步生态的地基。
- [AnyIO](https://anyio.readthedocs.io/) — 跨 asyncio 与 Trio 的异步抽象，库作者常用。
- [Trio](https://trio.readthedocs.io/) — 结构化并发的异步库，取消与超时语义清晰。
- [uvloop](https://github.com/MagicStack/uvloop) — 基于 libuv 的事件循环，替换 asyncio 默认实现提速。
- [Uvicorn](https://www.uvicorn.org/) — 轻量 ASGI 服务器，FastAPI 部署的默认选择。
- [Granian](https://github.com/emmett-framework/granian) — Rust 写的 HTTP 服务器，支持 ASGI、WSGI 与 RSGI。
- [Hypercorn](https://hypercorn.readthedocs.io/) — 支持 HTTP/2 与 WebSocket 的 ASGI/WSGI 服务器。
- [Gunicorn](https://gunicorn.org/) — 老牌 WSGI 服务器，pre-fork 模型稳定。
- [waitress](https://docs.pylonsproject.org/projects/waitress/) — 纯 Python 的 WSGI 服务器，跨平台部署省心。
- [websockets](https://websockets.readthedocs.io/) — WebSocket 服务端与客户端，API 简洁、协议正确。
- [Channels](https://channels.readthedocs.io/) — 给 Django 加 WebSocket 与后台任务支持。
- [gevent](https://www.gevent.org/) — 基于 greenlet 的协程网络库，老牌高并发方案。
- [aiofiles](https://github.com/Tinche/aiofiles) — 异步文件读写，避免阻塞事件循环。

## 任务队列与消息

后台任务、定时调度、持久化工作流与消息队列。

- [Celery](https://docs.celeryq.dev/) — 成熟的分布式任务队列，重试、路由与定时任务齐全。
- [RQ](https://python-rq.org/) — 基于 Redis 的轻量任务队列，上手快、概念少。
- [Dramatiq](https://dramatiq.io/) — 带重试与中间件的任务队列，API 简洁。
- [Huey](https://huey.readthedocs.io/) — 轻量任务队列，支持 Redis 与 SQLite。
- [arq](https://arq-docs.helpmanual.io/) — 基于 asyncio 与 Redis 的任务队列，适合异步服务。
- [Taskiq](https://taskiq-python.github.io/) — 异步任务队列，支持多种 broker 与依赖注入。
- [APScheduler](https://apscheduler.readthedocs.io/) — 进程内定时任务调度，cron 与间隔触发都支持。
- [Temporal Python SDK](https://docs.temporal.io/develop/python) — 持久化工作流引擎的 Python SDK，长流程可靠执行。
- [confluent-kafka](https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html) — Kafka 的高性能 Python 客户端，基于 librdkafka。
- [aio-pika](https://aio-pika.readthedocs.io/) — asyncio 版 RabbitMQ 客户端，AMQP 语义完整。
- [pika](https://pika.readthedocs.io/) — RabbitMQ 的同步客户端，AMQP 语义完整。
- [paho-mqtt](https://eclipse.dev/paho/index.php?page=clients/python/index.php) — MQTT 客户端，IoT 与轻量消息场景常用。
- [pyzmq](https://pyzmq.readthedocs.io/) — ZeroMQ 的 Python 绑定，高性能消息传递与多种通信模式。

## 网络与爬虫

HTTP 客户端、HTML 解析、抓取框架与正文抽取。

- [requests](https://requests.readthedocs.io/) — 最常用的同步 HTTP 客户端，API 直观、生态最大。
- [HTTPX](https://www.python-httpx.org/) — 支持同步与异步的现代 HTTP 客户端，HTTP/2 可用。
- [aiohttp](https://docs.aiohttp.org/) — 异步 HTTP 客户端与服务端，高并发抓取常用。
- [urllib3](https://urllib3.readthedocs.io/) — 底层 HTTP 库，连接池与重试机制成熟。
- [Scrapy](https://scrapy.org/) — 爬虫框架，调度、去重、管道与中间件齐全。
- [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/) — HTML/XML 解析库，容错强、上手快。
- [pyquery](https://pyquery.readthedocs.io/) — jQuery 风格的 HTML 解析，选择器写起来顺手。
- [lxml](https://lxml.de/) — 高性能 XML/HTML 解析，XPath 与 CSS 选择器都支持。
- [parsel](https://parsel.readthedocs.io/) — Scrapy 的 HTML/XML 选择器，XPath 与 CSS 都支持。
- [selectolax](https://github.com/rushter/selectolax) — 基于 Lexbor 的高速 HTML 解析器，适合大文档。
- [curl_cffi](https://github.com/lexiforest/curl_cffi) — 带浏览器 TLS 指纹的 HTTP 客户端，反爬场景常用。
- [trafilatura](https://trafilatura.readthedocs.io/) — 网页正文抽取，自动去掉导航与广告。
- [feedparser](https://feedparser.readthedocs.io/) — RSS/Atom 订阅解析，抓取资讯源的基础工具。

## 数据处理与计算

表格数据的读、算、拼：单机、多引擎与分布式。

- [pandas](https://pandas.pydata.org/) — DataFrame 的事实标准，读写、清洗与聚合生态最全。
- [Polars](https://pola.rs/) — Rust 写的列式 DataFrame，惰性执行与多核性能突出。
- [DuckDB](https://duckdb.org/) — 进程内分析型数据库，直接对 Parquet/CSV 跑 SQL。
- [PyArrow](https://arrow.apache.org/docs/python/) — Arrow 内存格式的 Python 绑定，跨引擎零拷贝交换。
- [Dask](https://www.dask.org/) — 并行计算与分布式 DataFrame，按 pandas 接口扩展。
- [PySpark](https://spark.apache.org/docs/latest/api/python/) — Spark 的 Python API，大规模批处理与 SQL 分析。
- [Daft](https://www.getdaft.io/) — Rust 写的分布式 DataFrame，支持多模态数据与惰性执行。
- [Modin](https://modin.readthedocs.io/) — 用并行后端加速 pandas，接口基本不变。
- [Ibis](https://ibis-project.org/) — 统一的多后端 DataFrame API，一份代码跑多种 SQL 引擎。
- [sqlglot](https://sqlglot.com/) — SQL 解析与方言转换，跨数据库改写查询。
- [Narwhals](https://narwhals-dev.github.io/narwhals/) — 在 pandas、Polars 与 PyArrow 之间提供统一 API 的轻量兼容层。
- [cuDF](https://docs.rapids.ai/api/cudf/stable/) — GPU 加速的 DataFrame，pandas 接口、RAPIDS 生态。

## 数据库与 ORM

ORM、迁移与驱动；关系型、文档型、KV 与列式都在这。

- [SQLAlchemy](https://www.sqlalchemy.org/) — Python 最成熟的关系型 ORM 与 SQL 工具包。
- [Django ORM](https://docs.djangoproject.com/en/stable/topics/db/) — Django 自带的 ORM，与 Admin、迁移深度集成。
- [SQLModel](https://sqlmodel.tiangolo.com/) — SQLAlchemy 与 Pydantic 的结合，模型即校验。
- [Peewee](https://docs.peewee-orm.com/) — 轻量 ORM，API 简单、学习成本低。
- [Tortoise ORM](https://tortoise.github.io/) — 原生异步 ORM，适合 asyncio 服务。
- [Beanie](https://beanie-odm.dev/) — MongoDB 的异步 ODM，基于 Pydantic 的文档模型。
- [databases](https://www.encode.io/databases/) — 异步数据库工具包，SQLAlchemy Core 语法配 async 驱动。
- [Alembic](https://alembic.sqlalchemy.org/) — SQLAlchemy 的数据库迁移工具，版本化 schema 变更。
- [psycopg](https://www.psycopg.org/) — PostgreSQL 的现代驱动，支持同步与异步。
- [asyncpg](https://magicstack.github.io/asyncpg/) — 高性能异步 PostgreSQL 驱动，绕过 libpq。
- [PyMySQL](https://pymysql.readthedocs.io/) — 纯 Python 的 MySQL 驱动，轻量、易部署。
- [oracledb](https://python-oracledb.readthedocs.io/) — Oracle 官方 Python 驱动，支持同步与异步。
- [pyodbc](https://pypi.org/project/pyodbc/) — ODBC 数据库驱动，SQL Server 等企业库常用。
- [PyMongo](https://pymongo.readthedocs.io/) — MongoDB 官方 Python 驱动，同步与异步 API 都有。
- [redis-py](https://redis-py.readthedocs.io/) — Redis 官方 Python 客户端，集群与管道支持完整。
- [ClickHouse Connect](https://clickhouse.com/docs/integrations/python) — ClickHouse 官方 Python 驱动，批量写入与查询。

## 搜索与检索

全文与向量检索：搜索引擎客户端、嵌入式索引与向量库。

- [Elasticsearch Python client](https://www.elastic.co/guide/en/elasticsearch/client/python-api/current/index.html) — Elasticsearch 官方客户端，查询、聚合与索引管理。
- [OpenSearch Python client](https://opensearch.org/docs/latest/clients/python-low-level/) — OpenSearch 官方低层客户端，兼容 Elasticsearch API。
- [Meilisearch Python](https://github.com/meilisearch/meilisearch-python) — Meilisearch 官方客户端，轻量全文搜索接入。
- [Typesense Python](https://typesense.org/docs/latest/api/) — Typesense 官方客户端，即时搜索与向量检索。
- [Whoosh](https://whoosh.readthedocs.io/) — 纯 Python 全文索引库，嵌入式搜索、无需外部服务。
- [tantivy-py](https://github.com/quickwit-oss/tantivy-py) — Tantivy 的 Python 绑定，Rust 实现的高性能全文索引。
- [rank-bm25](https://pypi.org/project/rank-bm25/) — 轻量 BM25 实现，纯 Python 的关键词检索基线。
- [FAISS](https://faiss.ai/) — Facebook 的向量相似度检索库，CPU/GPU 索引齐全。
- [Qdrant client](https://github.com/qdrant/qdrant-client) — Qdrant 官方客户端，向量相似度检索与过滤。
- [Chroma](https://docs.trychroma.com/) — 嵌入式向量数据库，RAG 原型与本地检索常用。
- [LanceDB](https://lancedb.github.io/lancedb/) — 面向多模态数据的嵌入式向量库，底层用 Lance 列式存储。
- [pymilvus](https://pypi.org/project/pymilvus/) — Milvus 官方客户端，集群化向量检索与标量过滤。
- [Weaviate client](https://weaviate.io/developers/weaviate/client-libraries/python) — Weaviate 官方 Python 客户端，向量与混合检索。
- [pgvector](https://pypi.org/project/pgvector/) — PostgreSQL 的向量扩展与 Python 绑定，SQL 里做相似度检索。
- [txtai](https://github.com/neuml/txtai) — 把向量索引、检索与工作流打包的嵌入式搜索框架。
- [pyvespa](https://docs.vespa.ai/en/pyvespa/pyvespa.html) — Vespa 的 Python 客户端，搜索与排序服务可编程。

## 校验与序列化

入参校验、数据模型、序列化与配置解析，守住边界。

- [Pydantic](https://docs.pydantic.dev/) — 基于类型注解的数据校验与序列化，FastAPI 的默认模型层。
- [cattrs](https://catt.rs/) — attrs 与 dataclasses 的结构化/反结构化工具。
- [marshmallow](https://marshmallow.readthedocs.io/) — 成熟的序列化与校验库，schema 显式、生态广。
- [msgspec](https://msgspec.dev/) — 高性能序列化与校验，JSON 与 MessagePack 都支持。
- [dacite](https://pypi.org/project/dacite/) — 从 dict 构造 dataclass，嵌套与类型转换简单。
- [orjson](https://github.com/ijl/orjson) — 极快的 JSON 库，正确处理 datetime 与 numpy。
- [PyYAML](https://pyyaml.org/) — YAML 读写，配置文件与多行文本的常用选择。
- [jsonschema](https://python-jsonschema.readthedocs.io/) — JSON Schema 校验，配置文件与 API 契约常用。
- [fastjsonschema](https://pypi.org/project/fastjsonschema/) — 高性能 JSON Schema 校验，编译成 Python 函数。
- [Cerberus](https://docs.python-cerberus.org/) — 轻量 schema 校验库，规则声明式、依赖少。
- [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) — 用 Pydantic 管理配置，环境变量与密钥文件都能读。
- [python-dotenv](https://pypi.org/project/python-dotenv/) — 从 .env 加载环境变量，本地配置与密钥管理常用。
- [email-validator](https://pypi.org/project/email-validator/) — 邮箱地址校验，语法、DNS 与国际化域名。
- [typeguard](https://typeguard.readthedocs.io/) — 运行时类型检查，给函数与数据结构加断言。

## 数据管道与质量

批处理编排、数据质量与可重跑，偏离线链路。

- [Apache Airflow](https://airflow.apache.org/) — 批处理编排的事实标准，DAG、调度与运维界面齐全。
- [Prefect](https://www.prefect.io/) — Python 原生的数据编排，动态流程与可观测性更好。
- [Dagster](https://dagster.io/) — 以资产为中心的数据编排，开发体验与类型系统突出。
- [Kedro](https://kedro.org/) — 面向数据科学项目的管道框架，约定目录与可复现实验。
- [Flyte](https://flyte.org/) — Kubernetes 原生的数据与 ML 工作流编排。
- [Luigi](https://luigi.readthedocs.io/) — 老牌批处理管道库，任务依赖与可视化简单直接。
- [Mage](https://www.mage.ai/) — 数据管道编排，notebook 式开发与调度部署。
- [dbt](https://docs.getdbt.com/) — SQL 转换工作流，模型、测试与文档一体化。
- [SQLMesh](https://sqlmesh.readthedocs.io/) — SQL 转换与版本化，虚拟环境式管理数据模型。
- [dlt](https://dlthub.com/) — Python 数据加载库，把 API 与数据库同步进仓库。
- [OpenLineage](https://openlineage.io/) — 数据血缘开放标准，Airflow/Spark 等集成。
- [Great Expectations](https://greatexpectations.io/) — 数据质量校验框架，把期望写成可执行测试。
- [Pandera](https://pandera.readthedocs.io/) — DataFrame 的 schema 校验，pandas 与 Polars 都能用。
- [Soda Core](https://www.soda.io/) — 用 SodaCL 写数据质量检查，SQL 数据源覆盖广。
- [Evidently](https://www.evidentlyai.com/) — 数据漂移与模型质量监控，报告与测试都支持。

## 可视化与数据应用

静态图、交互图、仪表盘与快速数据应用。

- [Matplotlib](https://matplotlib.org/) — 最基础的绘图库，几乎一切 Python 图表的底座。
- [Seaborn](https://seaborn.pydata.org/) — 统计图表高层封装，默认样式与分布图好用。
- [Plotnine](https://plotnine.org/) — Python 版的 ggplot2，图形语法声明式绘图。
- [Plotly](https://plotly.com/python/) — 交互式图表库，网页与 notebook 都能嵌入。
- [Altair](https://altair-viz.github.io/) — 声明式统计可视化，基于 Vega-Lite。
- [Bokeh](https://bokeh.org/) — 面向浏览器的交互可视化，大数据量流式更新。
- [Datashader](https://datashader.org/) — 大数据量栅格化渲染，百万点图也能交互。
- [hvPlot](https://hvplot.holoviz.org/) — pandas/xarray 的一行式交互绘图，HoloViz 生态入口。
- [HoloViz Panel](https://panel.holoviz.org/) — 把 notebook 分析变成可交互的数据应用。
- [Dash](https://dash.plotly.com/) — Plotly 的仪表盘框架，回调驱动、部署简单。
- [Streamlit](https://streamlit.io/) — 脚本式数据应用，几行代码起一个内部工具。
- [Gradio](https://www.gradio.app/) — 快速给模型搭 Web demo，输入输出组件齐全。
- [Shiny for Python](https://shiny.posit.co/py/) — 响应式数据应用框架，R Shiny 的 Python 版本。
- [PyGWalker](https://github.com/Kanaries/pygwalker) — 把 DataFrame 变成 Tableau 式拖拽分析界面。
- [PyVista](https://pyvista.org/) — VTK 的 Python 封装，3D 可视化与网格分析。
- [ydata-profiling](https://docs.profiling.ydata.ai/) — 一行代码生成数据画像报告，EDA 快速摸底。
- [Graphviz](https://graphviz.readthedocs.io/) — Graphviz 的 Python 接口，代码生成关系图与流程图。

## 文件与文档处理

本地与云端文件的读写、文档解析与格式转换。

- [fsspec](https://filesystem-spec.readthedocs.io/) — 统一本地、S3、HDFS 等文件系统接口，数据读写不必关心存储。
- [openpyxl](https://openpyxl.readthedocs.io/) — 读写 xlsx/xlsm，公式、样式与图表都支持。
- [XlsxWriter](https://xlsxwriter.readthedocs.io/) — 只写 Excel，格式、图表与条件格式能力强。
- [python-docx](https://python-docx.readthedocs.io/) — 创建与修改 Word 文档，段落、表格与样式。
- [python-pptx](https://python-pptx.readthedocs.io/) — 生成与编辑 PowerPoint，幻灯片与占位符可编程。
- [pypdf](https://pypdf.readthedocs.io/) — PDF 拆分、合并、旋转与元数据操作。
- [pdfplumber](https://github.com/jsvine/pdfplumber) — PDF 文本与表格抽取，带坐标信息。
- [camelot-py](https://camelot-py.readthedocs.io/) — PDF 表格抽取，lattice 与 stream 两种模式。
- [PyMuPDF](https://pymupdf.readthedocs.io/) — 高性能 PDF 渲染、解析与编辑。
- [ReportLab](https://docs.reportlab.com/) — 程序化生成 PDF，报表、发票与排版都可控。
- [WeasyPrint](https://weasyprint.org/) — HTML/CSS 转 PDF，报表与网页排版直接输出。
- [pypandoc](https://pypi.org/project/pypandoc/) — Pandoc 的 Python 封装，Markdown、DOCX、PDF 等格式互转。
- [Unstructured](https://unstructured.io/) — 把 PDF、HTML、DOCX 等拆成结构化片段，RAG 预处理常用。
- [Docling](https://docling-project.github.io/docling/) — IBM 的文档解析工具，版面、表格与阅读顺序识别。
- [MarkItDown](https://github.com/microsoft/markitdown) — 把 Office、PDF 等转成 Markdown，喂给 LLM 之前常用。

## 地理空间

矢量、栅格、投影与地图可视化，处理地理数据的 Python 栈。

- [GeoPandas](https://geopandas.org/) — 在 pandas 上扩展地理数据类型与空间操作。
- [Shapely](https://shapely.readthedocs.io/) — 平面几何对象与谓词运算，空间分析的基础库。
- [rasterio](https://rasterio.readthedocs.io/) — 栅格数据的读写与重投影，GeoTIFF 处理常用。
- [Fiona](https://fiona.readthedocs.io/) — 矢量数据格式的读写，GeoJSON 与 Shapefile 都支持。
- [pyproj](https://pyproj4.github.io/pyproj/stable/) — 坐标参考系与投影转换，PROJ 的 Python 接口。
- [rioxarray](https://github.com/corteva/rioxarray) — xarray 的栅格扩展，带地理坐标的多维数组。
- [OSMnx](https://osmnx.readthedocs.io/) — 下载与分析 OpenStreetMap 路网，城市网络研究常用。
- [PySAL](https://pysal.org/) — 空间统计分析库族，空间权重、自相关与空间回归。
- [H3](https://h3geo.org/) — Uber 的六边形网格索引，全球空间聚合与可视化。
- [Folium](https://python-visualization.github.io/folium/) — 用 Leaflet 做交互地图，notebook 里直接出图。
- [leafmap](https://leafmap.org/) — 交互地图与地理空间分析，notebook 里快速出图。
- [geemap](https://geemap.org/) — Google Earth Engine 的 Python 接口，遥感数据探索。
- [Cartopy](https://scitools.org.uk/cartopy/docs/latest/) — 地图投影与地理特征绘制，Matplotlib 的地图扩展。
- [contextily](https://contextily.readthedocs.io/) — 给静态地图加底图，Web 瓦片直接铺到 Matplotlib。
- [geopy](https://geopy.readthedocs.io/) — 地理编码与距离计算，Nominatim 等服务的客户端。
- [MovingPandas](https://movingpandas.org/) — 轨迹数据的清洗、分段与移动分析。

## 科学计算

数值、符号、并行与领域科学；Python 的起家地盘。

- [NumPy](https://numpy.org/) — 多维数组与数值计算的基础，科学栈的共同依赖。
- [SciPy](https://scipy.org/) — 基于 NumPy 的科学计算库，优化、信号与统计齐全。
- [SymPy](https://www.sympy.org/) — 符号数学库，代数、微积分与公式推导。
- [Numba](https://numba.pydata.org/) — 用 JIT 加速数值函数，@njit 一行起飞。
- [CuPy](https://cupy.dev/) — NumPy 的 GPU 实现，接口兼容、迁移成本低。
- [numexpr](https://github.com/pydata/numexpr) — 加速 NumPy 表达式的求值，减少临时数组。
- [mpi4py](https://mpi4py.readthedocs.io/) — MPI 的 Python 绑定，多机并行计算。
- [joblib](https://joblib.readthedocs.io/) — 轻量并行与模型持久化，scikit-learn 的默认搭档。
- [Ray](https://www.ray.io/) — 分布式计算框架，任务、Actor 与 ML 训练都能扩。
- [xarray](https://xarray.dev/) — 带标签的多维数组，气候与地球科学常用。
- [Zarr](https://zarr.dev/) — 分块压缩数组存储，云上与并行读写的现代格式。
- [h5py](https://docs.h5py.org/) — HDF5 文件读写，大规模科学数据的经典容器。
- [Pint](https://pint.readthedocs.io/) — 物理单位与量纲计算，避免单位换算错误。
- [Astropy](https://www.astropy.org/) — 天文与天体物理核心库，坐标、单位与 FITS 处理。
- [NetworkX](https://networkx.org/) — 图与网络分析，图算法、生成器与可视化接口。

## 生物信息

序列、结构、组学与单细胞分析，生命科学的 Python 栈。

- [Biopython](https://biopython.org/) — 序列、结构、比对与 PubMed 访问，生物信息的基础库。
- [PySAM](https://pysam.readthedocs.io/) — SAM/BAM/CRAM 文件读写，测序数据处理常用。
- [pyfaidx](https://github.com/mdshw5/pyfaidx) — FASTA 索引与随机访问，大基因组文件读取快。
- [PyRanges](https://pyranges.readthedocs.io/) — 基因组区间操作，类似 pandas 的区间连接与重叠计算。
- [scikit-bio](https://scikit.bio/) — 生物信息学的算法与数据结构，序列与多样性分析。
- [Scanpy](https://scanpy.readthedocs.io/) — 单细胞 RNA 测序分析，预处理、聚类与可视化。
- [AnnData](https://anndata.readthedocs.io/) — 单细胞数据的标准容器，X/obs/var 结构清晰。
- [scvi-tools](https://scvi-tools.org/) — 单细胞深度生成模型，降维、整合与差异分析。
- [PyDESeq2](https://pydeseq2.readthedocs.io/) — RNA-seq 差异表达分析，DESeq2 的 Python 实现。
- [GSEApy](https://gseapy.readthedocs.io/) — 基因集富集分析，GO/KEGG 与 GSEA 都支持。
- [Biotite](https://www.biotite-python.org/) — 分子结构与序列分析，生物信息学的现代工具包。
- [MDAnalysis](https://www.mdanalysis.org/) — 分子动力学轨迹分析，蛋白与膜体系常用。
- [RDKit](https://www.rdkit.org/) — 化学信息学工具包，分子描述符、指纹与子结构检索。
- [DeepChem](https://deepchem.io/) — 面向药物发现的深度学习库，分子性质预测。
- [PyMOL](https://pymol.org/) — 分子可视化与结构分析，脚本化渲染常用。
- [Snakemake](https://snakemake.readthedocs.io/) — 生信流水线编排，规则式工作流与集群调度。

## 机器学习

经典模型、统计建模、调参与可解释性；不含深度学习。

- [scikit-learn](https://scikit-learn.org/) — 经典机器学习的事实标准，API 统一、文档优秀。
- [XGBoost](https://xgboost.readthedocs.io/) — 梯度提升树的高性能实现，表格数据常胜选手。
- [LightGBM](https://lightgbm.readthedocs.io/) — 微软的梯度提升框架，训练快、内存省。
- [CatBoost](https://catboost.ai/) — Yandex 的梯度提升库，类别特征处理省心。
- [statsmodels](https://www.statsmodels.org/) — 统计建模与假设检验，回归、时间序列都覆盖。
- [PyMC](https://www.pymc.io/) — 贝叶斯建模与概率编程，MCMC 与变分推断。
- [Prophet](https://facebook.github.io/prophet/) — 可解释的时间序列预测，趋势与季节性自动拆解。
- [sktime](https://www.sktime.net/) — 统一的时间序列工具包，预测、分类与标注。
- [Optuna](https://optuna.org/) — 超参数优化框架，剪枝与分布式搜索好用。
- [PyCaret](https://pycaret.gitbook.io/docs/) — 低代码 AutoML，预处理、调参与模型对比一条龙。
- [SHAP](https://shap.readthedocs.io/) — 模型解释工具，特征贡献可视化。
- [LIME](https://lime-ml.readthedocs.io/) — 局部可解释性，解释单条预测的特征贡献。
- [imbalanced-learn](https://imbalanced-learn.org/) — 类别不平衡的采样与集成方法，兼容 sklearn。
- [Feature-engine](https://feature-engine.trainindata.com/) — 特征工程工具箱，缺失值、编码与变换按 sklearn 风格组合。

## 量化金融

行情、回测、组合与衍生品定价，金融数据的 Python 工具。

- [backtrader](https://www.backtrader.com/) — 老牌回测框架，策略、指标与经纪商接口齐全。
- [backtesting.py](https://kernc.github.io/backtesting.py/) — 轻量回测框架，单文件策略与交互式结果图。
- [vectorbt](https://vectorbt.dev/) — 向量化回测与参数扫描，大批量策略实验快。
- [zipline-reloaded](https://zipline.ml4trading.io/) — Zipline 的维护分支，事件驱动回测与因子研究。
- [NautilusTrader](https://nautilustrader.io/) — 高性能交易与回测平台，事件驱动、支持实盘。
- [vnpy](https://www.vnpy.com/) — 中文量化交易平台，行情、交易网关与策略引擎一体。
- [QuantLib](https://www.quantlib.org/) — 衍生品定价与风险模型，量化金融的参考库。
- [ccxt](https://ccxt.com/) — 统一加密货币交易所 API，行情与交易对接。
- [yfinance](https://ranaroussi.github.io/yfinance/) — Yahoo Finance 行情下载，快速取日线与基本面。
- [akshare](https://akshare.akfamily.xyz/) — 中文金融数据接口，A 股、期货、宏观与另类数据。
- [OpenBB](https://openbb.co/) — 开源投资研究平台，行情、基本面与宏观数据统一入口。
- [pandas-ta-classic](https://xgboosted.github.io/pandas-ta-classic/) — pandas 技术指标库的社区维护版，内置 200 多个指标。
- [TA-Lib](https://ta-lib.org/) — 技术分析指标的 C 库绑定，计算速度快。
- [PyPortfolioOpt](https://pyportfolioopt.readthedocs.io/) — 组合优化，均值方差、风险平价与 Black-Litterman。
- [riskfolio-lib](https://riskfolio-lib.readthedocs.io/) — 风险与组合优化库，CVaR、层次风险平价等模型。
- [arch](https://arch.readthedocs.io/) — 金融时间序列的 ARCH/GARCH 模型与波动率分析。
- [QuantStats](https://github.com/ranaroussi/quantstats) — 策略绩效报告，收益、回撤与风险指标一键出图。

## 深度学习

训练框架、分布式、预训练模型与微调工具链。

- [PyTorch](https://pytorch.org/) — 动态图深度学习框架，研究与工业界的主流选择。
- [TensorFlow](https://www.tensorflow.org/) — Google 的深度学习平台，部署与生产工具链完整。
- [JAX](https://jax.readthedocs.io/) — 函数式数值计算与自动微分，TPU 与编译优化见长。
- [Flax](https://flax.readthedocs.io/) — JAX 的神经网络层，函数式模型定义与训练。
- [Keras](https://keras.io/) — 高层深度学习 API，可跑在 JAX、TensorFlow 与 PyTorch 上。
- [Lightning](https://lightning.ai/) — PyTorch 的训练脚手架，把工程细节收进 Trainer。
- [Accelerate](https://huggingface.co/docs/accelerate/) — 几行代码把 PyTorch 训练搬到多卡与混合精度。
- [DeepSpeed](https://www.deepspeed.ai/) — 微软的大模型训练优化库，ZeRO 与推理加速。
- [Transformers](https://huggingface.co/docs/transformers/) — 预训练模型的事实标准库，NLP、视觉与语音都覆盖。
- [Diffusers](https://pypi.org/project/diffusers/) — 扩散模型工具箱，图像与视频生成的主流实现。
- [timm](https://github.com/huggingface/pytorch-image-models) — PyTorch 视觉模型与预训练权重集合。
- [PEFT](https://huggingface.co/docs/peft/) — 参数高效微调，LoRA 等方法的统一接口。
- [TRL](https://huggingface.co/docs/trl/) — LLM 后训练工具，SFT、DPO 与 GRPO 都有。
- [bitsandbytes](https://pypi.org/project/bitsandbytes/) — 训练与推理的量化库，8-bit/4-bit 显存优化。
- [Unsloth](https://docs.unsloth.ai/) — 快速微调工具，LoRA/QLoRA 训练提速、省显存。
- [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/) — 图神经网络库，图数据、采样与 GNN 层齐全。
- [Gymnasium](https://gymnasium.farama.org/) — 强化学习环境的标准 API，Gym 的维护后继。
- [Stable-Baselines3](https://stable-baselines3.readthedocs.io/) — PyTorch 实现的强化学习算法库，PPO/SAC 等开箱即用。

## 计算机视觉

图像处理、检测分割、OCR 与视觉工具链，不含训练框架。

- [OpenCV](https://opencv.org/) — 计算机视觉基础库，图像处理、检测与视频分析。
- [Pillow](https://python-pillow.org/) — 图像读写与基础处理，Python 图像栈的通用底座。
- [scikit-image](https://scikit-image.org/) — 面向科学图像的算法库，分割、滤波与形态学。
- [Albumentations](https://albumentations.ai/) — 视觉数据增强，检测与分割任务的标注同步变换。
- [Kornia](https://kornia.github.io/) — 基于 PyTorch 的可微视觉算子，训练管线内直接用。
- [MediaPipe](https://mediapipe.dev/) — Google 的实时视觉管线，人脸、姿态与手部关键点开箱即用。
- [Ultralytics](https://docs.ultralytics.com/) — YOLOv5/v8/YOLO11 等 Ultralytics 系模型的官方库。
- [SAM 2](https://github.com/facebookresearch/sam2) — Meta 的可提示分割模型，图像与视频都能分割。
- [Detectron2](https://detectron2.readthedocs.io/) — Facebook 的检测与分割框架，模型库与训练流程完整。
- [Open3D](https://pypi.org/project/open3d/) — 3D 数据处理库，点云、网格与 RGB-D 管线。
- [EasyOCR](https://github.com/JaidedAI/EasyOCR) — 开箱即用的 OCR，支持 80 多种语言。
- [PaddleOCR](https://www.paddleocr.ai/) — 飞桨的 OCR 与文档解析工具，中文场景常用。
- [Supervision](https://supervision.roboflow.com/) — 检测与分割结果的标注和追踪工具，可视化省事。
- [FiftyOne](https://docs.voxel51.com/) — 视觉数据集管理与模型分析，bad case 排查常用。
- [Wand](https://docs.wand-py.org/) — ImageMagick 的 Python 绑定，批量图像转换与处理。

## 自然语言处理

分词、句法、向量与经典 NLP 工具链；不含 LLM 应用。

- [spaCy](https://spacy.io/) — 工业级 NLP 库，分词、实体、句法与流水线。
- [NLTK](https://www.nltk.org/) — 教学与研究常用的 NLP 工具箱，语料与算法齐全。
- [Stanza](https://stanfordnlp.github.io/stanza/) — Stanford 的多语言 NLP 库，分词、词性与句法标注。
- [Flair](https://flairnlp.github.io/) — NLP 框架，序列标注、NER 与预训练嵌入上手快。
- [Gensim](https://radimrehurek.com/gensim/) — 主题建模与词向量，Word2Vec 与 LDA 的经典实现。
- [BERTopic](https://maartengr.github.io/BERTopic/) — 基于嵌入与聚类的主题建模，保留主题词与层次结构。
- [sentence-transformers](https://sbert.net/) — 句向量与重排模型的标准库，RAG 检索常用。
- [tokenizers](https://huggingface.co/docs/tokenizers/) — Hugging Face 的高性能分词器，训练与推理共用。
- [SentencePiece](https://pypi.org/project/sentencepiece/) — 无监督子词分词，T5、LLaMA 等模型的常用分词器。
- [fastText](https://fasttext.cc/) — Facebook 的文本分类与词向量库，轻量高效。
- [jieba](https://github.com/fxsjy/jieba) — 中文分词的事实标准，简单、快、可自定义词典。
- [HanLP](https://hanlp.hankcs.com/) — 中文 NLP 工具包，分词、NER 与依存句法覆盖全。
- [OpenCC](https://pypi.org/project/OpenCC/) — 简繁转换与异体字处理，中文文本预处理常用。
- [pypinyin](https://github.com/mozillazg/python-pinyin) — 汉字转拼音，覆盖多音字与词组读音。

## LLM 与 Agent

LLM 应用、RAG、Agent 编排与结构化输出，最活跃的前沿。

- [LangChain](https://www.langchain.com/) — LLM 应用编排的主流框架，模型、工具与记忆抽象齐全。
- [LangGraph](https://www.langchain.com/langgraph) — 有状态 Agent 编排，图结构适合长流程与人工介入。
- [LlamaIndex](https://www.llamaindex.ai/) — 面向 RAG 的数据框架，索引、检索与查询引擎。
- [Haystack](https://haystack.deepset.ai/) — 生产级 RAG 与搜索框架，组件化流水线。
- [DSPy](https://dspy.ai/) — 用程序化方式优化 LLM 提示与流水线。
- [Pydantic AI](https://ai.pydantic.dev/) — 类型安全的 Agent 框架，结构化输出与依赖注入。
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — OpenAI 官方的多 Agent 编排 SDK，轻量、可追踪。
- [AutoGen](https://microsoft.github.io/autogen/) — 微软的多 Agent 对话与协作框架，支持工具调用与人在回路。
- [CrewAI](https://www.crewai.com/) — 角色化多 Agent 协作框架，任务分工与流程直观。
- [Agno](https://www.agno.com/) — 轻量多 Agent 框架，强调记忆、知识与工具集成。
- [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/overview/) — 微软的 LLM 编排 SDK，插件、记忆与规划器齐全。
- [smolagents](https://huggingface.co/docs/smolagents/) — Hugging Face 的轻量 Agent 框架，代码即动作。
- [LiteLLM](https://docs.litellm.ai/) — 多供应商 LLM 统一调用与代理层，成本与限流可统一管理。
- [Instructor](https://python.useinstructor.com/) — 用 Pydantic 从 LLM 抽取结构化数据，重试与校验内置。
- [Outlines](https://dottxt-ai.github.io/outlines/) — 约束 LLM 输出格式，保证 JSON、正则与语法合法。
- [Guardrails AI](https://pypi.org/project/guardrails-ai/) — 给 LLM 输出加校验与约束，拦截不合规内容。
- [Ragas](https://docs.ragas.io/) — RAG 评估框架，检索质量与生成忠实度可量化。
- [Mem0](https://mem0.ai/) — 给 Agent 加长期记忆，抽取、存储与检索用户偏好。
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) — Model Context Protocol 的官方 Python SDK，接工具与数据源。

## MLOps 与推理服务

实验追踪、特征、部署与高性能推理，把模型送上线。

- [MLflow](https://mlflow.org/) — 实验追踪、模型注册与部署，开源 MLOps 的默认起点。
- [Weights & Biases](https://wandb.ai/) — 实验追踪与可视化，团队协作与报告好用。
- [DVC](https://dvc.org/) — 数据与模型版本控制，Git 之外的实验管理。
- [ClearML](https://clear.ml/) — 实验管理、编排与模型部署一体的 MLOps 平台。
- [Feast](https://feast.dev/) — 特征存储，训练与线上推理共用同一份特征定义。
- [Hydra](https://hydra.cc/) — 层次化配置管理，实验参数组合与覆盖。
- [Metaflow](https://metaflow.org/) — ML 工作流编排，把数据、训练与部署串成可复现的流。
- [BentoML](https://www.bentoml.com/) — 把模型打包成可部署的服务，支持多框架。
- [MLServer](https://mlserver.readthedocs.io/) — 多模型推理服务器，支持 V2 协议与自适应批处理。
- [vLLM](https://docs.vllm.ai/) — 高吞吐 LLM 推理引擎，PagedAttention 管理显存。
- [SGLang](https://docs.sglang.ai/) — 高性能 LLM 服务框架，结构化输出与多模态支持。
- [LMDeploy](https://github.com/InternLM/lmdeploy) — InternLM 的推理部署工具，量化、批处理与服务化一体。
- [ONNX Runtime](https://onnxruntime.ai/) — 跨框架推理运行时，CPU/GPU 与多平台部署。
- [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) — llama.cpp 的 Python 绑定，本地跑 GGUF 模型。
- [Ollama](https://ollama.com/) — 本地运行开源大模型的运行时，一条命令拉取与推理。

## 自动化与云

配置管理、云 SDK、容器与 K8s，运维侧的 Python。

- [Ansible](https://www.ansible.com/) — 无 Agent 的配置管理与编排，Python 生态的运维标准。
- [Molecule](https://ansible.readthedocs.io/projects/molecule/) — Ansible 角色的开发与测试框架，多驱动验证 playbook。
- [Fabric](https://www.fabfile.org/) — 基于 SSH 的远程执行与部署脚本库。
- [Invoke](https://www.pyinvoke.org/) — 用 Python 写任务脚本，Makefile 的现代替代。
- [Paramiko](https://www.paramiko.org/) — SSHv2 协议库，Fabric 与大量运维工具的底层。
- [Netmiko](https://github.com/ktbyers/netmiko) — 多厂商网络设备的 SSH 自动化，批量下发配置。
- [boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html) — AWS 官方 SDK，几乎所有 AWS 服务都有客户端。
- [AWS CDK](https://aws.amazon.com/cdk/) — 用 Python 定义 AWS 基础设施，合成 CloudFormation 部署。
- [Azure SDK for Python](https://learn.microsoft.com/en-us/azure/developer/python/) — Azure 官方 SDK，覆盖存储、身份与云资源管理。
- [Google Cloud Storage](https://pypi.org/project/google-cloud-storage/) — GCP 对象存储客户端，配合 boto3 覆盖多云场景。
- [Pulumi](https://www.pulumi.com/) — 用 Python 写基础设施即代码，多云资源统一编排。
- [Docker SDK for Python](https://docker-py.readthedocs.io/) — Docker Engine API 的 Python 客户端，容器操作脚本化。
- [Kubernetes client](https://github.com/kubernetes-client/python) — Kubernetes 官方 Python 客户端，集群操作自动化。
- [Kopf](https://kopf.readthedocs.io/) — Kubernetes Operator 的 Python 框架，用 CRD 扩展集群。
- [psutil](https://github.com/giampaolo/psutil) — 系统与进程信息采集，监控脚本的基础件。

## 日志与可观测

结构化日志、指标、追踪与错误上报，生产三件套。

- [structlog](https://www.structlog.org/) — 结构化日志库，键值字段与处理器链。
- [loguru](https://github.com/Delgan/loguru) — 开箱即用的日志库，格式、轮转与异常栈都省心。
- [OpenTelemetry](https://opentelemetry.io/) — 厂商中立的遥测标准，traces、metrics 与 logs 统一采集。
- [Prometheus client](https://github.com/prometheus/client_python) — Prometheus 指标暴露，Counter/Gauge/Histogram 齐全。
- [Sentry SDK](https://docs.sentry.io/platforms/python/) — 错误与性能监控，异常上报与堆栈聚合。
- [Logfire](https://logfire.pydantic.dev/) — Pydantic 出品的可观测 SDK，兼容 OpenTelemetry。
- [ddtrace](https://docs.datadoghq.com/tracing/trace_collection/dd_libraries/python/) — Datadog 的 APM 探针，自动追踪、指标与性能分析。
- [Pyroscope](https://grafana.com/oss/pyroscope/) — 持续性能剖析，火焰图定位 CPU 热点。

## 安全

依赖审计、密钥、加密、鉴权与供应链安全。

- [Bandit](https://bandit.readthedocs.io/) — 静态扫描 Python 代码中的常见安全问题。
- [Semgrep](https://semgrep.dev/) — 多语言静态分析，规则可定制、CI 集成方便。
- [pip-audit](https://pypi.org/project/pip-audit/) — 审计依赖漏洞，基于 OSV 与 PyPA 公告库。
- [Safety](https://safetycli.com/) — 依赖漏洞扫描与许可证检查，CLI 与 CI 都可用。
- [detect-secrets](https://github.com/Yelp/detect-secrets) — 检测代码与配置中的密钥泄漏，提交前拦截。
- [cryptography](https://cryptography.io/) — 加密原语与证书处理，Python 安全库的地基。
- [PyNaCl](https://pynacl.readthedocs.io/) — libsodium 的绑定，签名、加密与密钥交换。
- [bcrypt](https://pypi.org/project/bcrypt/) — bcrypt 密码哈希的常用实现，老系统与兼容场景仍在用。
- [argon2-cffi](https://argon2-cffi.readthedocs.io/) — Argon2 密码哈希的主流 Python 绑定，现代密码存储常用。
- [Authlib](https://authlib.org/) — OAuth、OIDC 与 JWT 的完整实现，服务端与客户端都覆盖。
- [PyJWT](https://pyjwt.readthedocs.io/) — JWT 编解码的轻量实现，Authlib 之外的常用选择。
- [python-jose](https://python-jose.readthedocs.io/) — JOSE、JWT、JWS 与 JWE 的 Python 实现。
- [itsdangerous](https://itsdangerous.palletsprojects.com/) — 签名与限时令牌，安全地传递不可信数据。
- [fido2](https://pypi.org/project/fido2/) — FIDO2/WebAuthn 客户端与服务端实现，Passkey 登录常用。
- [pyotp](https://pyauth.github.io/pyotp/) — TOTP/HOTP 一次性密码，双因素认证的常用实现。
- [keyring](https://keyring.readthedocs.io/) — 把密钥交给系统钥匙串，避免明文存储。
- [hvac](https://hvac.readthedocs.io/) — HashiCorp Vault 客户端，集中管理密钥与动态凭证。
- [nh3](https://nh3.readthedocs.io/) — HTML 消毒库，渲染用户内容前清掉危险标签。

## 桌面与 GUI

本地桌面应用：跨平台 UI、原生控件与打包交付。

- [PySide6](https://doc.qt.io/qtforpython-6/) — Qt 官方 Python 绑定，LGPL 许可、控件完整。
- [PyQt6](https://www.riverbankcomputing.com/software/pyqt/) — Qt 的成熟 Python 绑定，商业项目常见。
- [QtPy](https://pypi.org/project/QtPy/) — 统一 PyQt 与 PySide 的薄封装，库和工具切换 Qt 绑定更方便。
- [wxPython](https://wxpython.org/) — 原生控件封装的跨平台 GUI 库。
- [PyGObject](https://pygobject.gnome.org/) — GTK 的 Python 绑定，GNOME 桌面与原生控件。
- [Kivy](https://kivy.org/) — 面向触控与移动端的跨平台 UI 框架。
- [Flet](https://flet.dev/) — 用 Python 写 Flutter 风格界面，桌面与 Web 都能跑。
- [Toga](https://toga.readthedocs.io/) — BeeWare 的原生控件抽象，一套代码多平台。
- [NiceGUI](https://nicegui.io/) — 基于浏览器的 Python UI，本地与远程部署都简单。
- [pywebview](https://pywebview.flowrl.com/) — 用系统 WebView 包一个 Python 桌面应用。
- [Dear PyGui](https://github.com/hoffstadt/DearPyGui) — GPU 加速的即时模式 GUI，适合工具与可视化面板。
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) — 给 Tkinter 换现代外观，学习成本低。
- [Tkinter](https://docs.python.org/3/library/tkinter.html) — 标准库自带的 GUI 工具包，零依赖做小工具最快。

## 图形与多媒体

2D/3D 图形、游戏引擎、动画与音视频处理。

- [pygame-ce](https://pyga.me/) — pygame 的社区维护版，2D 游戏与多媒体原型。
- [Arcade](https://api.arcade.academy/) — 面向教学的 2D 游戏框架，API 简单、上手快。
- [pyglet](https://pyglet.readthedocs.io/) — 跨平台窗口与多媒体库，轻量游戏与可视化。
- [Panda3D](https://www.panda3d.org/) — 迪士尼开源的 3D 引擎，Python 脚本直接驱动。
- [Ren'Py](https://www.renpy.org/) — 视觉小说引擎，剧本、立绘与分支叙事。
- [moderngl](https://moderngl.readthedocs.io/) — 现代 OpenGL 的 Python 封装，GPU 渲染与计算。
- [PyOpenGL](https://pyopengl.sourceforge.net/) — OpenGL 的 Python 绑定，底层图形编程。
- [pycairo](https://pycairo.readthedocs.io/) — Cairo 的 Python 绑定，2D 矢量绘图与 PDF/SVG 输出。
- [Manim](https://www.manim.community/) — 源自 3Blue1Brown 的数学动画引擎，用代码生成讲解视频。
- [trimesh](https://trimesh.org/) — 三角网格的读写与几何处理，STL、OBJ、GLTF 等格式。
- [MoviePy](https://zulko.github.io/moviepy/) — 脚本化视频剪辑，剪切、拼接与特效。
- [PyAV](https://pyav.org/) — FFmpeg 的 Python 绑定，音视频编解码与帧处理。
- [imageio](https://imageio.readthedocs.io/) — 图像、视频与 GIF 的统一读写接口，底层可接 FFmpeg 与 Pillow。
- [pydub](https://github.com/jiaaro/pydub) — 高层音频处理，切片、拼接与格式转换。
- [soundfile](https://python-soundfile.readthedocs.io/) — 基于 libsndfile 的音频读写，WAV/FLAC/OGG 与 NumPy 数组直通。
- [sounddevice](https://python-sounddevice.readthedocs.io/) — PortAudio 的 NumPy 接口，实时录音与播放。
- [librosa](https://librosa.org/) — 音频与音乐分析，特征提取与节奏检测。
- [faster-whisper](https://pypi.org/project/faster-whisper/) — Whisper 的快速重实现，语音转文字更快、显存更省。

## 嵌入式与硬件

MicroPython、CircuitPython 与硬件外设，跑在板子上。

- [MicroPython](https://micropython.org/) — 为微控制器裁剪的 Python，ESP32、RP2040 与 STM32 都能跑。
- [CircuitPython](https://circuitpython.org/) — Adafruit 维护的 MicroPython 分支，教学与硬件上手快。
- [Adafruit Blinka](https://github.com/adafruit/Adafruit_Blinka) — 在树莓派等 Linux 单板机上运行 CircuitPython 硬件库的兼容层。
- [mpremote](https://docs.micropython.org/en/latest/reference/mpremote.html) — MicroPython 官方命令行工具，负责文件传输、REPL 与设备挂载。
- [esptool](https://docs.espressif.com/projects/esptool/) — ESP 芯片的烧录与串口工具，MicroPython 部署常用。
- [gpiozero](https://gpiozero.readthedocs.io/) — 树莓派 GPIO 的高层封装，传感器与电机控制简单。
- [lgpio](https://pypi.org/project/lgpio/) — 树莓派的现代 GPIO 库，Pi 5 上 gpiozero 的底层实现。
- [RPi.GPIO](https://pypi.org/project/RPi.GPIO/) — 树莓派 GPIO 的经典库，老项目仍在用。
- [python-periphery](https://github.com/vsergeev/python-periphery) — Linux 下统一的 GPIO、I2C、SPI、PWM 与串口访问，纯 Python。
- [smbus2](https://smbus2.readthedocs.io/) — I2C/SMBus 通信库，读传感器与扩展板常用。
- [pyserial](https://pyserial.readthedocs.io/) — 串口通信库，跨平台访问 COM 与 USB 串口。
- [Bleak](https://bleak.readthedocs.io/) — 跨平台 BLE 客户端，异步 API。
- [pyusb](https://pyusb.github.io/pyusb/) — USB 设备访问库，基于 libusb。
- [pymodbus](https://pymodbus.readthedocs.io/) — Modbus RTU/TCP 协议栈，连接 PLC 与工业传感器。

## 社区与学习

社区、会议、通讯、课程与趋势数据，紧跟生态脉搏。

- [Python Software Foundation](https://www.python.org/psf/) — Python 的官方基金会，社区治理与项目资金的后盾。
- [Python Discuss](https://discuss.python.org/) — 官方 Discourse 论坛，语言设计、打包与社区事务的主要讨论区。
- [PyLadies](https://pyladies.com/) — 面向女性的全球 Python 社区，本地小组与导师计划。
- [PyData](https://pydata.org/) — 数据与科学计算社区，全球本地 Meetup 与会议。
- [PyCon US](https://us.pycon.org/) — 北美 PyCon，年度社区聚会与演讲的主场。
- [EuroPython](https://europython.eu/) — 欧洲旗舰 Python 会议，每年轮换城市，演讲与教程并重。
- [PyCon China](https://cn.pycon.org/) — 中国 Python 开发者的年度聚会，中文演讲与社区交流。
- [Python 官方教程](https://docs.python.org/3/tutorial/) — 官方入门教程，从语法、数据结构到模块、异常与标准库概览。
- [Real Python](https://realpython.com/) — 高质量 Python 教程站，从入门到进阶都有。
- [Python Morsels](https://www.pythonmorsels.com/) — 每周一个小练习，适合持续打磨语言细节。
- [PyVideo](https://pyvideo.org/) — Python 会议演讲视频归档，按会议与标签检索。
- [Awesome Python](https://github.com/vinta/awesome-python) — 按类型整理的 Python 库清单，找库时的参考目录。
- [pydevtools](https://pydevtools.com/) — 现代 Python 工具链手册，选型与配置的实践指南。
- [PyCoder's Weekly](https://pycoders.com/) — 每周 Python 新闻与文章精选，覆盖生态动态。
- [Python Weekly](https://www.pythonweekly.com/) — 每周邮件通讯，库、教程与行业新闻。
- [Talk Python To Me](https://talkpython.fm/) — 老牌 Python 播客，访谈作者与维护者。
- [Python Bytes](https://pythonbytes.fm/) — 每周 Python 新闻播客，短平快覆盖生态动态。
- [Django Chat](https://djangochat.com/) — Django 社区播客，框架实践与维护者访谈。
- [Python Insider](https://blog.python.org/) — Python 官方博客，版本发布与社区公告的第一手来源。
- [Python Developers Survey](https://lp.jetbrains.com/python-developers-survey-2024/) — JetBrains 与 PSF 的年度调查结果，看生态趋势与工具采用度。
- [PyPI Stats](https://pypistats.org/) — PyPI 包的下载量统计，判断库的采用度。

## 贡献

发现遗漏或失效的项目，欢迎提交 PR。请按分类收录，每个项目附一句话说明它解决什么问题；提交前运行 `npm run format` 统一格式。

编辑 `data/sections/` 下的 JSON 文件后运行 `npm run build` 重新生成 README，不要直接修改本文件。

提交前可运行 `npm run check:links` 抽查外链，失效链接请替换或移除。

## 许可

[MIT](LICENSE) © ai-magpie
