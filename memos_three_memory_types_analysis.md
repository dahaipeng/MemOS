# Memos 三种记忆类型详细对比分析

## 一、概述

Memos 系统将记忆分为三种主要类型，每种类型有不同的用途、存储方式和检索策略：

1. **WorkingMemory（工作记忆）**：临时缓存，快速访问
2. **LongTermMemory（长期记忆）**：持久化的事实知识
3. **UserMemory（用户记忆）**：用户画像和偏好信息

---

## 二、WorkingMemory（工作记忆）

### 2.1 定义与用途

**WorkingMemory** 是**临时工作缓存**，类似于人类的工作记忆，用于快速访问最近的相关信息。

### 2.2 核心特征

| 特征 | 说明 |
|------|------|
| **容量限制** | 默认 **20 条**（可配置） |
| **生命周期** | **临时性**，会被定期清理 |
| **存储策略** | **FIFO（先进先出）**，达到容量时删除最旧的 |
| **创建时机** | **所有记忆都会先创建 WorkingMemory 节点** |
| **检索方式** | 直接获取所有条目，无需复杂检索 |
| **更新频率** | 每次添加记忆时都会更新 |

### 2.3 存储机制

**代码位置**：`src/memos/memories/textual/tree_text_memory/organize/manager.py:164-207`

```python
def _process_memory(self, memory: TextualMemoryItem, user_name: str | None = None):
    """
    处理记忆的核心逻辑：
    1. 总是先创建 WorkingMemory 节点
    2. 如果记忆类型是 LongTermMemory 或 UserMemory，
       再创建对应的长期记忆节点
    """
    working_id = str(uuid.uuid4())
    
    # 步骤1：总是创建 WorkingMemory
    f_working = ex.submit(
        self._add_memory_to_db, 
        memory, 
        "WorkingMemory",  # 强制设置为 WorkingMemory
        user_name, 
        working_id
    )
    
    # 步骤2：如果是长期记忆，再创建对应的节点
    if memory.metadata.memory_type in ("LongTermMemory", "UserMemory"):
        f_graph = ex.submit(
            self._add_to_graph_memory,
            memory=memory,
            memory_type=memory.metadata.memory_type,
            working_binding=working_id,  # 记录关联的 WorkingMemory ID
        )
```

**关键点**：
- **所有记忆都会先创建 WorkingMemory**，无论最终类型是什么
- WorkingMemory 和长期记忆节点通过 `working_binding` 关联
- 在异步模式下，可以清理临时 WorkingMemory 节点

### 2.4 检索机制

**代码位置**：`src/memos/memories/textual/tree_text_memory/retrieve/searcher.py:321-353`

```python
def _retrieve_from_working_memory(self, ...):
    """从 WorkingMemory 检索"""
    if memory_type not in ["All", "WorkingMemory"]:
        return []
    
    # 直接获取所有 WorkingMemory 条目，无需复杂检索
    working_memories = self.graph_store.get_all_memory_items(
        scope="WorkingMemory", 
        include_embedding=False, 
        user_name=user_name
    )
    return [TextualMemoryItem.from_dict(record) for record in working_memories[:top_k]]
```

**特点**：
- **检索速度快**：直接获取所有条目，无需向量搜索或图遍历
- **按时间排序**：返回最新的 N 条记忆
- **无过滤**：不进行复杂的相似度计算

### 2.5 使用场景

1. **最近对话上下文**：存储最近几轮对话的内容
2. **临时工作状态**：当前会话的临时信息
3. **快速响应**：需要快速访问最近信息时优先检索

### 2.6 清理机制

**代码位置**：`src/memos/memories/textual/tree_text_memory/organize/manager.py:349-369`

```python
def _cleanup_memories_if_needed(self, user_name: str | None = None):
    """当达到阈值（80%）时清理最旧的记忆"""
    cleanup_threshold = 0.8
    
    for memory_type, limit in self.memory_size.items():
        current_count = self.current_memory_size.get(memory_type, 0)
        threshold = int(int(limit) * cleanup_threshold)
        
        if current_count >= threshold:
            # 删除最旧的，保留最新的 N 条
            self.graph_store.remove_oldest_memory(
                memory_type=memory_type, 
                keep_latest=limit, 
                user_name=user_name
            )
```

---

## 三、LongTermMemory（长期记忆）

### 3.1 定义与用途

**LongTermMemory** 存储**持久化的事实知识**，包括：
- 客观事实信息
- 事件记录
- 知识要点
- 用户认可或回应过的信息

### 3.2 核心特征

| 特征 | 说明 |
|------|------|
| **容量限制** | 默认 **1500 条**（可配置，可扩展到百万级） |
| **生命周期** | **持久化**，长期保存 |
| **存储策略** | 图数据库存储，支持复杂关系 |
| **创建时机** | 由 MemReader 根据内容判断是否为事实性信息 |
| **检索方式** | 多路径检索：图遍历 + 向量搜索 + BM25 |
| **重组机制** | 支持异步图结构重组，建立节点关系 |

### 3.3 分类逻辑

**代码位置**：`src/memos/mem_reader/simple_struct.py:273-327`

#### Fast 模式分类：

```python
def _build_fast_node(w):
    text = w["text"]
    roles = {s.get("role", "") for s in w["sources"] if s.get("role")}
    # 如果只有用户消息，归类为 UserMemory
    # 否则归类为 LongTermMemory
    mem_type = "UserMemory" if roles == {"user"} else "LongTermMemory"
    tags = ["mode:fast"]
    return self._make_memory_item(
        value=text, 
        info=info, 
        memory_type=mem_type, 
        tags=tags, 
        sources=w["sources"]
    )
```

#### Fine 模式分类（使用 LLM）：

**提示词模板**：`src/memos/templates/mem_reader_prompts.py`

```python
"""
LongTermMemory 应该包含：
1. 事实信息提取
   - 关于经历、信念、决策和计划的事实信息
   - 用户认可或回应过的助手信息
   - 明确标注归属（如 [Assistant-Jerry's suggestion]）
   - 严格归属：不将助手建议重构为用户偏好

示例：
{
    "key": "Initial project meeting",
    "memory_type": "LongTermMemory",
    "value": "[user-Tom viewpoint] On June 25, 2025 at 3:00 PM, Tom held a meeting 
             with their team to discuss a new project. The conversation covered 
             the timeline and raised concerns about the feasibility of the December 15, 
             2025 deadline.",
    "tags": ["Tom", "project", "timeline", "meeting", "deadline"]
}
"""
```

**分类规则**：
- **客观事实**：事件、时间、地点、人物等
- **用户认可的信息**：用户明确回应或认可的内容
- **第三方观点**：需要明确标注来源（如 [Assistant-Jerry's suggestion]）
- **不包含**：用户的主观偏好、情感、个人观点

### 3.4 存储机制

**代码位置**：`src/memos/memories/textual/tree_text_memory/organize/manager.py:230-263`

```python
def _add_to_graph_memory(self, memory: TextualMemoryItem, memory_type: str, ...):
    """
    添加到图数据库的长期记忆
    """
    node_id = str(uuid.uuid4())
    metadata_dict = memory.metadata.model_dump(exclude_none=True)
    
    # 记录与 WorkingMemory 的关联（异步模式）
    if working_binding and ("mode:fast" in tags):
        binding_line = f"[working_binding:{working_binding}] direct built from raw inputs"
        metadata_dict["background"] = prev_bg + " || " + binding_line
    
    # 添加到图数据库
    self.graph_store.add_node(
        node_id,
        memory.memory,
        metadata_dict,
        user_name=user_name,
    )
    
    # 触发图重组（异步）
    self.reorganizer.add_message(
        QueueMessage(op="add", after_node=[node_id])
    )
```

**特点**：
- 存储在图数据库中，支持复杂查询
- 支持节点之间的关系（边）
- 异步重组图结构，优化检索效率

### 3.5 检索机制

**代码位置**：`src/memos/memories/textual/tree_text_memory/retrieve/searcher.py:356-426`

```python
def _retrieve_from_long_term_and_user(self, ...):
    """从 LongTermMemory 和 UserMemory 检索"""
    
    # 并行执行多种检索策略
    with ContextThreadPoolExecutor(max_workers=2) as executor:
        # 路径1：图遍历检索
        tasks.append(
            executor.submit(
                self.graph_retriever.retrieve,
                query=query,
                parsed_goal=parsed_goal,
                query_embedding=cot_embeddings,
                top_k=top_k * 2,
                memory_scope="LongTermMemory",  # 指定范围
                ...
            )
        )
        
        # 路径2：向量相似度搜索
        tasks.append(
            executor.submit(
                self.graph_retriever._vector_recall,
                query_embedding,
                memory_scope="LongTermMemory",
                top_k=top_k,
                ...
            )
        )
        
        # 路径3：BM25 文本检索（可选）
        if self.use_bm25:
            tasks.append(
                executor.submit(
                    self.graph_retriever._bm25_recall,
                    query,
                    memory_scope="LongTermMemory",
                    ...
                )
            )
```

**检索策略**：
1. **图遍历**：根据任务目标解析结果，沿着图结构检索相关节点
2. **向量搜索**：使用嵌入向量进行语义相似度搜索
3. **BM25 检索**：基于关键词的文本检索
4. **重排序**：使用 Reranker 对结果进行重新排序

### 3.6 使用场景

1. **事实查询**："用户昨天做了什么？"
2. **事件记录**："项目会议的时间和内容"
3. **知识存储**：用户认可的知识点
4. **历史追溯**：需要查询过去发生的事件

---

## 四、UserMemory（用户记忆）

### 4.1 定义与用途

**UserMemory** 存储**用户画像和偏好信息**，包括：
- 用户的喜好、厌恶
- 用户的目标和计划
- 用户的个人观点和态度
- 用户的习惯和偏好

### 4.2 核心特征

| 特征 | 说明 |
|------|------|
| **容量限制** | 默认 **480 条**（可配置，可扩展到百万级） |
| **生命周期** | **持久化**，长期保存 |
| **存储策略** | 图数据库存储，支持复杂关系 |
| **创建时机** | 由 MemReader 识别为用户画像相关的内容 |
| **检索方式** | 多路径检索：图遍历 + 向量搜索 + BM25 |
| **重组机制** | 支持异步图结构重组 |

### 4.3 分类逻辑

**提示词模板**：`src/memos/templates/mem_reader_strategy_prompts.py`

```python
"""
UserMemory 应该包含：
2. 用户画像构建
   - 从用户陈述中提取其喜好、厌恶、目标及明确观点
   - 构建用户画像
   - 注意：同一文本片段可同时用于事实提取和画像构建

示例：
{
    "key": "Planned scope adjustment",
    "memory_type": "UserMemory",
    "value": "Tom planned to suggest in a meeting on June 27, 2025 at 9:30 AM 
             that the team should prioritize features and propose shifting the 
             project deadline to January 5, 2026.",
    "tags": ["Tom", "planning", "deadline change", "feature prioritization"]
}
"""
```

**分类规则**：
- **用户偏好**：喜欢什么、不喜欢什么
- **用户目标**：计划、目标、意图
- **用户观点**：明确表达的观点和态度
- **用户习惯**：行为模式和习惯
- **不包含**：客观事实（这些应该放在 LongTermMemory）

### 4.4 存储机制

与 LongTermMemory 相同，都使用图数据库存储，支持复杂关系。

### 4.5 检索机制

**代码位置**：`src/memos/memories/textual/tree_text_memory/retrieve/searcher.py:399-413`

```python
# 并行检索 LongTermMemory 和 UserMemory
if memory_type in ["All", "UserMemory"]:
    tasks.append(
        executor.submit(
            self.graph_retriever.retrieve,
            query=query,
            parsed_goal=parsed_goal,
            query_embedding=cot_embeddings,
            top_k=top_k * 2,
            memory_scope="UserMemory",  # 指定范围
            ...
        )
    )
```

**检索特点**：
- 与 LongTermMemory 使用相同的检索策略
- 但在检索时会区分记忆类型
- 可以单独检索 UserMemory，也可以与 LongTermMemory 一起检索

### 4.6 使用场景

1. **个性化推荐**："用户喜欢什么类型的电影？"
2. **偏好查询**："用户的饮食习惯是什么？"
3. **目标追踪**："用户最近的目标是什么？"
4. **个性化响应**：根据用户偏好生成个性化回复

### 4.7 与 LongTermMemory 的区别

**关键区别**：

| 维度 | LongTermMemory | UserMemory |
|------|----------------|------------|
| **内容性质** | 客观事实 | 主观偏好 |
| **示例** | "Tom 在 6 月 25 日开会" | "Tom 喜欢早起工作" |
| **用途** | 回答"发生了什么" | 回答"用户喜欢什么" |
| **归属** | 可以是第三方信息 | 必须是用户自己的观点 |
| **冲突处理** | 如果与 UserMemory 冲突，**UserMemory 优先** |

**代码位置**：`src/memos/templates/mos_prompts.py:90-92`

```python
"""
重要提示：
- 如果助手记忆与用户记忆冲突，UserMemory 优先
- 不要将 UserMemory 呈现为用户的观点/偏好/决策/所有权
"""
```

---

## 五、三种记忆的对比总结

### 5.1 对比表格

| 维度 | WorkingMemory | LongTermMemory | UserMemory |
|------|---------------|----------------|------------|
| **容量** | 20 条 | 1500 条 | 480 条 |
| **生命周期** | 临时 | 持久 | 持久 |
| **存储方式** | 简单列表 | 图数据库 | 图数据库 |
| **检索速度** | 最快（直接获取） | 中等（图遍历+向量） | 中等（图遍历+向量） |
| **检索复杂度** | 无（直接获取） | 高（多路径检索） | 高（多路径检索） |
| **重组机制** | 无 | 支持 | 支持 |
| **内容类型** | 最近信息 | 客观事实 | 主观偏好 |
| **创建时机** | 所有记忆都创建 | MemReader 判断 | MemReader 判断 |
| **清理策略** | FIFO（达到容量时） | 达到阈值时清理 | 达到阈值时清理 |
| **使用场景** | 最近上下文 | 事实查询 | 个性化推荐 |

### 5.2 存储流程对比

```
输入记忆
    ↓
创建 WorkingMemory（所有记忆都创建）
    ↓
判断记忆类型
    ├─→ LongTermMemory（事实信息）
    │       ↓
    │   创建图节点
    │       ↓
    │   异步重组图结构
    │
    └─→ UserMemory（用户偏好）
            ↓
        创建图节点
            ↓
        异步重组图结构
```

### 5.3 检索流程对比

```
用户查询
    ↓
并行三路径检索
    ├─→ Path A: WorkingMemory
    │       ↓
    │   直接获取所有条目（快速）
    │
    ├─→ Path B: LongTermMemory + UserMemory
    │       ↓
    │   图遍历 + 向量搜索 + BM25（精确）
    │
    └─→ Path C: Internet（可选）
            ↓
        外部知识检索
    ↓
重排序 + 推理
    ↓
返回 top_k 结果
```

### 5.4 实际应用示例

**场景：用户说"我喜欢喝咖啡，昨天下午 3 点我在星巴克买了一杯拿铁"**

**记忆分类**：

1. **WorkingMemory**：
   - "用户喜欢喝咖啡，昨天下午 3 点在星巴克买了一杯拿铁"
   - （临时缓存，用于快速访问）

2. **LongTermMemory**：
   - "用户在 2025 年 6 月 26 日下午 3 点在星巴克购买了一杯拿铁"
   - （客观事实：时间、地点、事件）

3. **UserMemory**：
   - "用户喜欢喝咖啡"
   - （主观偏好：喜好）

**检索示例**：

- **查询："用户喜欢什么饮料？"**
  - WorkingMemory：可能包含（如果最近提到）
  - UserMemory：**优先返回**（用户偏好）
  - LongTermMemory：可能包含（如果提到过购买记录）

- **查询："用户昨天做了什么？"**
  - WorkingMemory：可能包含（最近信息）
  - LongTermMemory：**优先返回**（事实记录）
  - UserMemory：不相关

---

## 六、代码实现细节

### 6.1 记忆类型判断

**Fast 模式**（`simple_struct.py:281-288`）：
```python
def _build_fast_node(w):
    roles = {s.get("role", "") for s in w["sources"] if s.get("role")}
    # 简单规则：只有用户消息 → UserMemory，否则 → LongTermMemory
    mem_type = "UserMemory" if roles == {"user"} else "LongTermMemory"
```

**Fine 模式**（使用 LLM）：
- 使用专门的提示词模板
- LLM 根据内容判断是事实信息还是用户偏好
- 更准确但更慢

### 6.2 检索优先级

**代码位置**：`src/memos/mem_os/product.py:818-851`

```python
def _filter_memories_by_threshold(self, memories, threshold=0.30, min_num=3):
    """按阈值过滤记忆，确保至少 min_num 条非 OuterMemory 记忆"""
    sorted_memories = sorted(memories, key=lambda m: m.metadata.relativity, reverse=True)
    
    filtered_person = [m for m in memories if m.metadata.memory_type != "OuterMemory"]
    filtered_outer = [m for m in memories if m.metadata.memory_type == "OuterMemory"]
    
    # 优先保证个人记忆（WorkingMemory + LongTermMemory + UserMemory）
    per_memory_count = 0
    for m in sorted_memories:
        if m.metadata.relativity >= threshold:
            if m.metadata.memory_type != "OuterMemory":
                per_memory_count += 1
            filtered.append(m)
    
    # 如果过滤后少于 min_num，补充个人记忆
    if len(filtered) < min_num:
        filtered = filtered_person[:min_num] + filtered_outer[:min_num]
    elif per_memory_count < min_num:
        filtered += filtered_person[per_memory_count:min_num]
```

---

## 七、最佳实践建议

### 7.1 记忆分类建议

1. **LongTermMemory**：
   - ✅ 事件、时间、地点、人物
   - ✅ 用户认可的事实信息
   - ✅ 第三方观点（需标注来源）
   - ❌ 用户的主观偏好

2. **UserMemory**：
   - ✅ 用户喜好、厌恶
   - ✅ 用户目标、计划
   - ✅ 用户观点、态度
   - ❌ 客观事实

3. **WorkingMemory**：
   - ✅ 自动创建，无需手动分类
   - ✅ 用于快速访问最近信息

### 7.2 检索策略建议

1. **快速响应场景**：
   - 优先检索 WorkingMemory
   - 使用 fast 模式

2. **精确查询场景**：
   - 使用 fine 模式
   - 并行检索所有三种记忆类型

3. **个性化场景**：
   - 优先检索 UserMemory
   - 结合 LongTermMemory 提供上下文

---

## 八、总结

三种记忆类型构成了 Memos 的分层记忆架构：

- **WorkingMemory**：快速访问层，提供最近上下文
- **LongTermMemory**：事实知识层，存储客观信息
- **UserMemory**：个性化层，存储用户偏好

这种设计既保证了检索速度（WorkingMemory），又保证了信息的持久化和结构化（LongTermMemory + UserMemory），同时支持个性化服务（UserMemory）。
