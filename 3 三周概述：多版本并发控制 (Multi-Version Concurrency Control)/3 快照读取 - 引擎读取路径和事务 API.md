
在本章中，你将：

*   基于上一章完成读取路径，以支持快照读取。
*   实现事务 API 以支持快照读取。
*   实现引擎恢复过程，以正确恢复提交时间戳。

在今天结束时，你的引擎将能够为用户提供存储键空间的一致性视图。

在重构过程中，你可能需要根据需要将一些函数的签名从 `&self` 更改为 `self: &Arc<Self>`。

要运行测试用例，请执行：

```bash
cargo x copy-test --week 3 --day 3
cargo x scheck
```

**注意**：在完成本章后，你还需要通过 2.5 和 2.6 的测试用例。

---

### 任务 1: 带有读取时间戳的 LSM 迭代器

本章的目标是实现类似这样的功能：
```rust
let snapshot1 = engine.new_txn();
// 向引擎写入一些东西
let snapshot2 = engine.new_txn();
// 向引擎写入一些东西
snapshot1.get(/* ... */); // 我们可以检索到引擎先前状态的一个一致性快照
```
为了实现这一点，我们可以在创建事务时记录**读取时间戳 (read timestamp)**（即最新的已提交时间戳）。当我们通过该事务执行读取操作时，我们将只读取所有版本低于或等于该读取时间戳的键。

在此任务中，你需要修改：

*   `src/lsm_iterator.rs`

为此，你需要在 `LsmIterator` 中记录一个读取时间戳。
```rust
impl LsmIterator {
    pub(crate) fn new(
        iter: LsmIteratorInner,
        end_bound: Bound<Bytes>,
        read_ts: u64,
    ) -> Result<Self> {
        // ...
    }
}
```
并且你需要更改你的 LSM 迭代器的 `next` 逻辑以找到正确的键。

---

### 任务 2: 多版本扫描和获取

在此任务中，你需要修改：

*   `src/mvcc.rs`
*   `src/mvcc/txn.rs`
*   `src/lsm_storage.rs`

现在我们在 LSM 迭代器中有了 `read_ts`，我们可以在事务结构上实现 `scan` 和 `get`，这样我们就可以在存储引擎的给定时间点读取数据。

我们建议你在你的 `LsmStorageInner` 结构中创建类似 `scan_with_ts(/* 原始参数 */, read_ts: u64)` 和 `get_with_ts` 的辅助函数（如果需要）。存储引擎上原始的 `get/scan` 应该被实现为创建一个事务（快照）并在该事务上执行 `get/scan`。调用路径将是：

`LsmStorageInner::scan` -> `new_txn` 和 `Transaction::scan` -> `LsmStorageInner::scan_with_ts`

要在 `LsmStorageInner::scan` 中创建一个事务，我们需要向事务构造函数提供一个 `Arc<LsmStorageInner>`。因此，我们可以将 `scan` 的签名更改为接受 `self: &Arc<Self>` 而不仅仅是 `&self`，这样我们就可以通过 `let txn = self.mvcc().new_txn(self.clone(), /* ... */)` 来创建一个事务。

你还需要更改你的 `scan` 函数以返回一个 `TxnIterator`。我们必须确保当用户迭代引擎时快照是存活的，因此，`TxnIterator` 存储了快照对象。在 `TxnIterator` 内部，我们目前可以存储一个 `FusedIterator<LsmIterator>`。当我们实现 OCC 时，稍后会将其更改为其他东西。

你现在不需要实现 `Transaction::put/delete`，所有的修改仍然将通过引擎进行。

---

### 任务 3: 在 SST 中存储最大时间戳

在此任务中，你需要修改：

*   `src/table.rs`
*   `src/table/builder.rs`

在你的 SST 编码中，你应该在块元数据之后存储**最大时间戳 (largest timestamp)**，并在加载 SST 时恢复它。这将帮助系统在恢复系统时决定最新的提交时间戳。

---

### 任务 4: 恢复提交时间戳

现在我们在 SSTs 中有了最大时间戳信息，在 WAL 中有了时间戳信息，我们可以获取引擎启动前已提交的最大时间戳，并在创建 `mvcc` 对象时使用该时间戳作为最新的已提交时间戳。

如果未启用 WAL，你可以简单地通过在 SSTs 中找到最大时间戳来计算最新的已提交时间戳。如果启用了 WAL，你应该进一步迭代所有恢复的内存表并找到最大时间戳。

在此任务中，你需要修改：

*   `src/lsm_storage.rs`

我们没有为这部分提供测试用例。在完成本节后，你应该能通过之前所有章节的持久性测试（包括 2.5 和 2.6）。

---

### 测试你的理解

1.  **到目前为止，我们假设我们的 SST 文件使用一个单调递增的 ID 作为文件名。使用 `<level>_<begin_key>_<end_key>_<max_ts>.sst` 作为 SST 文件名可以吗？** 这可能会有什么潜在问题？
2.  **考虑一个事务/快照的替代实现。** 在我们的实现中，我们在迭代器和事务上下文中都有 `read_ts`，以便用户可以始终根据时间戳访问数据库某个版本的一致性视图。为了获得一个一致性快照，直接在事务上下文中存储当前的 LSM 状态（即，所有 SST ID、它们的层级信息，以及所有内存表 + ts）是否可行？这样做有什么优缺点？如果引擎没有内存表会怎样？如果引擎运行在像 S3 对象存储这样的分布式存储系统上会怎样？
3.  **考虑你正在为 MVCC Mini-LSM 引擎实现一个备份工具。** 仅仅复制所有 SST 文件而不备份 LSM 状态是否足够？为什么是或为什么不是？

我们不为这些问题提供参考答案，欢迎在 Discord 社区中自由讨论。