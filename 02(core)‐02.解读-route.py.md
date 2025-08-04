# `router.py` 代码解读与总结

## **核心功能**  
`router.py` 实现了 NLWeb 系统的**工具选择与查询路由逻辑**，核心职责是根据用户查询和目标数据类型（`schema_type`），从预定义的工具集中筛选出最匹配的工具，将查询路由到对应的处理流程（如搜索、特定工具调用等），是连接查询分析与具体执行的关键模块。

## **关键数据结构**  
### 1. **`Tool` 数据类**  
   定义工具的元信息，包含工具的核心属性：  
   - 基础信息：`name`（工具名称）、`path`（路径）、`method`（调用方法）  
   - 配置信息：`arguments`（参数描述）、`examples`（使用示例）、`schema_type`（适用的数据类型）  
   - 执行信息：`prompt`（评估提示词）、`return_structure`（返回结构）、`handler_class`（处理类）  

#### **核心流程与方法**  

1. **工具加载与初始化（`init()` & `_load_tools_from_file()`）**  
   - 从配置目录的 `tools.xml` 文件中加载工具定义，解析 XML 元素提取工具属性，创建 `Tool` 对象并缓存（`_tools_cache`）。  
   - 支持工具启用/禁用配置（通过 XML 中 `enabled` 属性），仅加载启用的工具。  


### 2. **`ToolSelector` 类：工具选择的核心逻辑**  
   负责根据查询和数据类型匹配最合适的工具，主要方法包括：  

   - **初始化与缓存管理**  
     - 加载工具到缓存（若未缓存），并预热常见 `schema_type` 的工具缓存（`_warm_cache()`），提升后续查询效率。  
     - 维护 `_type_tools_cache` 缓存，存储不同 `schema_type` 对应的工具列表。  

   - **工具筛选（`get_tools_by_type()`）**  
     - 根据 `schema_type` 筛选工具，支持类型继承（如 `Recipe` 继承自 `Item`），从类型层次结构（`TYPE_HIERARCHY`）中获取所有相关类型的工具。  
     - 确保更具体类型的工具覆盖通用类型工具（如 `Recipe` 工具优先于 `Item` 工具）。  

   - **工具评估（`_evaluate_tools_with_early_termination()` & `_evaluate_tool()`）**  
     - 异步评估工具与查询的匹配度：通过 LLM 执行工具的 `prompt`，生成评分（0-100）和匹配理由。  
     - 支持**提前终止机制**：当某工具评分超过阈值（默认 90）时，取消剩余工具的评估任务，提升效率。  

   - **主逻辑（`do()`）**  
     1. 检查配置：若工具选择禁用或生成模式为 `summarize`/`generate`，则跳过工具选择。  
     2. 依赖等待：等待查询去上下文处理完成，获取去上下文后的查询和 `schema_type`。  
     3. 工具匹配：调用 `get_tools_by_type()` 获取相关工具，通过 `_evaluate_tools_with_early_termination()` 评估。  
     4. 结果处理：  
        - 筛选评分≥阈值（70）的工具，按评分排序，保留前3名。  
        - 若无符合条件的工具， fallback 到 `search` 工具。  
        - 若最优工具不是 `search`，触发快速跟踪（fast track）中止事件。  
     5. 状态更新：将结果存储到 `handler.tool_routing_results`，发送工具选择消息，并标记步骤完成。  


#### **关键特性**  
- **类型感知路由**：基于 `schema_type`（如 `Recipe`、`Product`）匹配工具，支持类型继承。  
- **高效评估**：异步并行评估工具，结合提前终止机制减少不必要计算。  
- **容错机制**：评分不足时自动 fallback 到搜索工具，确保查询可处理。  
- **缓存优化**：工具定义和类型-工具映射均缓存，减少重复加载和计算。  


#### **总结**  
`router.py` 是 NLWeb 系统的“交通枢纽”，通过解析工具配置、评估工具与查询的匹配度，实现了查询到具体工具的智能路由。其设计兼顾了灵活性（支持多种工具和类型）、效率（异步评估+缓存）和可靠性（fallback 机制），是连接查询分析与执行的核心组件。

# 示例说明
在 NLWeb 系统中，当 `config` 已启用工具调用（`tool_selection_enabled=True`）时，判断一个 `ask` 请求是否需要调用工具（tool）的核心逻辑由 `router.py` 中的 `ToolSelector` 类实现，结合 `tools.xml` 中定义的工具元信息完成。以下是具体流程及结合 `tools.xml` 示例的说明：

### **一、核心判断流程**
整个流程可分为 **6个关键步骤**，从请求解析到工具筛选，最终决定是否调用工具：

#### **1. 检查生成模式（generate_mode）**
首先判断请求的生成模式，若为 `summarize` 或 `generate`，则跳过工具选择（这类模式侧重对已有结果的汇总或生成，无需工具调用）。  
- 示例：若请求参数 `generate_mode="summarize"`，直接跳过工具选择流程。

#### **2. 获取查询上下文与类型（schema_type）**
- **去上下文处理**：等待查询的去上下文处理完成（即结合对话历史生成独立可理解的查询），得到 `decontextualized_query`。  
- **识别 schema_type**：根据查询内容或关联站点，确定查询对应的 schema.org 类型（如 `Recipe`、`Product`、`Restaurant` 等，定义在 `tools.xml` 的根节点下）。  
  - 示例：用户查询 `“Chicken Alfredo 的食材是什么”`，系统识别其 `schema_type` 为 `Recipe`（对应 `tools.xml` 中的 `<Recipe>` 节点）。
#### **3. 收集候选工具（基于 schema_type 与继承关系）**
根据 `schema_type` 从 `tools.xml` 中收集所有适用的工具，包括父类型继承的工具（通过 `TYPE_HIERARCHY` 定义，如 `Recipe` 继承自 `Item`）。  
- **工具定义位置**：`tools.xml` 中，工具嵌套在对应 `schema_type` 的节点下（如 `<Recipe>` 节点下的 `details`、`compare` 工具）。  
- **继承逻辑**：子类型会继承父类型的工具，但子类型专属工具优先于父类型工具。  
  - 示例：`Recipe` 类型会收集 `<Recipe>` 节点下的 `details` 工具，以及其父类型 `<Item>` 节点下的 `search` 工具（但 `Recipe` 的 `details` 工具优先级更高）。

#### **4. 评估工具与查询的匹配度（基于工具 prompt）**
对收集到的候选工具，通过 LLM 评估其与当前查询的匹配度，核心依据是 `tools.xml` 中工具定义的 `<prompt>` 字段。  
- **评估逻辑**：将查询填入工具的 `<prompt>` 中，让 LLM 生成评分（0-100）和匹配理由，评分越高表示工具越适合处理该查询。  
- **工具 prompt 示例**（以 `Recipe` 下的 `details` 工具为例）：  
  ```xml
  <Recipe>
    <Tool name="details">
      <prompt>
        用户查询：{request.query}
        该工具用于获取特定食谱的详细信息（食材、步骤等），若用户明确提到具体食谱名称并询问细节，评分80-100；若只是搜索食谱，评分0-30。
        请打分（0-100）并提取食谱名称和请求的细节。
      </prompt>
      <returnStruc>{"score": "整数", "item_name": "食谱名称", "details_requested": "请求的细节"}</returnStruc>
    </Tool>
  </Recipe>
  ```
  当用户查询 `“Chicken Alfredo 的食材是什么”` 时，LLM 会根据上述 prompt 判定该查询符合 `details` 工具的适用场景，给出高分（如90）。

#### **5. 筛选工具（基于评分阈值）**
- **阈值判断**：仅保留评分 ≥ `MIN_TOOL_SCORE_THRESHOLD`（默认70）的工具，按评分排序后取前3名。  
- **Fallback 机制**：若所有工具评分均低于阈值，默认 fallback 到 `search` 工具（若存在）。  
  - 示例：若 `details` 工具评分为90（≥70），则被保留；若某工具评分60（<70），则被过滤。

#### **6. 决定是否调用工具**
- 若存在达标工具（或 fallback 到 `search`），则需要调用工具，并将结果存入 `handler.tool_routing_results`。  
- 若最优工具不是 `search`（如 `details`、`compare`），会触发快速跟踪（fast track）中止，确保使用专用工具处理。  

### **二、结合 tools.xml 示例的完整场景**
以用户查询 `“比较 iPhone 15 和三星 Galaxy S24 的价格”` 为例，说明流程：

1. **生成模式检查**：假设 `generate_mode="list"`（非 `summarize`/`generate`），继续工具选择。  
2. **schema_type 识别**：查询涉及产品比较，`schema_type` 为 `Product`。  
3. **收集候选工具**：从 `tools.xml` 的 `<Product>` 节点下收集 `compare` 工具，以及父类型 `<Item>` 下的 `search` 工具。  
   ```xml
   <Product>
     <Tool name="compare">
       <prompt>用户查询：{request.query}，该工具用于比较两个产品的价格、功能等，若明确比较两个产品，评分80-100...</prompt>
     </Tool>
   </Product>
   ```
4. **工具评估**：LLM 基于 `Product.compare` 工具的 prompt，判定查询符合比较场景，给出评分95。  
5. **筛选工具**：95 ≥ 70，`compare` 工具被保留为最优工具。  
6. **调用决定**：由于最优工具是 `compare`（非 `search`），触发快速跟踪中止，调用 `compare` 工具处理查询。  


### **总结**
一个 `ask` 请求是否需要调用工具，核心取决于：  
1. 生成模式是否允许工具调用；  
2. 基于 `schema_type` 匹配的工具与查询的匹配度（通过 `tools.xml` 中的 `prompt` 评估）；  
3. 工具评分是否达到阈值（或 fallback 到 `search` 工具）。  

通过这套逻辑，系统能自动选择最适合的工具处理查询，实现专业化的请求响应。


