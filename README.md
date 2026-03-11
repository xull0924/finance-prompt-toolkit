# finance-prompt-toolkit
基于大语言模型（LLM）和提示词工程的金融文本处理工具集，轻量实现金融文本的信息抽取、语义匹配与分类。

## 核心功能
- **信息抽取**：提取金融文本中的日期、股票名称、开盘价等关键实体，输出结构化JSON
- **文本匹配**：判断金融文本对的语义是否相似，输出「是/不是」二分类结果
- **文本分类**：将金融文本归类为新闻报道、财务报告等指定类别

## 环境依赖
```bash
# 安装依赖
pip install ollama rich
# 拉取模型
ollama pull qwen3:8b
```

## 快速开始
```bash
# 信息抽取
python finance_ie.py
# 文本匹配
python finance_text_matching.py
# 文本分类
python finance_classify.py
```

## 核心文件说明
| 文件 | 功能 |
|------|------|
| finance_ie.py | 金融实体信息抽取 |
| finance_text_matching.py | 金融文本语义匹配 |
| finance_classify.py | 金融文本分类 |

## 简单扩展
1. 新增抽取实体：修改`finance_ie.py`中的`schema`字典
2. 更换模型：修改文件中`ollama.chat`的`model`参数（如`llama3:70b`）
3. 扩展分类类别：补充`finance_classify.py`中的`class_examples`示例

## 注意事项
- 确保ollama服务运行且qwen3:8b模型已拉取
- 文本编码为UTF-8，避免乱码

### 总结
1. 项目核心是基于LLM+提示词工程实现金融文本的抽取、匹配、分类三大功能；
2. 部署仅需安装依赖、拉取模型，运行对应py文件即可使用；
3. 支持简单扩展（新增实体/更换模型/扩展分类），适配不同金融场景。
