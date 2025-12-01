# Memos 记忆存储和提取机制分析

## 一、整体架构

Memos (Memory Operating System) 是一个记忆管理系统，采用分层架构：

```
MOSProduct/MOSCore (核心层)
    ↓
GeneralMemCube (记忆立方体层)
    ↓
BaseTextMemory (记忆类型层)
    ↓
MemoryManager/Searcher (存储/检索层)
    ↓
GraphStore (图数据库层)
```

## 二、记忆存储流程

### 2.1 存储入口

**主要入口：`MOSCore.add()` 方法** (`src/memos/mem_os/core.py:682-923`)

存储流程包括以下步骤：

1. **输入处理**：
   - 支持三种输入方式：
     - `messages`: 对话消息列表
     - `memory_content`: 直接的内存内容字符串
     - `doc_path`: 文档路径

2. **记忆提取** (`mem_reader.get_memory()`):
   - 使用 `MemReader` 从原始输入中提取结构化记忆
   - 对于对话消息，调用 LLM 进行记忆提取
   - 对于文档，进行解析和分块处理
   - 返回 `TextualMemoryItem` 列表

3. **记忆分类**：
   - 根据记忆类型分为：
     - **TextualMemory**: 文本记忆（主要类型）
     - **PreferenceMemory**: 偏好记忆
   - 每种类型可以并行处理

### 2.2 记忆存储到图数据库

**核心类：`MemoryManager.add()`** (`src/memos/memories/textual/tree_text_memory/organize/manager.py:87-116`)

#### 存储策略：

1. **三层记忆架构**：
   ```
   WorkingMemory (工作记忆)
       ↓
   LongTermMemory (长期记忆)
       ↓
   UserMemory (用户记忆)
   ```

2. **并行存储** (`_process_memory()`):
   - 每个记忆项都会：
     - **首先**创建 `WorkingMemory` 节点（临时工作记忆）
     - **然后**根据记忆类型创建对应的长期记忆节点：
       - `LongTermMemory`: 长期知识
       - `UserMemory`: 用户特定信息

3. **图数据库操作** (`_add_memory_to_db()`):
   ```python
   # 创建节点
   self.graph_store.add_node(
       node_id,           # UUID
       memory.memory,      # 记忆内容
       metadata,          # 元数据（包含记忆类型、用户ID等）
       user_name          # 用户名
   )
   ```

4. **元数据结构** (`TextualMemoryMetadata`):
   - `memory_type`: 记忆类型（WorkingMemory/LongTermMemory/UserMemory）
   - `user_id`: 用户ID
   - `session_id`: 会话ID
   - `embedding`: 向量嵌入
   - `relativity`: 相关性分数
   - `tags`: 标签
   - `background`: 背景信息
   - `sources`: 来源

5. **记忆重组** (`GraphStructureReorganizer`):
   - 异步重组图结构
   - 建立节点之间的关系（边）
   - 优化记忆组织结构

### 2.3 容量管理

**自动清理机制** (`_cleanup_memories_if_needed()`):

- 默认容量限制：
  - `WorkingMemory`: 20 条
  - `LongTermMemory`: 1500 条
  - `UserMemory`: 480 条

- FIFO (先进先出) 策略：
  - 当记忆数量达到阈值（80%）时，自动删除最旧的记忆
  - 保留最新的 N 条记忆

## 三、记忆提取流程

### 3.1 检索入口

**主要入口：`MOSCore.search()` 方法** (`src/memos/mem_os/core.py:544-680`)

### 3.2 检索流程

**核心类：`Searcher.search()`** (`src/memos/memories/textual/tree_text_memory/retrieve/searcher.py:109-169`)

检索采用多阶段管道：

```
用户查询
    ↓
TaskGoalParser (任务目标解析)
    ↓
GraphMemoryRetriever (图记忆检索)
    ↓
MemoryReranker (记忆重排序)
    ↓
MemoryReasoner (记忆推理)
    ↓
最终结果
```

#### 详细步骤：

1. **任务解析** (`_parse_task()`):
   - 使用 LLM 解析用户查询意图
   - 生成查询嵌入向量 (`query_embedding`)
   - 提取任务目标和关键信息
   - 可选：补充上下文信息

2. **多路径检索** (`_retrieve_paths()`):
   并行执行三个检索路径：

   **路径 A：工作记忆检索** (`_retrieve_from_working_memory`)
   - 从 `WorkingMemory` 中检索最近的相关记忆
   - 使用向量相似度搜索

   **路径 B：长期记忆检索** (`_retrieve_from_long_term_and_user`)
   - 从 `LongTermMemory` 和 `UserMemory` 中检索
   - 使用图遍历算法
   - 支持 BM25 文本检索（可选）

   **路径 C：互联网检索** (`_retrieve_from_internet`)
   - 可选的外部知识检索
   - 补充图数据库中没有的信息

3. **记忆重排序** (`MemoryReranker`):
   - 基于多个维度计算相关性分数：
     - 向量相似度
     - 记忆类型权重
     - 使用频率
     - 时间衰减
   - 排序并选择 top_k 结果

4. **记忆推理** (`MemoryReasoner`):
   - 使用 LLM 对检索到的记忆进行推理
   - 生成更准确的答案
   - 可选：使用 CoT (Chain of Thought) 推理

5. **结果后处理** (`post_retrieve()`):
   - 去重 (`_deduplicate_results`)
   - 排序和截断 (`_sort_and_trim`)
   - 更新使用历史 (`_update_usage_history`)

### 3.3 检索模式

支持两种检索模式：

- **fast 模式**：
  - 快速检索，牺牲部分精度
  - 使用简化的 CoT 提示
  - 适合实时对话场景

- **fine 模式**：
  - 精细检索，更高精度
  - 使用完整的 CoT 提示
  - 调用大模型进行深度推理
  - 适合需要高准确性的场景

### 3.4 检索策略

**搜索策略配置** (`search_strategy`):

- `bm25`: 启用 BM25 文本检索
- `cot`: 启用 Chain of Thought 推理
- `fast_graph`: 使用快速图遍历

## 四、数据存储层

### 4.1 图数据库

**支持的图数据库**：
- Neo4j (社区版/企业版)
- NebulaGraph
- PolarDB

**存储结构**：
- **节点 (Node)**：
  - ID: UUID
  - Memory: 记忆内容文本
  - Metadata: 元数据（JSON）

- **边 (Edge)**：
  - 类型：关系类型（如 RELATED_TO, MERGED_TO）
  - 方向：有向边
  - 权重：关系强度

### 4.2 向量存储

- 使用嵌入模型生成记忆的向量表示
- 支持向量相似度搜索
- 向量存储在节点的 metadata 中

## 五、关键特性

### 5.1 多用户支持

- 每个用户有独立的记忆空间
- 支持用户权限管理
- 支持记忆共享

### 5.2 异步处理

- 支持同步和异步两种模式
- 异步模式使用消息队列 (`mem_scheduler`)
- 后台重组图结构

### 5.3 记忆类型

1. **TextualMemory**: 文本记忆
   - WorkingMemory: 工作记忆
   - LongTermMemory: 长期记忆
   - UserMemory: 用户记忆
   - OuterMemory: 外部记忆（来自互联网）

2. **PreferenceMemory**: 偏好记忆
   - 用户偏好和习惯

3. **ActivationMemory**: 激活记忆
   - KV Cache 缓存

4. **ParametricMemory**: 参数记忆
   - 模型参数调整

## 六、性能优化

1. **并行处理**：
   - 使用线程池并行处理多个记忆
   - 并行执行多个检索路径

2. **缓存机制**：
   - 工作记忆缓存最近使用的记忆
   - 向量嵌入缓存

3. **批量操作**：
   - 批量添加记忆
   - 批量检索

4. **索引优化**：
   - 图数据库索引
   - 向量索引

## 七、总结

Memos 的记忆存储和提取机制具有以下特点：

1. **分层架构**：清晰的层次结构，便于扩展和维护
2. **多类型记忆**：支持多种记忆类型，满足不同场景需求
3. **智能检索**：多路径检索 + 重排序 + 推理，提高检索准确性
4. **自动管理**：自动容量管理和记忆重组
5. **高性能**：并行处理和缓存机制
6. **可扩展性**：支持多种图数据库和存储后端

整个系统设计充分考虑了记忆的存储、检索、管理和优化，是一个完整的记忆管理系统。
