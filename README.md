# Confluence 文档搜索（confluence-search）

用于在已授权的 Confluence 环境中搜索内部知识库、系统文档、流程说明和项目资料。这个 skill 会先基于用户问题提炼搜索词，再调用只读接口拉取相关页面内容，最后输出带来源链接的中文总结。

## 核心能力

- 基于自然语言问题搜索 Confluence 中的相关页面，而不要求用户先提供精确标题或 pageId。
- 自动从问题里提炼 2-3 个搜索关键词，优先返回更贴近主题的文档。
- 抓取目标页面正文内容，并只围绕用户问题做定向总结。
- 输出结论时附上页面标题和链接，方便继续追溯原文。
- 全程只读，不做任何页面写入、评论或更新操作。

## 适用场景

- 用户想查内部 wiki、系统文档、流程规范、项目方案或团队知识沉淀。
- 用户只知道一个主题或关键词，希望快速找到相关 Confluence 页面。
- 用户希望基于 Confluence 文档得到一版经过整理的中文回答，而不是自己逐页翻找。
- 其他 skill 需要先读取 Confluence 文档作为输入，例如 `prd-design-brief`、`brd-analyzer`。

## 不适用场景

- 用户已经提供了完整 PRD，并希望从设计师视角做结构化提炼，此时更适合 `prd-design-brief`。
- 用户要对 Confluence 做编辑、补充内容、改状态或写评论，此 skill 不支持写操作。
- 当前机器未完成 Confluence 凭据配置，无法直接访问内部页面。

## 输入与前置条件

- 用户输入优先级：`自然语言问题` > `页面标题关键词` > `Confluence 链接`。
- 本地必须存在凭据文件：`~/.confluence-credentials`。
- 凭据文件至少需要包含以下变量：
  - `CONFLUENCE_BASE_URL`
  - `CONFLUENCE_AUTH_TYPE`
  - `CONFLUENCE_TOKEN`
- 常见配置方式如下：

```bash
export CONFLUENCE_BASE_URL="https://confluence.shopee.io"
export CONFLUENCE_AUTH_TYPE="Bearer"
export CONFLUENCE_TOKEN="YOUR_PERSONAL_ACCESS_TOKEN"
```

- 推荐把文件权限收紧为：

```bash
chmod 600 ~/.confluence-credentials
```

## 使用方式

### 推荐指令

```text
帮我查一下 Confluence 里关于 JIT Drop Shipment 的文档
```

```text
搜索一下 Confluence，看看有没有供应商直发相关的流程说明
```

```text
请基于 Confluence 文档回答：Vendor Stock 页面是做什么的？
```

### 新机器授权配置

1. 创建凭据文件：`~/.confluence-credentials`
2. 填入 `CONFLUENCE_BASE_URL / CONFLUENCE_AUTH_TYPE / CONFLUENCE_TOKEN`
3. 如果是 Shopee 当前这套 Confluence，一般使用 `Bearer + Personal Access Token`
4. Token 获取路径通常为：`Confluence 右上角头像 → Profile → Personal Access Tokens → Create token`
5. 完成后可用一个最小请求验证是否配通

示例验证命令：

```bash
source ~/.confluence-credentials
python3 - <<'PY'
import os, json, urllib.request
base = os.environ["CONFLUENCE_BASE_URL"].rstrip("/")
auth_type = os.environ["CONFLUENCE_AUTH_TYPE"]
token = os.environ["CONFLUENCE_TOKEN"]
req = urllib.request.Request(
    f"{base}/rest/api/content?limit=1",
    headers={"Authorization": f"{auth_type} {token}", "Accept": "application/json"},
)
with urllib.request.urlopen(req, timeout=20) as r:
    data = json.load(r)
print("ok", data.get("size"))
PY
```

## 工作流程

1. 读取用户问题，并提炼出 2-3 个聚焦搜索词。
2. 调用 Confluence 搜索接口，获取最相关的一小批候选页面。
3. 抓取候选页面正文内容，筛掉明显不相关或内容为空的页面。
4. 仅围绕用户问题整理摘要，不做整页搬运。
5. 输出结论，并附上对应的页面标题和原始链接。

## 输出结果

- `直接回答`：先用 2-4 句话回应用户最核心的问题。
- `详细说明`：补充关键背景、规则、流程或定义。
- `来源链接`：列出引用到的 Confluence 页面标题与链接。
- `延伸阅读`：如果有高相关页面，可顺带给出进一步阅读入口。

## 目录说明

- `SKILL.md`：skill 的触发条件、执行流程和只读约束。
- `README.md`：当前这份面向使用者的能力、授权与使用说明。

## 注意事项

- 如果缺少 `~/.confluence-credentials`，应先完成授权配置再使用。
- 搜索结果弱相关时，应先收窄或重写关键词，而不是泛泛总结。
- 如果页面正文为空，通常是 Macro 页面或权限受限页面，需要换结果或让用户补充上下文。
- 输出时应尽量总结而不是长段引用原文，并始终保留来源链接。
