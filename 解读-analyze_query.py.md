# 代码类关系及功能解读

## 类之间的关系
1. **继承关系**：`DetectItemType`、`DetectMultiItemTypeQuery`、`DetectQueryType` 三个类均继承自 `PromptRunner` 基类，继承了提示词运行相关的核心能力
2. **功能关联**：三个类均为查询分析模块的组成部分，协同完成对用户查询的多角度分析
3. **依赖关系**：均依赖 `CONFIG` 配置类和日志工具，通过 `handler` 参数与外部处理逻辑交互

## 各类功能及示例说明

### 1. DetectItemType 类
- **核心功能**：识别用户查询中涉及的物品类型（基于 Schema.org 类型体系）
- **处理流程**：
  1. 检查配置是否启用 启用查询分析功能
  2. 若已通过站点映射确定为"Statistics"类型则直接返回
  3. 否则调用 `DetectItemTypePrompt` 提示词分析查询
  4. 将识别结果存储到处理器中

**示例**：
- 用户查询："推荐几部诺兰导演的电影"
- 处理结果：识别出物品类型为 "Movie"
- 后续影响：系统会调用电影相关的处理工具

### 2. DetectMultiItemTypeQuery 类
- **核心功能**：检测用户查询是否涉及多种不同类型的物品
- **处理流程**：
  1. 检查查询分析功能是否启用
  2. 调用 `DetectMultiItemTypeQueryPrompt` 提示词进行分析
  3. 返回分析结果（是否包含多种类型及具体类型列表）

**示例**：
- 用户查询："推荐纽约的餐厅和景点"
- 处理结果：检测到包含两种类型（"Restaurant"和"TouristAttraction"）
- 后续影响：系统可能会分别处理两种类型的查询需求

### 3. DetectQueryType 类
- **核心功能**：判断用户查询的类型（如信息查询、比较查询、建议请求等）
- **处理流程**：
  1. 检查查询分析功能是否启用
  2. 调用 `DetectQueryTypePrompt` 提示词进行分析
  3. 返回查询类型分类结果

**示例**：
- 用户查询："iPhone 15 和 Galaxy S23 哪个更好？"
- 处理结果：识别为"比较型查询（Comparison）"
- 后续影响：系统会触发物品比较相关的处理逻辑

## 协同工作示例
当用户输入查询"推荐适合家庭聚餐的意大利餐厅和适合情侣的法国餐厅"时：
1. `DetectMultiItemTypeQuery` 检测到涉及"Restaurant"一种类型（但有不同属性）
2. `DetectItemType` 确认核心类型为"Restaurant"
3. `DetectQueryType` 识别为"推荐型查询（Recommendation）"

三者共同为后续处理提供基础信息，确保系统调用正确的工具和逻辑。