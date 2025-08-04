# `prompts.py` 代码解读：类与函数功能说明

## 核心功能概述
该文件是 NLWeb 项目中提示词管理的核心模块，负责**提示词的加载、查找、变量填充及执行调用**，通过 XML 配置文件实现不同类型（如 `Recipe`、`RealEstate`）和场景的提示词定制化管理。


## 主要类与函数解析

### 1. `PromptRunner` 类
- **功能**：封装提示词的查找、填充和调用 LLM 的完整流程，是提示词执行的核心入口。
- **关键方法**：
  - `__init__(self, handler)`：初始化时接收 `handler` 对象（包含上下文信息，如查询、站点、历史对话等）。
  - `get_prompt(self, prompt_name)`：根据 `prompt_name`、当前 `item_type` 和 `site` 查找对应的提示词模板和返回结构（调用 `find_prompt` 实现）。
  - `async run_prompt(self, prompt_name, level="low", verbose=False, timeout=8)`：
    1. 查找提示词模板并填充变量（调用 `fill_prompt`）。
    2. 调用 `ask_llm` 与大模型交互，传入填充后的提示词和预期返回结构。
    3. 返回大模型响应，包含错误处理和日志记录。


### 2. 初始化与配置函数
- `init_prompts(files=["prompts.xml"])`：
  - 加载指定的 XML 提示词配置文件（默认 `prompts.xml`），解析为 XML 根节点并存储在 `prompt_roots` 中。
  - 支持多文件加载，为后续提示词查找提供数据源。

- `super_class_of(child_class, parent_class)`：
  - 判断类型继承关系，核心规则：
    - 任何类型都默认继承自基础类型 `{http://nlweb.ai/base}Item`。
    - 自身是自身的父类（如 `Recipe` 继承自 `Recipe`）。
  - 用于提示词查找时的父类 fallback 逻辑（若子类无对应提示词，使用父类提示词）。


### 3. 提示词查找与缓存函数
- `find_prompt(site, item_type, prompt_name)`：
  - **核心逻辑**：根据 `site`（站点）、`item_type`（数据类型）、`prompt_name`（提示词名称）查找对应的提示词模板和返回结构。
  - **查找优先级**：
    1. 优先查找站点（`Site` 标签）下对应类型的提示词。
    2. 若未找到，查找通用类型（基于 `super_class_of` 继承关系）的提示词。
  - **缓存机制**：结果缓存到 `cached_prompts`，避免重复解析 XML。

- `get_cached_values(site, item_type, prompt_name)`：
  - 从 `cached_prompts` 中获取缓存的提示词结果，提升查找效率。


### 4. 提示词变量处理函数
- `extract_variables_from_prompt(prompt)`：
  - 从提示词模板中提取 `{variable}` 格式的变量（如 `{request.query}`），返回变量集合。

- `get_prompt_variables_from_prompt(prompt)`：
  - 对 `extract_variables_from_prompt` 的结果进行缓存（`prompt_var_cache`），避免重复解析。

- `get_prompt_variable_value(variable, handler)`：
  - 根据变量名从 `handler` 中获取对应的值，支持的变量包括：
    - 上下文信息：`request.query`（当前查询）、`request.previousQueries`（历史查询）等。
    - 配置信息：`request.top_k`（返回结果数量）、`site.itemType`（数据类型）等。
  - 示例：`request.query` 会返回去上下文后的查询文本或拼接历史查询的完整文本。

- `fill_prompt(prompt_str, handler, pr_dict={})`：
  - 将提示词模板中的变量替换为实际值，优先使用 `pr_dict` 中的值，否则调用 `get_prompt_variable_value` 获取。


### 5. 辅助函数
- `get_prompt_variables_from_file(xml_file_path)`：
  - 从指定 XML 文件中提取所有提示词模板中的变量，用于全局变量分析或校验。


## 关键变量与缓存机制
- `prompt_roots`：存储解析后的 XML 根节点列表，是提示词查找的数据源。
- `cached_prompts`：缓存 `(site, item_type, prompt_name)` 对应的提示词和返回结构，键为三元组，值为 `(prompt_text, return_struc)`。
- `prompt_var_cache`：缓存提示词模板与变量的映射，避免重复解析相同模板。


## 总结
该模块通过**XML 配置驱动**和**类型继承机制**，实现了提示词的灵活管理和复用。核心流程为：
1. 加载 XML 配置文件初始化提示词库。
2. 根据上下文（`site`、`item_type`）查找匹配的提示词模板。
3. 填充模板中的变量（从 `handler` 获取上下文数据）。
4. 调用 LLM 并返回结果，包含完整的日志和错误处理。

这种设计既支持不同类型（如 `Recipe`、`RealEstate`）的定制化提示词，又通过继承关系减少重复配置，同时利用缓存提升性能。