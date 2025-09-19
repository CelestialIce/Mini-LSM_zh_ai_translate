## 章节概述
![[Pasted image 20250920020040.png]]

在本章中，你将：

*   将 SST 集成到 LSM 的读取路径中。
*   为包含 SST 的 LSM 实现 `get` 读取路径。
*   为包含 SST 的 LSM 实现 `scan` 读取路径。

要将测试用-例复制到初始代码并运行它们，请执行：

```bash
cargo x copy-test --week 1 --day 5
cargo x scheck
```

---

### 任务 1: 双路合并迭代器 (Two Merge Iterator)

在此任务中，你需要修改：

*   `src/iterators/two_merge_iterator.rs`

你已经实现了一个合并迭代器，用于合并**相同类型**的迭代器（即内存表迭代器）。现在我们已经实现了 SST 格式，我们既有磁盘上的 SST 结构，也有内存中的内存表。当我们从存储引擎进行扫描时，我们需要将来自内存表迭代器和 SST 迭代器的数据合并成一个。在这种情况下，我们需要一个 `TwoMergeIterator<X, Y>` 来合并两种不同类型的迭代器。

你可以在 `two_merge_iterator.rs` 中实现 `TwoMergeIterator`。由于这里我们只有两个迭代器，我们不需要维护一个二叉堆。相反，我们可以简单地使用一个标志来指示从哪个迭代器读取数据。与 `MergeIterator` 类似，如果在两个迭代器中都找到了相同的键，则第一个迭代器优先。

---

### 任务 2: 读取路径 - 扫描 (Scan)

在此任务中，你需要修改：

*   `src/lsm_iterator.rs`
*   `src/lsm_storage.rs`

在实现了 `TwoMergeIterator` 之后，我们可以将 `LsmIteratorInner` 的类型更改为：

```rust
type LsmIteratorInner =
    TwoMergeIterator<MergeIterator<MemTableIterator>, MergeIterator<SsTableIterator>>;
```
这样，我们 LSM 存储引擎的内部迭代器将是一个结合了来自内存表和 SST 数据的迭代器。

目前，我们的 SST 迭代器不支持扫描的结束边界。为了解决这个问题，你需要在 `LsmIterator` 内部实现这个边界检查。这涉及到更新 `LsmIterator::new` 构造函数以接受一个 `end_bound` 参数：

```rust
pub(crate) fn new(iter: LsmIteratorInner, end_bound: Bound<Bytes>) -> Result<Self> {}
```
然后，你需要修改 `LsmIterator` 的迭代逻辑，以确保当内部迭代器的键达到或超过这个指定的 `end_bound` 时停止迭代。

我们的测试用例将在 `l0_sstables` 中生成一些内存表和 SST，你需要在此任务中正确地扫描出所有这些数据。在下一章之前，你不需要刷写 SST。因此，你可以继续修改你的 `LsmStorageInner::scan` 接口，为所有内存表和 SST 创建一个合并迭代器，从而完成你的存储引擎的读取路径。

因为 `SsTableIterator::create` 涉及 I/O 操作并且可能很慢，我们不希望在状态的临界区（critical section）内执行此操作。因此，你应该首先获取状态的读锁并克隆 LSM 状态快照的 `Arc`。然后，你应该释放锁。之后，你可以遍历所有的 L0 SSTs 并为它们中的每一个创建迭代器，然后创建一个合并迭代器来检索数据。

```rust
fn scan(&self) {
    let snapshot = {
        let guard = self.state.read();
        Arc::clone(&guard)
    };
    // 创建迭代器并进行寻道
}
```

在 LSM 存储状态中，我们只在 `l0_sstables` 向量中存储 SST 的 ID。你需要从 `sstables` 哈希映射中检索实际的 SST 对象。

---

### 任务 3: 读取路径 - 获取 (Get)

在此任务中，你需要修改：

*   `src/lsm_storage.rs`

对于 `get` 请求，它将被处理为在内存表中的查找，然后在 SST 上的扫描。在查询完所有内存表之后，你可以为所有 SST 创建一个合并迭代器。你可以寻道到用户想要查找的键。寻道有两种可能性：键与用户查询的相同，或者键不同/不存在。你只应该在键存在且与查询的键相同时才将值返回给用户。你也应该像上一节一样，减少状态锁的临界区。同时，记得处理被删除的键。

---

### 测试你的理解

1.  **考虑一个用户有一个迭代器来遍历整个存储引擎，而这个存储引擎有 1TB 大，因此扫描所有数据需要大约 1 小时。如果用户这样做，可能会出现什么问题？**（这是一个很好的问题，我们将在课程的不同阶段多次提出...）
2.  **一些 LSM-tree 存储引擎提供的另一个流行接口是 `multi-get`（或 `vectored get`）。用户可以传递一个他们想要检索的键的列表。该接口返回每个键的值。** 例如，`multi_get(vec!["a", "b", "c", "d"])` -> `a=1, b=2, c=3, d=4`。显然，一个简单的实现就是对每个键进行一次单独的 `get`。你将如何实现 `multi-get` 接口，并且可以做哪些优化来使其更高效？（提示：`get` 过程中的一些操作对于所有键只需要执行一次，除此之外，你可以考虑一种改进的磁盘 I/O 接口来更好地支持这个 `multi-get` 接口）。

我们不为这些问题提供参考答案，欢迎在 Discord 社区中自由讨论。

---

### 奖励任务

*   **动态分发的成本 (The Cost of Dynamic Dispatch)**。实现一个 `Box<dyn StorageIterator>` 版本的合并迭代器，并进行基准测试以查看性能差异。
*   **并行寻道 (Parallel Seek)**。创建一个合并迭代器需要加载所有底层 SST 的第一个块（当你创建 `SSTIterator` 时）。你可以将创建迭代器的过程并行化。