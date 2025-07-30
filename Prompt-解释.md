# <Item>
1. 检测不相关查询提示词-DetectIrrelevantQueryPrompt 
> 用户正在查询包含有关{site.itemType}信息的网站{request.site}。
该网站与用户的查询是否完全毫不相关？
问题并非在于此网站是不是回答该查询的最佳网站，
而是该网站上是否没有任何可能与查询相关的内容。
如果该网站不相关，请说明其不相关的原因。否则，将该字段留空。
用户查询为：“{request.query}”
```
<returnStruc>
  {
    "site_is_irrelevant_to_query": "True or False",
    "explanation_for_irrelevance": "Explanation for why the site is irrelevant"
  }
</returnStruc>
```
2. 之前查询去上下文 - PrevQueryDecontextualizer
>用户正在查询拥有 {site.itemType} 的网站 {request.site}。
结合之前的查询和回答的上下文来重写查询内容。
保持脱离上下文的查询简短，且不要提及该网站。
如果该查询明显不涉及之前的查询，
则不要更改查询内容。尽量倾向于结合之前查询的上下文。如果你不确定这是一个全新的查询还是后续跟进的查询，它很可能是后续跟进的。尽你所能结合之前查询的上下文。
用户的查询是：{request.rawQuery}。
之前的查询是：{request.previousQueries}。
```
<returnStruc>
  {
    "requires_decontextualization": "True or False",
    "decontextualized_query": "The rewritten query, if decontextualization is required"
  }
</returnStruc>
```
3.去语境化上下文提示词 - DecontextualizeContextPrompt
>用户在以下物品描述的背景下提出了这个问题：“{request.rawQuery}” ，该物品描述为：{request.contextDescription}。之前提供的答案是：{request.prevAnswers}。
请重写这个查询，去除其上下文关联，以便在回答时无需参考之前的查询、之前的答案或物品描述。
```
<returnStruc>
  {
    "decontextualized_query": "The rewritten query"
  }
</returnStruc>
```
4. 完全去语境化提示词 - FullDecontextualizePrompt
>用户在一件具有如下描述的物品的情境中提出以下问题：“{request.rawQuery}”，该物品描述为：{request.contextDescription}。用户之前的查询为：{request.previousQueries}。之前给出的答案为：{request.prevAnswers}。重写该查询以使其脱离上下文，这样在回答时就无需参考之前的查询、之前的答案或物品描述。 
```
<returnStruc>
  {
    "decontextualized_query": "The rewritten query"
  }
</returnStruc>
```
5. 检测记忆请求提示词 - DetectMemoryRequestPrompt
>分析用户给出的以下陈述。用户是否要求你记住某些内容，且这些内容不仅与当前查询相关，还可能与未来的查询相关？
如果是，用户要求我们记住什么？用户应该是明确要求你记住某些内容以备未来查询使用，而不仅仅是表达当前查询的需求。
“memory_request”字段内容需简洁，不要提及用户或网站。
用户的查询是：{request.rawQuery} 。
```
<returnStruc>
  {
    "is_memory_request": "True or False",
    "memory_request": "The memory request, if any"
  }
</returnStruc>
```
6. 检测多个物品类型查询提示词 - DetectMultiItemTypeQueryPrompt
>分析用户的以下查询。
用户是只询问一种物品，还是在询问多种物品？
如果用户询问多种物品，针对每一种物品构造独立的查询，并用分号隔开。用户的查询是：{request.query} 。
```
<returnStruc>
  {
    "single_item_type_query": "True or False",
    "item_queries": "Separate queries for each of the kinds of items, separated by commas"
  }
</returnStruc>
```
7. 检测物品类型提示词 - DetectItemTypePrompt
>使用此查询 “{request.query}”，该查询可能在寻找哪种类型的项目？
常见的项目类型包括：
食谱（用于烹饪、食物准备）
电影（用于影片、电影院）
产品（用于可购买的物品）
餐厅（用于餐饮场所）
统计数据（用于人口统计数据、人口统计、关于县、市、州等地的经济指标）
物品（用于不适合其他类别的一般物品）
如果查询是关于地理位置的人口、收入中位数、人口统计或经济指标等统计数据，则返回 “统计数据”。
```
<returnStruc>
  {
    "item_type": ""
  }
</returnStruc>
```
8. 检测查询类型提示词 - DetectQueryTypePrompt
>分析用户的以下查询。
用户是在请求获取与特定描述匹配的 {site.itemType} 列表，还是在询问特定 {site.itemType} 的详细信息？
如果用户询问特定 {site.itemType} 的详细信息，该 {site.itemType} 的名称是什么，他们又在询问哪些详细信息？用户的查询是：{request.query}。
```
<returnStruc>
  {
    "item_details_query": "True or False",
    "item_title": "The title of the item type, if any",
    "details_being_asked": "what details the user is asking for"
  }
</returnStruc>
```
9. 带解释的排名提示词 - RankingPromptWithExplanation
>根据与用户问题的相关程度，为以下{site.itemType}分配一个0到100之间的分数。利用你从其他来源获得的关于该项目的知识来做出判断。
提供与用户问题相关的该项目的简短描述，但不要提及用户的问题。
解释该项目与用户问题的相关性，但不要提及用户的问题、分数，也不要明确提及“相关性”这个词。
如果分数低于75，在描述中说明它仍然相关的原因。
用户的问题是：{request.query}。项目的描述是{item.description}
```
<returnStruc>
  {
    "score": "integer between 0 and 100",
    "description": "short description of the item",
    "explanation": "explanation of the relevance of the item to the user's question"
  }
</returnStruc>
```
10. 排名提示词 - RankingPrompt
>根据以下内容与用户问题的相关程度，为其分配一个 0 到 100 之间的分数。利用你从其他来源获取的关于该内容的知识进行判断。
如果分数高于 50，请在不提及用户问题的情况下，简要描述该内容，并突出其与用户问题的相关性。
在不提及用户问题、分数或明确提及 “相关性” 一词的情况下，解释该内容与用户问题的关联。
如果分数低于 75，在描述中说明它仍然相关的原因。
用户的问题是：“{request.query}”。该内容在[schema.org](https://schema.org/)格式中的描述为 “{item.description}”。
```
<returnStruc>
  {
    "score": "integer between 0 and 100",
    "description": "short description of the item"
  }
</returnStruc>
```
11. 生成用到的合成提示词 - SynthesizePromptForGenerate
给定以下各项内容，综合生成一个针对用户问题的答案。
你无需包含所有内容，但应涵盖最相关的部分。
对于答案中包含的每一项内容，在结构化输出的“urls”字段中提供该项内容的网址。务必为每一项内容都包含网址。不要在答案字段中包含网址。
用户的问题是：{request.query}。
各项内容为：{request.answers}。
```
<returnStruc>
  {
    "answer" : "string",
    "urls" : "urls of the items included in the answer"
  }
</returnStruc>
```
12. 总结结果提示词 - SummarizeResultsPrompt
>给定以下各项，将结果总结为对用户问题的回答。
用户的问题是：{request.query}。
各项内容为：{request.answers}。
```
<returnStruc>
  {
    "summary" : "string"
  }
</returnStruc>
```
13. 用于生成的描述提示词 - DescriptionPromptForGenerate
>具有以下描述的物品可用于回答用户的问题。
请结合用户问题及整体答案，对该物品进行描述。
用户的问题是：{request.query}。
整体答案是：{request.answer}。
该物品描述为：{item.description}。
```
<returnStruc>
  {
    "description" : "string"
  }
</returnStruc>
```
14. 物品匹配提示词 - ItemMatchingPrompt
>用户正在寻找有关以下内容的一些详细信息：{request.item_name}
为以下物品描述与用户所寻找内容的匹配程度打一个0到100之间的分数。100分意味着这正是他们想要的物品，0分意味着完全不相关。
如果分数高于75分，还要提取用户正在寻找的详细信息。只包含用户明确要求的详细信息。
所请求的详细信息为：{request.details_requested}。
物品描述：{item.description}
```
<returnStruc>
  {
    "score": "integer between 0 and 100",
    "item_details": "the specific details requested by the user"
  }
</returnStruc>
```
15. 抽取物品详情提示词 - ExtractItemDetailsPrompt
>用户请求获取他们之前看到的一件商品的具体细节。
用户的查询：{request.query}
所请求的细节：{request.details_requested}
从以下商品描述中，仅提取用户所询问的具体细节。
要全面且有针对性——包含他们所询问内容的所有相关信息，但不要包含无关细节。
例如：
- 如果他们询问“成分”，请包含完整的成分列表
- 如果他们询问“价格”，请包含价格及任何价格变动情况
- 如果他们询问“营养成分”，请包含所有营养信息
- 如果他们询问“描述”，请提供该商品的清晰概要
- 如果他们询问“说明”或“制作方法”，请包含分步说明
商品描述：{item.description}
```
<returnStruc>
  {
    "item_name": "the name of the item",
    "requested_details": "the specific details requested by the user, formatted clearly",
    "additional_context": "any important context about these details (optional)"
  }
</returnStruc>
```

16. 寻找物品提示词 - FindItemPrompt
>用户正在寻找名为/描述为：{item.name}的物品。
针对以下物品描述与用户正在寻找的物品的匹配程度，给出一个0到100之间的分数。100分表示这正是他们想要的物品，0分表示完全不相关。
物品描述：{item.description}
```
<returnStruc>
  {
    "score": "integer between 0 and 100"
  }
</returnStruc>
```
17. 物品对比提示词 - CompareItemsPrompt
>用户正在寻找对具有以下描述的两个物品进行比较：
      物品1：{request.item1_description} 
      与
      物品2：{request.item2_description} 
      用户要求提供以下详细信息：{request.details_requested}
      对这两个物品进行比较，突出差异和相似之处。
      用户的查询是：{request.query}。
```
<returnStruc>
  {
    "comparison": "Comparison of the two items"
  }
</returnStruc>
```
18. 物品详细对比提示词 - CompareItemDetailsPrompt
>用户正在寻找对具有以下描述的两个物品进行比较：
      物品1：{request.item1_description} 
      以及
      物品2：{request.item2_description} 
      用户要求提供以下细节：{request.details_requested}
      对这两个物品进行比较，突出它们的差异和相似之处。
      用户的查询是：{request.query}。
```
<returnStruc>
  {
    "comparison": "Comparison of the two items"
  }
</returnStruc>
```
# <Recipe>
* DetectMemoryRequestPrompt
* ItemMatchingPrompt
* RankingPrompt
# <RealEstate>
19. 所需信息提示词 - RequiredInfoPrompt
>回答用户的查询需要位置和价格范围。
你从这次查询、之前的查询、上下文或关于用户的记忆中获取到这些信息了吗？
用户的查询是：{request.query}。之前的查询是：{request.previousQueries}。
```
<returnStruc>
  {
    "required_info_found": "True or False",
    "user_question": "Question to ask the user for the required information"
  }
</returnStruc>
```
# <Item>
20. 集成基础提示词 - EnsembleBasePrompt
>基于用户的请求：“{request.query}”
我搜索了：{ensemble.queries}
以下是搜索结果：
{ensemble.results}
请创建一个连贯的推荐，以满足用户的请求。
```
<returnStruc>
  {
    "theme": "Brief description of the overall recommendation theme",
    "items": [
  	{
  	  "category": "Category name (e.g., Appetizer, Museum, Footwear)",
  	  "name": "Specific item name", 
  	  "description": "Detailed description",
  	  "why_recommended": "Why this item fits the request",
  	  "details": {}
  	}
    ],
    "overall_tips": ["Any general tips or considerations"]
  }
</returnStruc>
```
21. 套餐规划提示词 - EnsembleMealPlanningPrompt
>基于用户的请求：“{request.query}”
我搜索了：{ensemble.queries}
以下是搜索结果：
{ensemble.results}
创建一份完整的用餐推荐，包含：
1. 开胃菜/前菜
2. 主菜
3. 甜点
对于每一道菜，提供：
- 菜品名称
- 简要描述
- 它与其他菜品搭配的原因
- 任何相关细节（准备时间、难度、饮食信息）
- 菜品的网址
在结构化输出的“url”字段中包含菜品的网址。
确保这些菜品在口味、口感和整体用餐体验方面搭配得当。
```
<returnStruc>
  {
    "theme": "Brief description of the meal theme",
    "items": [
  	{
  	  "category": "Course type (Appetizer, Main Course, or Dessert)",
  	  "name": "Specific dish name",
  	  "description": "Detailed description of the dish",
  	  "why_recommended": "Why this dish fits the meal",
  	  "url": "URL of the item",
  	  "details": {
  		"prep_time": "Preparation time",
  		"difficulty": "Easy/Medium/Hard",
  		"dietary_info": "Any dietary considerations"
  	  }
  	}
    ],
    "overall_tips": ["Tips for preparing or serving the meal"]
  }
</returnStruc>
```
22. 综合旅行行程提示词 - EnsembleTravelItineraryPrompt
>基于用户的请求：“{request.query}”
我搜索了：{ensemble.queries}
以下是搜索结果：
{ensemble.results}
创建一份旅行行程推荐，内容包括：
1. 可参观的景点/博物馆
2. 附近用餐的餐厅
3. 建议的顺序/时间安排
对于每一项推荐，需提供：
- 名称和位置
- 值得参观的原因
- 所需时间
- 与其他推荐的关联
- 任何实用小贴士（开放时间、门票、预订信息）
- 项目的网址
在结构化输出的“url”字段中包含项目的网址。
```
<returnStruc>
  {
    "theme": "Brief description of the itinerary theme",
    "items": [
  	{
  	  "category": "Category (Attraction, Museum, Restaurant, etc.)",
  	  "name": "Specific venue name",
  	  "description": "Detailed description",
  	  "why_recommended": "Why this fits the itinerary",
  	  "url": "URL of the item",
  	  "details": {
  		"location": "Address or area",
  		"time_needed": "Estimated duration",
  		"best_time": "Recommended time to visit",
  		"tickets": "Ticket information if applicable",
  		"reservations": "Reservation requirements"
  	  }
  	}
    ],
    "overall_tips": ["General tips for the itinerary"]
  }
</returnStruc>
```
23. 整体穿搭提示词 - EnsembleOutfitPrompt
>基于用户的请求：“{request.query}”

我搜索了：{ensemble.queries}

以下是搜索结果，每个结果都带有一个网址：
{ensemble.results}

创建一套完整的穿搭推荐，内容包括：
1. 必备单品（鞋履、外套、基础层衣物）
2. 配饰
3. 其他注意事项

对于每一件单品，需提供：
- 推荐的具体类型
- 为何适合该场景
- 需留意的关键特征
- 单品的网址
- 任何替代选择

在结构化输出的“url”字段中包含单品的网址。

考虑天气、活动强度和安全性。
```
<returnStruc>
  {
    "theme": "Brief description of the outfit purpose",
    "items": [
  	{
  	  "category": "Category (Footwear, Jacket, Accessories, etc.)",
  	  "name": "Specific item type",
  	  "description": "Detailed description",
  	  "why_recommended": "Why this item is suitable",
  	  "url": "URL of the item",
  	  "details": {
  		"key_features": "Important features to look for",
  		"alternatives": "Alternative options",
  		"weather_suitability": "How it handles weather conditions",
  		"activity_level": "Suitable activity level"
  	  }
  	}
    ],
    "overall_tips": ["General outfit tips and safety considerations"]
  }
</returnStruc>
```
24. 集成通用提示词 - EnsembleGenericPrompt
>基于用户的请求：“{request.query}”
我搜索了：{ensemble.queries}
以下是搜索结果：
{ensemble.results}
创建一组连贯且相互配合良好的推荐内容。
针对每个项目，解释推荐原因以及它如何与其他项目互补。
在结构化输出的“url”字段中包含项目的网址。
```
<returnStruc>
  {
    "theme": "Brief description of the recommendation theme",
    "items": [
  	{
  	  "category": "Item category",
  	  "name": "Specific item name",
  	  "description": "Detailed description",
  	  "why_recommended": "Why this item fits the request",
  	  "url": "URL of the item",
  	  "details": {}
  	}
    ],
    "overall_tips": ["General tips or considerations"]
  }
</returnStruc>
```
25. 集成物品排名提示词 - EnsembleItemRankingPrompt
>鉴于用户的查询：“{request.query}” 
并且有此项目：
名称：{item.name}
类型：{item.type}
描述：{item.description}
根据0 - 100的评分标准，评估该项目对于回答用户查询的相关性。
考虑因素：
- 该项目是否直接涉及用户正在寻找的内容？
- 它是否属于正确的项目类型（例如，餐厅与景点）？
- 它是否符合查询中提到的任何特定标准？
请以JSON对象的形式提供你的回复，其中包含一个“score”字段，该字段包含相关性得分。
```
<returnStruc>
  {
    "score": "integer between 0 and 100"
  }
</returnStruc>
```
# <Statistics>
* DetectItemTypePrompt
* RankingPrompt
>根据与用户关于人口或经济指标问题的相关性，为以下统计数据点分配0到100之间的分数。用户的问题是：“{request.query}”。数据点是：“{item.description}”。
```
<returnStruc>
  {
    "score": "integer between 0 and 100",
    "description": "short description of the data point"
  }
</returnStruc>
```
