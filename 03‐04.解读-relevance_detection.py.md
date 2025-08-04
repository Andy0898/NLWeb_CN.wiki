# RelevanceDetection类关系及功能解读

## 类之间的关系
1. **继承关系**：`RelevanceDetection` 类继承自 `PromptRunner` 基类，因此复用了 `PromptRunner` 中与提示词运行相关的核心能力（如 `run_prompt` 方法）。
2. **依赖关系**：
   - 依赖 `handler` 对象：通过构造函数传入，用于状态管理（`handler.state`）、发送消息（`handler.send_message`）及标记查询状态（`handler.query_is_irrelevant` 等）。
   - 依赖配置变量：`RELEVANCE_DETECTION_ENABLED` 全局变量控制功能开关。


## 各类功能及示例说明

### 1. PromptRunner 基类（父类）
- **核心功能**：提供提示词运行的基础框架，封装了调用LLM、处理提示词模板的通用逻辑。
- **关键作用**：`RelevanceDetection` 通过 `super().__init__(handler)` 初始化父类，并调用 `self.run_prompt(...)` 执行相关性检测提示词，无需重复实现提示词调用逻辑。

**示例**：`RelevanceDetection` 中 `await self.run_prompt(self.RELEVANCE_PROMPT_NAME, level="high")` 调用父类方法，触发 `DetectIrrelevantQueryPrompt` 提示词的执行。


### 2. RelevanceDetection 类
- **核心功能**：检测用户查询与当前网站是否相关，过滤无关查询以提升系统效率。
- **主要流程**：
  1. 检查全局开关 `RELEVANCE_DETECTION_ENABLED`，若关闭则直接结束。
  2. 若当前网站为 `all` 或 `nlws`（全局模式），跳过检测（无需过滤）。
  3. 调用 `DetectIrrelevantQueryPrompt` 提示词，通过LLM分析查询与网站的相关性。
  4. 根据返回结果更新查询状态：
     - 若判定为无关（`site_is_irrelevant_to_query == "True"`），标记查询为无关并发送提示消息，终止后续处理。
     - 若判定为相关，继续正常流程。
  5. 标记当前检测步骤完成。

**示例**：
- 场景：某电影网站（`site="movies"`）
- 用户查询1：`"推荐最近上映的科幻电影"` → 检测为相关，继续处理。
- 用户查询2：`"如何修理汽车发动机"` → 检测为无关，系统发送消息：`"该查询与当前网站内容无关，请尝试其他问题。"` 并终止处理。


## 总结
`RelevanceDetection` 类基于 `PromptRunner` 实现了查询与网站的相关性过滤功能，通过LLM分析和状态管理，确保系统仅处理与当前网站相关的查询，减少无效计算并提升用户体验。其核心价值在于通过预检查机制快速过滤无关请求，优化系统资源分配。