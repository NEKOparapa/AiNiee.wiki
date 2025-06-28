

# 模型下载与使用指南  
*让 NLP 任务开箱即用*

---

## 一、模型简介
spaCy 提供了一系列**预训练的语言模型**，包含以下核心功能：
- **词性标注** (Part-of-Speech Tagging)
- **依存句法分析** (Dependency Parsing)
- **命名实体识别** (Named Entity Recognition, NER)
- **词向量表示** (Word Vectors - 仅限 `lg`/`trf` 模型)
- **文本分类** (Text Classification)

这些模型由 spaCy 官方在不同语料库（如 Web 文本、新闻）上训练，支持 **70+ 种语言**，是快速搭建 NLP 管道的基石。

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
- `en_core_web_sm`：**英语**通用模型，基于**网络文本**训练，**轻量版**
- `zh_core_web_md`：**中文**通用模型，基于**网络文本**训练，**平衡版**

---

## 三、模型下载地址与安装命令
通过 `pip` 或 `python -m spacy download` 安装（需先安装 `spacy` 库）：

| 模型名称          | 安装命令 (pip)                          | Python 命令                          |
|-------------------|-----------------------------------------|--------------------------------------|
| **英语 (en)**     |                                         |                                      |
| `en_core_web_sm`  | `pip install en-core-web-sm`            | `python -m spacy download en_core_web_sm` |
| `en_core_web_md`  | `pip install en-core-web-md`            | `python -m spacy download en_core_web_md` |
| `en_core_web_lg`  | `pip install en-core-web-lg`            | `python -m spacy download en_core_web_lg` |
| `en_core_web_trf` | `pip install en-core-web-trf`           | `python -m spacy download en_core_web_trf` |
| **中文 (zh)**     |                                         |                                      |
| `zh_core_web_sm`  | `pip install zh-core-web-sm`            | `python -m spacy download zh_core_web_sm` |
| `zh_core_web_md`  | `pip install zh-core-web-md`            | `python -m spacy download zh_core_web_md` |
| `zh_core_web_trf` | `pip install zh-core-web-trf`           | `python -m spacy download zh_core_web_trf` |
| **多语言 (xx)**   |                                         |                                      |
| `xx_ent_wiki_sm`  | `pip install xx-ent-wiki-sm`            | `python -m spacy download xx_ent_wiki_sm` |

> 💡 提示：建议使用 `pip install 模型包名` 方式安装（包名中的 `-` 替换原名的 `_`）。

---

## 四、基础使用方法
加载模型 → 处理文本 → 获取 NLP 属性：

```python
import spacy

# 1. 加载模型（以英文小模型为例）
nlp = spacy.load("en_core_web_sm")

# 2. 处理文本
text = "Apple is looking at buying U.K. startup for $1 billion"
doc = nlp(text)

# 3. 获取结果
for token in doc:
    print(token.text, token.pos_, token.dep_)

# 4. 提取实体
for ent in doc.ents:
    print(ent.text, ent.label_)  # 输出：Apple ORG, U.K. GPE, $1 billion MONEY
```

---

## 五、进阶使用技巧

### 1. 自定义管道组件
在模型管道中添加自定义函数（如情感分析）：

```python
from spacy.language import Language

@Language.component("custom_sentiment")
def custom_sentiment(doc):
    # 你的自定义逻辑（示例：简单情感打分）
    doc.sentiment = 0.5  # 假设中性情感
    return doc

nlp.add_pipe("custom_sentiment", last=True)
print(doc.sentiment)  # 输出: 0.5
```

### 2. 模型训练与更新
使用新数据微调已有模型（以 NER 为例）：

```python
from spacy.training import Example
import random

# 准备训练数据（示例）
TRAIN_DATA = [
    ("iPhone 12 is awesome", {"entities": [(0, 8, "GADGET")]}),
    ("Samsung Galaxy feels heavy", {"entities": [(0, 13, "GADGET")]})
]

# 创建优化器
optimizer = nlp.create_optimizer()

# 训练循环
for i in range(10):
    random.shuffle(TRAIN_DATA)
    for text, annotations in TRAIN_DATA:
        example = Example.from_dict(nlp.make_doc(text), annotations)
        nlp.update([example], sgd=optimizer)
```

### 3. 模型效率优化
启用 Transformer 模型的 GPU 加速：

```python
import spacy

nlp = spacy.load("en_core_web_trf")
nlp.to("cuda")  # 使用 GPU 加速

# 批量处理提高效率
texts = ["This is sentence 1.", "Another sentence here."]
docs = list(nlp.pipe(texts, batch_size=32))  # 批量处理
```

### 4. 模型打包与共享
将训练好的模型打包为 pip 包：

```bash
python -m spacy package ./model_output ./packages
# 生成一个 .tar.gz 文件，可直接通过 pip 安装
```

---

## 六、注意事项
1. **模型与 spaCy 版本兼容**  
   使用 `spacy validate` 检查模型与当前 spaCy 版本的兼容性。
2. **中文/日文需分词**  
   亚洲语言模型内置分词器，无需额外处理。
3. **`trf` 模型依赖**  
   Transformer 模型需安装 `spacy-transformers` 和 PyTorch/TensorFlow。

---

> 通过本指南，你可快速部署合适的 spaCy 模型到项目中。如需更高级功能（如定制训练、模型蒸馏），请参考 [spaCy 官方文档](https://spacy.io/usage)。