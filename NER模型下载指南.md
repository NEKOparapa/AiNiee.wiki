## 一、模型简介
spaCy 提供了一系列**预训练的语言模型**，包含以下功能：
- **词性标注** (Part-of-Speech Tagging)
- **命名实体识别** (Named Entity Recognition, NER)
- **文本分类** (Text Classification)

这些模型由 spaCy 官方在不同语料库（如 Web 文本、新闻）上训练，支持 **70+ 种语言**。

---

## 二、模型命名规则
模型名称遵循统一格式：  
**`[语言]_[类型]_[来源]_[大小]`**

| 字段        | 说明                                                                 | 常见值                |
|-------------|----------------------------------------------------------------------|-----------------------|
| `语言`      | 语言代码（ISO 639-1）                                               | `en` (英语), `zh` (中文), `de` (德语) |
| `类型`      | 模型能力范围                                                        | `core` (通用能力)       |
| `来源`      | 训练数据来源                                                        | `web` (网络文本), `news` (新闻) |
| `大小`      | 模型大小与能力：<br> • `sm`：轻量版（无词向量）<br> • `md`：平衡版<br> • `lg`：完整版（含词向量）<br> • `trf`：Transformer 版 (如 `en_core_web_trf`) | `sm`, `md`, `lg`, `trf` |

### 示例：
- `ja_core_news_sm`：**日语**通用模型，基于**新闻文本**训练，**轻量版**
- `zh_core_web_md`：**中文**通用模型，基于**网络文本**训练，**平衡版**

---

## 三、模型下载地址
您可以从 spaCy 官网或其 GitHub Releases 页面下载所需的模型。

> **💡 提示**
> 轻量版 (`sm`) 模型因不含词向量，在任务上效果欠佳，因此主要推荐中等 (`md`) 及以上版本。

| 语言 | 模型大小 | 模型名称 | 下载链接 (GitHub) |
| :--- | :--- | :--- | :--- |
| **英语 (en)** | 中等模型 | `en_core_web_md` | [下载](https://github.com/explosion/spacy-models/releases/tag/en_core_web_md-3.8.0) |
| | 大型模型 | `en_core_web_lg` | [下载](https://github.com/explosion/spacy-models/releases/tag/en_core_web_lg-3.8.0) |
| **中文 (zh)** | 中等模型 | `zh_core_web_md` | [下载](https://github.com/explosion/spacy-models/releases/tag/zh_core_web_md-3.8.0) |
| | 大型模型 | `zh_core_web_lg` | [下载](https://github.com/explosion/spacy-models/releases/tag/zh_core_web_lg-3.8.0) |
| **日语 (ja)** | 中等模型 | `ja_core_news_md` | [下载](https://github.com/explosion/spacy-models/releases/tag/ja_core_news_md-3.8.0) |
| | 大型模型 | `ja_core_news_lg` | [下载](https://github.com/explosion/spacy-models/releases/tag/ja_core_news_lg-3.8.0) |
| **韩语 (ko)** | 中等模型 | `ko_core_news_md` | [下载](https://github.com/explosion/spacy-models/releases/tag/ko_core_news_md-3.8.0) |
| | 大型模型 | `ko_core_news_lg` | [下载](https://github.com/explosion/spacy-models/releases/tag/ko_core_news_lg-3.8.0) |


---

## 四、模型使用方法

1.  **下载模型**

    从上方链接下载您需要的模型压缩包，例如 `ja_core_news_lg-3.8.0.tar.gz`。

2.  **解压并定位**

    解压后，找到最终的模型文件夹。路径通常如下：
    `解压后的根目录 / ja_core_news_lg / ja_core_news_lg-3.8.0`

3.  **放置模型**

    将第 2 步中找到的 `ja_core_news_lg-3.8.0` 文件夹完整复制到指定目录：
    `AiNiee根目录/Resource/Models/NER/`

4.  **刷新并选择**

    重新启动应用或点击“提取术语”按钮，您应该能在模型列表中看到并选择新添加的模型。



## 五、其他说明
1. 越大的模型识别准确率越高，但运行速度相差不大，可以尽可能使用大模型
2. 如果希望进一步提供在游戏，小说，文档的识别准确率，可以使用该领域的语料微调模型，官网有详细的训练教程
3. 模型文件可以在更新版本时，可以随着配置文件一同迁移过去。


## 六、注意事项
1. **模型与 spaCy 版本兼容**  
   使用 `spacy validate` 检查模型与当前 spaCy 版本的兼容性。

2. **`trf` 模型依赖**  
   ~~Transformer 模型需安装 `spacy-transformers` 和 PyTorch/TensorFlow。~~  
     目前官方支持n卡[最高12.x]和macOS ARM的GPU加速  
     Transformer 模型需先安装对应系统硬件的深度学习框架 `PyTorch/TensorFlow` [为避免后续依赖问题，n卡低于cuda13]  
     n卡需要官网下载安装cuda toolkit   
     [官网](https://spacy.io/usage)选择GPU安装对应的`spacy版本`和`spacy-curated-transformers`  
     模型的加载组件：["parser", "tagger", "lemmatizer", "attribute_ruler"]  
