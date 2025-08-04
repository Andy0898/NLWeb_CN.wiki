# NLWeb 项目调用工具（Tools）功能的完整流程总结

## 1. 工具初始化（启动阶段）
- **加载配置文件**：系统启动时执行 `init()` 函数，从 `config/tools.xml` 解析工具定义
- **构建工具缓存**：解析后的工具存储在 `_tools_cache` 全局缓存中，避免重复加载
- **预缓存常见类型**：`ToolSelector` 初始化时对 `PRE_CACHE_TYPES`（如 `Recipe`、`Movie` 等）进行工具预加载，提升查询效率

## 2. 工具选择触发条件
- 配置中 `tool_selection_enabled` 需设为 `true`（默认启用）
- 跳过条件：当 `generate_mode` 为 `summarize` 或 `generate` 时，不进行工具选择

## 3. 核心流程：从查询到工具调用
### 步骤 1：查询预处理
- 获取去上下文后的查询文本（`decontextualized_query`）
- 确定查询关联的数据类型（`schema_type`，如 `Recipe`、`Item`）

### 步骤 2：工具匹配
- **类型继承机制**：根据 `TYPE_HIERARCHY` 查找当前类型及父类型（如 `Recipe` 继承 `Item`）的所有适用工具
- **去重逻辑**：子类型工具覆盖父类型同名工具（确保特异性优先）

### 步骤 3：工具评估
- **并行评估**：对候选工具异步调用 `_evaluate_tool` 方法，通过 LLM 评分
- **早期终止优化**：当工具评分 ≥ 90 分时，终止其他工具评估，直接返回结果
- **评分标准**：基于工具定义的 `prompt` 模板，LLM 生成 0-100 分的适用性评分

### 步骤 4：工具筛选与排序
- **阈值过滤**：仅保留评分 ≥ 70 分的工具
- **降级策略**：若无达标工具，默认使用 `search` 工具作为 fallback
- **结果排序**：按评分降序排列，取前 3 名工具

### 步骤 5：工具执行
- **路由逻辑**：在 `route_query_based_on_tools` 中，根据最高分工具选择执行路径
  - 若工具定义了 `handler_class`，动态加载并实例化处理器类，调用 `do()` 方法
  - 若为 `search` 工具，执行默认搜索流程（`get_ranked_answers`）
- **参数传递**：评估阶段提取的参数（如比较工具的 `item1_name`、`item2_name`）传递给处理器

## 4. 关键数据流转
1. **工具定义**：`tools.xml` 中定义的工具元数据（`name`、`prompt`、`handler_class` 等）解析为 `Tool` 对象
2. **评估结果**：`_evaluate_tool` 返回包含工具实例、评分、参数的字典
3. **选择结果**：最终工具列表存储在 `handler.tool_routing_results`，并通过 `tool_selection` 类型消息通知前端

## 5. 示例场景：食谱食材替换查询
1. 用户输入："如何用橄榄油替换黄油做蛋糕"
2. 类型识别：`schema_type` 确定为 `Recipe`
3. 工具匹配：获取 `Recipe` 类型及父类型 `Item` 的工具（包括 `recipe_substitutions`、`search` 等）
4. 评估过程：`recipe_substitutions` 工具评分 95（满足早期终止条件）
5. 执行逻辑：加载 `SubstitutionHandler`，传入提取的 `recipe_name`（蛋糕）和 `unavailable_ingredient`（黄油）
6. 结果返回：生成食材替换建议并返回给用户

## 6. 设计亮点
- **性能优化**：工具缓存、早期终止机制减少不必要的 LLM 调用
- **灵活性**：通过 XML 配置工具，支持动态扩展（无需修改核心代码）
- **鲁棒性**：完善的降级策略和错误处理，确保查询流程不中断


# route.py解读
# `router.py` 代码解读：类与函数功能及示例说明

## 核心功能概述
该文件实现了 NLWeb 项目的**工具路由系统**，负责根据用户查询和数据类型（如 `Recipe`、`Movie`）自动选择最合适的工具（如搜索工具、比较工具），是「混合模式编程」（Mixed Mode Programming）中程序控制流的关键组件。


## 主要类与函数解析

### 1. `Tool` 数据类
- **功能**：封装工具的元信息，作为工具的「数据载体」。
- **核心字段**：
  - `name`：工具唯一标识（如 `search`、`compare_items`）
  - `schema_type`：工具适用的数据类型（如 `Recipe`、`Item`）
  - `prompt`：用于评估工具是否适用的 LLM 提示词
  - `return_structure`：LLM 评估结果的预期 JSON 结构
  - `handler_class`：工具逻辑的实现类（如处理比较功能的类）

**示例**：  
一个适用于 `Recipe` 类型的「食材替换」工具可能定义为：
```python
Tool(
    name="recipe_substitution",
    schema_type="Recipe",
    prompt="判断用户查询是否需要食材替换建议...",
    return_structure={"score": int, "justification": str},
    handler_class="RecipeSubstitutionHandler"
)
```


### 2. 模块初始化函数
#### `init()`
- **功能**：初始化路由模块，从 `tools.xml` 加载工具并缓存。
- **流程**：
  1. 读取配置文件路径（`config/tools.xml`）
  2. 调用 `_load_tools_from_file` 解析 XML 并生成 `Tool` 列表
  3. 将工具缓存到 `_tools_cache` 全局变量

**示例**：  
初始化时输出日志：
```
=== Router initialization starting ===
Loading tools from config/tools.xml
Successfully loaded 5 tools
=== Router initialization complete ===
```


#### `_load_tools_from_file(tools_xml_path)`
- **功能**：解析 XML 文件，将工具配置转换为 `Tool` 对象列表。
- **关键逻辑**：
  - 遍历 XML 中 `<Recipe>`、`<Movie>` 等类型节点下的 `<Tool>` 标签
  - 解析工具的启用状态、参数、示例、提示词等信息
  - 忽略 `enabled="false"` 的工具

**XML 配置示例**（对应 `Tool` 对象的来源）：
```xml
<Recipe>
  <Tool name="recipe_substitution" enabled="true">
    <prompt>用户问的是食材替换吗？...</prompt>
    <returnStruc>{"score": 0-100, "justification": "..."}</returnStruc>
    <handler>RecipeSubstitutionHandler</handler>
  </Tool>
</Recipe>
```


### 3. `ToolSelector` 核心类
该类是工具路由的核心，负责根据查询和数据类型匹配最佳工具。

#### 初始化与缓存机制
- `__init__(self, handler)`：接收上下文处理器（`handler`），初始化工具缓存。
- `_load_tools_if_needed(self, tools_xml_path)`：检查工具缓存，未加载则触发加载。
- `_warm_cache(self)`：预缓存常见数据类型（如 `Recipe`、`Movie`）的工具，提升性能。


#### 工具匹配核心方法
##### `get_tools_by_type(self, schema_type)`
- **功能**：根据数据类型（如 `Recipe`）获取适用的工具，支持类型继承。
- **继承逻辑**：  
  基于 `TYPE_HIERARCHY` 字典，子类型自动继承父类型工具（如 `Recipe` 继承 `Item` 的工具）。
- **优先级**：子类型专属工具覆盖父类型同名工具。

**示例**：  
当 `schema_type="Recipe"` 时：
1. 检查类型链：`Recipe` → `Item`（来自 `TYPE_HIERARCHY`）
2. 收集 `Recipe` 专属工具（如 `recipe_substitution`）和 `Item` 通用工具（如 `search`）
3. 若 `Item` 和 `Recipe` 都有 `search` 工具，优先使用 `Recipe` 的版本

##### `async do(self)`
- **功能**：工具选择的主流程，是类的「入口方法」。
- **流程**：
  1. 检查配置，若工具选择禁用则直接返回
  2. 获取去上下文后的查询和数据类型（`schema_type`）
  3. 调用 `get_tools_by_type` 获取候选工具
  4. 调用 `_evaluate_tools_with_early_termination` 评估工具
  5. 筛选出分数 ≥ 70 的工具，默认选择分数最高的工具
  6. 发送工具选择结果（如 `tool_selection` 类型消息）

**示例场景**：  
用户查询「如何用橄榄油替换黄油」，`schema_type="Recipe"`：
1. 候选工具包括 `recipe_substitution`（Recipe 类型）和 `search`（Item 类型）
2. 评估后 `recipe_substitution` 得分为 95，`search` 得分为 60
3. 最终选择 `recipe_substitution` 工具，并发送结果消息


#### 工具评估方法
##### `async _evaluate_tools_with_early_termination(self, query, tools, threshold=79)`
- **功能**：异步评估工具，当某工具得分 ≥ 阈值时提前终止，提升效率。
- **关键逻辑**：
  - 为每个工具创建评估任务（`_evaluate_tool`）
  - 一旦有工具得分 ≥ 阈值（如 90），取消剩余任务并返回该工具
  - 若无高分工具，返回所有评估结果并排序

**示例**：  
评估 3 个工具时，第一个工具得分 92（≥ 90 阈值），立即取消另外两个工具的评估，直接返回该工具。

##### `async _evaluate_tool(self, query, tool)`
- **功能**：单个工具的评估逻辑，调用 LLM 判断工具适用性。
- **流程**：
  1. 用 `fill_prompt` 填充工具的提示词（替换 `{query}` 等变量）
  2. 调用 `ask_llm` 让大模型评分（0-100）
  3. 返回评分结果（如 `{"tool": tool, "score": 95, "result": {...}}`）

**示例**：  
对 `recipe_substitution` 工具，填充后的提示词可能为：
```
用户查询是「如何用橄榄油替换黄油」，该查询是否需要食材替换建议？请评分（0-100）并说明理由。
```
LLM 返回评分 95，理由为「用户明确询问食材替换，匹配工具用途」。


## 关键设计亮点
1. **类型继承机制**：通过 `TYPE_HIERARCHY` 实现工具复用，避免重复配置。
2. **早期终止策略**：高评分工具直接终止评估，减少不必要的 LLM 调用。
3. **缓存优化**：预加载常见类型工具，提升查询响应速度。
4. **降级机制**：当无工具达标时，默认使用 `search` 工具作为 fallback。


## 总结
`router.py` 通过 `ToolSelector` 类实现了「查询-工具匹配」的核心逻辑，结合 XML 配置的灵活性和代码控制的稳定性，体现了 NLWeb「混合模式编程」的设计理念。其核心流程可概括为：  
**加载工具 → 匹配类型 → 评估工具 → 选择最优工具**，最终为用户查询匹配最合适的处理逻辑。