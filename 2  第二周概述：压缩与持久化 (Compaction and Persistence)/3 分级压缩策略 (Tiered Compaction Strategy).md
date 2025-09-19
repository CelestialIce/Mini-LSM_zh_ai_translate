## 章节概述
![[Pasted image 20250920031836.png]]


在本章中，你将：

*   实现一个分级压缩策略，并在压缩模拟器上进行模拟。
*   将分级压缩策略整合到系统中。

本章中我们讨论的**分级压缩 (tiered compaction)** 与 RocksDB 的**通用压缩 (universal compaction)** 相同。我们将交替使用这两个术语。

要将测试用例复制到初始代码并运行它们，请执行：

```bash
cargo x copy-test --week 2 --day 3
cargo x scheck
```

在阅读本章之前，建议先看一下第二周的概述，以便对压缩有一个总体的了解。

---

### 任务 1: 通用压缩

在本章中，你将实现 RocksDB 的通用压缩，它属于分级压缩策略家族。与简单分层压缩策略类似，我们在该压缩策略中只使用文件数量作为指标。并且，当我们触发压缩任务时，我们总是将一个完整的有序运行段（tier）包含在压缩任务中。

#### 任务 1.0: 前提条件

在此任务中，你需要修改：

*   `src/compact/tiered.rs`

在通用压缩中，我们不在 LSM 状态中使用 L0 SSTs。相反，我们直接将新的 SSTs 刷写到一个单独的有序运行段（称为**级别/tier**）。在 LSM 状态中，`levels` 现在将包含所有的级别，其中最低的索引是最新的 SST 刷写。`levels` 向量中的每个元素存储一个元组：级别 ID（用作 tier ID）和该级别中的 SSTs。每次你刷写 L0 SSTs 时，你应该将 SST 刷写到一个放置在向量前面的级别中。压缩模拟器根据第一个 SST 的 ID 生成级别 ID，你在你的实现中也应该这样做。

通用压缩只会在级别（有序运行段）的数量达到 `num_tiers` 时才触发任务。否则，它不触发任何压缩。

#### 任务 1.1: 由空间放大率触发

通用压缩的第一个触发器是**空间放大率 (space amplification ratio)**。正如我们在概述章节中讨论的，空间放大可以通过 `engine_size / last_level_size` 来估算。在我们的实现中，我们通过 `(除最后一层外的所有层级大小) / (最后一层大小)` 来计算空间放大率，这样比率可以缩放到 `[0, +inf)` 而不是 `[1, +inf)`。这也与 RocksDB 的实现一致。

我们这样计算空间放大率的原因是，我们将引擎建模为存储固定数量的用户数据（例如，假设是 100GB），并且用户通过向引擎写入来不断更新值。因此，最终，所有的键都会被推到最底层的级别，最底层的大小应该等于数据量（100GB），而上层则包含了尚未被压缩到最底层的对数据的更新。

当 `(除最后一层外的所有层级大小) / (最后一层大小) >= max_size_amplification_percent * 1%` 时，我们需要触发一次完全压缩。例如，如果我们有如下的 LSM 状态：

```
Tier 3: 1 个文件
Tier 2: 1 个文件 ; 除最后一层外的所有层级大小 = 2
Tier 1: 1 个文件 ; 最后一层大小 = 1, 2/1 = 2
```
假设 `max_size_amplification_percent = 200`，我们现在应该触发一次完全压缩。

在你实现这个触发器后，你可以运行压缩模拟器。你会看到：

```bash
cargo run --bin compaction-simulator tiered --iterations 10
=== Iteration 2 ===
--- After Flush ---
L3 (1): [3]
L2 (1): [2]
L1 (1): [1]
--- Compaction Task ---
compaction triggered by space amplification ratio: 200
L3 [3] L2 [2] L1 [1] -> [4, 5, 6]
--- After Compaction ---
L4 (3): [3, 2, 1]
```
有了这个触发器，我们只会在达到空间放大率时才触发完全压缩。在模拟结束时，你会看到：

```bash
cargo run --bin compaction-simulator tiered
...
=== Iteration 7 ===
...
--- Statistics ---
Write Amplification: 16/8=2.000x
Maximum Space Usage: 16/8=2.000x
Read Amplification: 1x

...
=== Iteration 49 ===
...
--- Statistics ---
Write Amplification: 82/50=1.640x
Maximum Space Usage: 50/50=1.000x
Read Amplification: 27x
```
压缩模拟器中的 `num_tiers` 被设置为 8。然而，LSM 状态中的级别远多于 8 个，这导致了很高的读放大。

当前的触发器只减少了空间放大。我们需要为压缩算法添加新的触发器来减少读放大。

#### 任务 1.2: 由大小比率触发

下一个触发器是**大小比率触发器 (size ratio trigger)**。该触发器维持级别之间的大小比率。从第一个级别开始，我们计算 `(当前级别的大小) / (所有之前级别的总和)`。对于第一个遇到的、该值 `> (100 + size_ratio) * 1%` 的级别，我们将合并所有之前的级别（不包括当前级别）。我们只在有超过 `min_merge_width` 个级别需要被合并时才进行此压缩。

例如，给定以下 LSM 状态，并假设 `size_ratio = 1`，`min_merge_width = 2`。当比率值 `> 101%` 时，我们应该进行压缩：

*   例子 1:
    ```
    Tier 3: 1
    Tier 2: 1 ; 1 / 1 = 1
    Tier 1: 1 ; 1 / (1 + 1) = 0.5, 不触发压缩
    ```
*   例子 2:
    ```
    Tier 3: 1
    Tier 2: 1 ; 1 / 1 = 1
    Tier 1: 3 ; 3 / (1 + 1) = 1.5, 压缩 tier 2+3
    ```
*   例子 3:
    ```
    Tier 3: 1
    Tier 2: 2 ; 2 / 1 = 2, 然而, 只压缩一个级别没有意义; 并且注意 min_merge_width=2
    Tier 1: 4 ; 4 / 3 = 1.33, 压缩 tier 2+3
    ```
有了这个触发器，你将在压缩模拟器中观察到以下情况：
```bash
cargo run --bin compaction-simulator tiered
...
--- Statistics ---
Write Amplification: 119/50=2.380x
Maximum Space Usage: 52/50=1.040x
Read Amplification: 7x

cargo run --bin compaction-simulator tiered --iterations 200 --size-only
...
--- Statistics ---
Write Amplification: 537/200=2.685x
Maximum Space Usage: 200/200=1.000x
Read Amplification: 38x
```
只有 1 个 SST 的级别会变少，压缩算法将通过大小比率来维持级别从小到大的尺寸。然而，当 LSM 状态中有更多的 SSTs 时，仍然会出现我们有超过 `num_tiers` 个级别的情况。为了限制级别的数量，我们需要另一个触发器。

#### 任务 1.3: 减少有序运行段

如果之前的触发器都没有产生压缩任务，我们将进行一次主压缩（major compaction），将从第一个到最多 `max_merge_tiers` 个级别的 SST 文件合并成一个级别，以减少级别的数量。

启用此压缩触发器后，你将看到：
```bash
cargo run --bin compaction-simulator-ref tiered --iterations 200 --size-only
...
--- Statistics ---
Write Amplification: 742/200=3.710x
Maximum Space Usage: 280/200=1.400x
Read Amplification: 7x
```
你也可以尝试使用更多数量的级别进行分级压缩：
```bash
cargo run --bin compaction-simulator tiered --iterations 200 --size-only --num-tiers 16
...
--- Statistics ---
Write Amplification: 607/200=3.035x
Maximum Space Usage: 350/200=1.750x
Read Amplification: 12x
```
**注意**：我们没有为这部分提供细粒度的单元测试。你可以运行压缩模拟器并与参考解决方案的输出进行比较，以判断你的实现是否正确。

---

### 任务 2: 与读取路径集成

在此任务中，你需要修改：

*   `src/compact.rs`
*   `src/lsm_storage.rs`

由于分级压缩不使用 LSM 状态的 L0 层，你应该直接将你的内存表刷写到一个新的级别，而不是作为 L0 SST。你可以使用 `self.compaction_controller.flush_to_l0()` 来判断是否要刷写到 L0。你可以使用第一个输出的 SST ID 作为新有序运行段的级别/tier ID。你还需要修改你的压缩过程，为分级压缩任务构造合并迭代器。

---

### 相关阅读

*   [Universal Compaction - RocksDB Wiki](https://github.com/facebook/rocksdb/wiki/Universal-Compaction)

---

### 测试你的理解

1.  **分级压缩的预估写放大是多少？**（好吧，这个很难估算……但如果没有最后的“减少有序运行段”触发器呢？）
2.  **分级压缩的预估读放大是多少？**
3.  **与简单分层/分级压缩相比，通用压缩的优缺点是什么？**
4.  **运行通用压缩需要多少存储空间（与用户数据大小相比）？**
5.  **我们可以合并 LSM 状态中不相邻的两个级别吗？**
6.  **如果对于分级压缩，压缩速度跟不上 SST 的刷写速度会发生什么？**
7.  **如果系统并行调度多个压缩任务，可能需要考虑什么？**
8.  **SSD 也会写入自己的日志（它基本上是一个日志结构的存储）。如果 SSD 的写放大是 2x，整个系统的端到端写放大是多少？** 相关阅读：[ZNS: Avoiding the Block Interface Tax for Flash-based SSDs](https://www.usenix.org/conference/atc21/presentation/baskaran)。
9.  **考虑用户选择为分级压缩保留大量有序运行段（例如 300 个）的情况。为了使读取路径更快，保留一些数据结构来帮助减少在每一层中为某些键范围查找要读取的 SSTs 的时间复杂度（例如，到 O(log n)）是一个好主意吗？** 注意，通常情况下，你需要在每个有序运行段中进行二分查找来找到你需要读取的键范围。（可以看看 [Neon 的 layer map 实现](https://neon.tech/blog/long-read-layer-files-in-neon-storage-engine)！）

我们不为这些问题提供参考答案，欢迎在 Discord 社区中自由讨论。