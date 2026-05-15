# 术语表 (Glossary) 介绍
><img src="https://raw.githubusercontent.com/NEKOparapa/AiNiee-chatgpt/main/Example%20image/表格介绍/术语表.png" width="90%"> <br>

## 功能目的

术语表（Glossary）功能允许用户自定义特定术语、短语或名称的翻译，并可为其添加描述信息，以确保在整个翻译过程中保持一致性、准确性，并提供上下文。通过构建和维护一个术语表，可以引导翻译模型翻译，特别适用于处理专有名词、品牌名称、特定领域术语等。


## 触发机制
*   当输入文本中含有术语表内的“原文”时，会构成术语表的prompt，并补充到基础提示词中。
*   构成格式：`原文名称｜期望译文｜描述信息`

## 智能匹配 （正则）
*  默认无视字母大小写，使用正则时大小写敏感
*  正则使用regex库，注意正则是否符合标准
*  适用场景：同义的多个术语  例子：`Genshin( Impact)?｜原神｜游戏名`，文中出现Genshin还是Genshin Impact都能匹配
*  机制：原文正则成功匹配时，原文部分只发送实际匹配到的部分，其他内容不变，多个匹配则作为单独行发送  
例子：`Genshin( Impact)?｜原神｜游戏名`，原文中出现Genshin，发送内容:`Genshin｜原神｜游戏名`  
同时匹配到Genshin和Genshin Impact会发送两条，`Genshin｜原神｜游戏名`和`Genshin Impact｜原神｜游戏名`
*  注意：正则不应过于宽泛，尽量不要匹配日常高频词，如果模型智商不够，照本宣科参考术语正则翻译内容会出现问题




## 功能说明

### 1. 启用/禁用术语表
><img src="https://raw.githubusercontent.com/NEKOparapa/AiNiee-chatgpt/main/Example%20image/表格介绍/术语表总开关.png" width="90%"> <br>
*   **全局开关**：位于页面右上角，有一个总开关按钮。


### 2. 搜索与筛选框
><img src="https://raw.githubusercontent.com/NEKOparapa/AiNiee-chatgpt/main/Example%20image/表格介绍/术语表搜索栏.png" width="90%"> <br>
*   **搜索框**：允许用户输入关键词快速查找术语表中的条目。
*   **筛选器**：可以选择搜索的范围，比如列表的全部列内容或者某一列。
*   **导航箭头 (↑ ↓)**：位于筛选器右侧，用来导航到搜索到的条目行中。

### 3. 术语工具栏
><img src="https://raw.githubusercontent.com/NEKOparapa/AiNiee-chatgpt/main/Example%20image/表格介绍/术语表主工具栏.png" width="90%"> <br>

主工具栏，对表格内容的常用操作：

*   **保存**：保存表格全部内容到配置文件中，并编译正则测试，正则标蓝，正则失败标红，红色条目不参加主流程的翻译/润色/检查

*   **重置**：重置表格的内容。

*   **导入**：从(xlsx, JSON)格式的文件中导入术语内容。xlsx文件支持三列格式；JSON文件支持"src", "dst", "info"字段的列表格式。

*   **导出**：导出为JSON格式的文件，方便备份、迁移或共享。

*   **更多选项**：点击进入副工具栏。

><img src="https://raw.githubusercontent.com/NEKOparapa/AiNiee-chatgpt/main/Example%20image/表格介绍/术语表副工具栏.png" width="90%"> <br>

副工具栏，术语表的高级拓展功能：

*   **角色提取**：支持从t++工程文件，SExtractor导出文件，VNText导出文件，renpy游戏文件，RPGmaker游戏文件中，提取角色，物品，技能名等等术语信息。自动识别文件类型，可直接选择文件夹进行混合提取,帮助快速构建术语表

*   **简单翻译**：根据接口平台设置，将术语表中译文为空的行进行翻译，并自动更新进表格中。

### 4. 术语表格区
><img src="https://raw.githubusercontent.com/NEKOparapa/AiNiee-chatgpt/main/Example%20image/表格介绍/术语表编辑区域.png" width="90%"> <br>

*   **列定义**：
    *   **原文**：原始词汇或短语（例如：日语“ルカ”），正则（例如：`Genshin( Impact)?`）
    *   **译文**：“原文”设定的目标翻译文本（例如：中文“鲁卡”）。
    *   **描述**：可选字段，用于为该术语条目添加备注、上下文说明、使用场景或分类等（例如：“男性的名字”、“品牌名称”、“技术术语”）。

*   **右键菜单**：
    *   **插入行**：将在选择的行下面，插入空行。
    *   **删除行**：删除选择的行，可选多行。

*   **自动排序**：点击表格的表头，可将按照该列内容，进行升序或者降序排列全部内容

## 进阶技巧

1.  **提高t++提取的rpg和gal的ai翻译质量技巧**：[视频链接]( https://www.bilibili.com/video/BV1j1VyzqERD/?share_source=copy_web&vd_source=b0eede35fc5eaa5c382509c6040d6501)
