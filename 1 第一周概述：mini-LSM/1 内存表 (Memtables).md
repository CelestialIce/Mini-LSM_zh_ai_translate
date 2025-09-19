## 章节概述
![[Pasted image 20250920014545.png]]

在本章中，你将：

*   基于跳表（skiplist）实现内存表（memtable）。
*   实现冻结内存表的逻辑。
*   为内存表实现 LSM 读取路径的 `get` 操作。

要将测试用例复制到初始代码并运行它们，请执行：

```bash
cargo x copy-test --week 1 --day 1
cargo x scheck
```

---

### 任务 1: 基于跳表的内存表

在此任务中，你需要修改：

*   `src/mem_table.rs`

首先，我们来实现 LSM 存储引擎的内存结构——内存表（memtable）。我们选择 `crossbeam` 的跳表（skiplist）实现作为内存表的数据结构，因为它支持无锁的并发读写。我们不会深入探讨跳表的工作原理，简而言-之，它是一个有序的键值映射，可以轻松地支持并发读写。

`crossbeam-skiplist` 提供了与 Rust 标准库的 `BTreeMap` 类似的接口：`insert`、`get` 和 `iter`。唯一的区别是，修改接口（即 `insert`）只需要对跳表的不可变引用，而不是可变引用。因此，在你的实现中，实现内存表结构时不应该使用任何互斥锁（mutex）。

你还会注意到 `MemTable` 结构没有 `delete` 接口。在 mini-lsm 的实现中，删除操作通过一个键对应一个空值来表示。

在此任务中，你需要实现 `MemTable::get` 和 `MemTable::put` 以支持对内存表的修改。请注意，如果一个键已经存在，`put` 操作应该总是覆盖它。在单个内存表中，同一个键不会有多个条目。

我们使用 `bytes` 包来存储内存表中的数据。`bytes::Bytes` 类似于 `Arc<[u8]>`。当你克隆 `Bytes` 或获取 `Bytes` 的一个切片时，底层数据不会被复制，因此克隆操作的成本很低。它只是创建了一个对存储区域的新引用，当没有任何引用指向该区域时，存储区域才会被释放。

---

### 任务 2: 引擎中的单个内存表

在此任务中，你需要修改：

*   `src/lsm_storage.rs`

现在，我们将第一个数据结构——内存表——添加到 LSM 的状态中。在 `LsmStorageState::create` 中，你会发现当一个 LSM 结构被创建时，我们会初始化一个 ID 为 0 的内存表。这是初始状态下的可变内存表。在任何时候，引擎都只有一个可变的内存表。内存表通常有一个大小限制（例如 256MB），当达到这个限制时，它将被冻结成一个不可变的内存表。

查看 `lsm_storage.rs`，你会发现有两个结构代表存储引擎：`MiniLSM` 和 `LsmStorageInner`。`MiniLSM` 是 `LsmStorageInner` 的一个简单封装。你将在 `LsmStorageInner` 中实现大部分功能，直到第二周的压缩（compaction）部分。

`LsmStorageState` 存储了 LSM 存储引擎的当前结构。目前，我们只会使用 `memtable` 字段，它存储了当前的可变内存表。在此任务中，你需要实现 `LsmStorageInner::get`、`LsmStorageInner::put` 和 `LsmStorageInner::delete`。所有这些操作都应该直接分派给当前的内存表。

![[Pasted image 20250920014558.png]]

你的 `delete` 实现应该为该键插入一个空切片，我们称之为**删除墓碑（delete tombstone）**。你的 `get` 实现需要相应地处理这种情况。

要访问内存表，你需要获取状态锁。由于我们的内存表实现对于 `put` 操作只需要一个不可变引用，你**只需**获取状态的**读锁**就可以修改内存表。这允许多个线程并发访问内存表。

---

### 任务 3: 写入路径 - 冻结内存表

在此任务中，你需要修改：

*   `src/lsm_storage.rs`
*   `src/mem_table.rs`

![[Pasted image 20250920014604.png]]

内存表的大小不能无限增长，当它达到大小限制时，我们需要将其冻结（之后再刷写到磁盘）。你可以在 `LsmStorageOptions` 中找到内存表的大小限制，它等于 SST 的大小限制（注意不是 `num_memtables_limit`）。这不是一个硬性限制，你应该尽力而为地去冻结内存表。

在此任务中，当向内存表 `put`/`delete` 一个键时，你需要计算其近似大小。这可以通过简单地累加 `put` 操作中所有键和值的总字节数来计算。如果一个键被 `put` 了两次，尽管跳表只包含最新的值，你仍可以在计算近似大小时将其计算两次。一旦内存表达到限制，你应该调用 `force_freeze_memtable` 来冻结当前内存表并创建一个新的。

`LsmStorageInner` 中的 `state: Arc<RwLock<Arc<LsmStorageState>>>` 字段采用这种结构，主要是为了使用**写时复制（Copy-on-Write, CoW）**策略来安全、并发地管理 LSM 树的整体状态：

1.  **内层的 `Arc<LsmStorageState>`**: 它持有一个 `LsmStorageState`（包含内存表列表、SST 引用等）的不可变快照。克隆这个 `Arc` 的成本非常低（只是一个原子引用计数的增加），并为任何读取者在其操作期间提供一个一致、不变的状态视图。

2.  **`RwLock<Arc<LsmStorageState>>`**: 这个读写锁保护指向当前 `Arc<LsmStorageState>`（即活动快照）的指针。

    *   **读取者**获取一个读锁，克隆 `Arc<LsmStorageState>`（从而获得当前快照的自己的引用），然后迅速释放读锁。之后，它们就可以在没有进一步锁定的情况下使用它们的快照进行工作。
    *   **写入者**（当修改状态时，例如冻结内存表）会：
        1.  创建一个新的 `LsmStorageState` 实例，通常是通过克隆当前快照的数据然后进行修改。
        2.  将这个新状态包装在一个新的 `Arc<LsmStorageState>` 中。
        3.  获取 `RwLock` 的写锁。
        4.  用新的 `Arc<LsmStorageState>` 替换旧的。
        5.  释放写锁。

3.  **外层的 `Arc<RwLock<...>>`**: 这使得 `RwLock` 本身（以及访问和更新状态的机制）可以在多个线程或应用中需要与 `LsmStorageInner` 交互的部分之间安全地共享。

这种 CoW 方法确保了读取者总能看到一个有效、一致的状态快照，并且受到的阻塞最小。写入者通过原子地替换整个状态快照来更新状态，减少了关键锁的持有时间，从而提高了并发性。

因为可能有多个线程向存储引擎写入数据，`force_freeze_memtable` 可能会被多个线程并发调用。你需要思考如何避免这种情况下的竞争条件。

在很多地方你可能都需要修改 LSM 的状态：冻结可变内存表、将内存表刷写为 SST，以及 GC/压缩。在所有这些修改过程中，都可能涉及 I/O 操作。一种直观的锁策略是：

```rust
fn freeze_memtable(&self) {
    let state = self.state.write();
    state.immutable_memtable.push(/* 某些东西 */);
    state.memtable = MemTable::create();
}
```
...也就是说，你在 LSM 状态的写锁内完成所有修改。

这在目前是可行的。但是，考虑一种情况，你想为你创建的每个内存表创建一个预写日志（write-ahead log）文件。

```rust
fn freeze_memtable(&self) {
    let state = self.state.write();
    state.immutable_memtable.push(/* 某些东西 */);
    state.memtable = MemTable::create_with_wal()?; // <- 可能需要几毫秒
}
```
现在，当我们冻结内存表时，其他线程在几毫秒内都无法访问 LSM 状态，这会造成延迟尖峰。

为了解决这个问题，我们可以将 I/O 操作移到锁区域之外。

```rust
fn freeze_memtable(&self) {
    let memtable = MemTable::create_with_wal()?; // <- 可能需要几毫秒
    {
        let state = self.state.write();
        state.immutable_memtable.push(/* 某些东西 */);
        state.memtable = memtable;
    }
}
```
这样，我们就不会在状态写锁区域内执行耗时的操作了。现在，再考虑一种情况：内存表即将达到容量限制，两个线程成功地向内存表中 `put` 了两个键，它们都在 `put` 之后发现内存表达到了容量限制。它们都会对内存表进行大小检查，并决定冻结它。在这种情况下，我们可能会创建一个空的内存表，然后它又被立即冻结了。

为了解决这个问题，所有的状态修改都应该通过状态锁进行同步。

```rust
fn put(&self, key: &[u8], value: &[u8]) {
    // 将数据放入内存表，检查容量，然后释放 LSM 状态的读锁
    if memtable_reaches_capacity_on_put {
        let state_lock = self.state_lock.lock();
        if /* 再次检查当前内存表是否达到容量 */ {
            self.freeze_memtable(&state_lock)?;
        }
    }
}
```
在未来的章节中，你会经常看到这种模式。例如，对于 L0 层的刷写：

```rust
fn force_flush_next_imm_memtable(&self) {
    let state_lock = self.state_lock.lock();
    // 获取最旧的内存表，然后释放 LSM 状态的读锁
    // 将内容写入磁盘
    // 获取 LSM 状态的写锁并更新状态
}
```
这确保了只有一个线程能够修改 LSM 状态，同时仍然允许对 LSM 存储的并发访问。

在此任务中，你需要修改 `put` 和 `delete` 操作，以遵循内存表的软性容量限制。当达到限制时，调用 `force_freeze_memtable` 来冻结内存表。请注意，我们没有针对这种并发场景的测试用例，你需要自己考虑所有可能的竞争条件。同时，记得检查锁的区域，确保临界区（critical sections）是最小的必要范围。

你可以简单地将下一个内存表的 ID 赋值为 `self.next_sst_id()`。注意，`imm_memtables` 存储内存表的顺序是**从最新到最旧**。也就是说，`imm_memtables.first()` 应该是最后一个被冻结的内存表。

---

### 任务 4: 读取路径 - Get 操作

在此任务中，你需要修改：

*   `src/lsm_storage.rs`

现在你有了多个内存表，你需要修改你的读取路径 `get` 函数，以获取一个键的最新版本。请确保你**从最新到最旧**的顺序查询内存表。

---

### 测试你的理解

1.  **为什么内存表不提供 `delete` API？**
2.  **内存表存储所有写操作，而不是只存储一个键的最新版本，这有意义吗？** 例如，用户向同一个内存表依次 `put` 了 `a->1`, `a->2`, 和 `a->3`。
3.  **是否可以使用其他数据结构作为 LSM 中的内存表？** 使用跳表的优缺点是什么？
4.  **为什么我们需要 `state` 和 `state_lock` 的组合？** 我们能只用 `state.read()` 和 `state.write()` 吗？
5.  **为什么存储和查询内存表的顺序很重要？** 如果一个键出现在多个内存表中，你应该返回哪个版本给用户？
6.  **内存表的内存布局是否高效/是否具有良好的数据局部性？** (思考一下 `Bytes` 是如何实现并存储在跳表中的...) 有哪些可能的优化可以使内存表更高效？
7.  **我们在本课程中使用的是 `parking_lot` 锁。它的读写锁是公平锁吗？** 如果有一个写入者正在等待现有的读取者结束，那么那些试图获取读锁的读取者可能会发生什么？
8.  **在冻结内存表之后，是否有可能某些线程仍然持有旧的 LSM 状态，并写入到这些已经不可变的内存表中？** 你的解决方案是如何防止这种情况发生的？
9.  **在好几个地方，你可能首先获取 `state` 的读锁，然后释放它，再获取写锁（这两个操作可能在不同的函数中，但由于函数调用而顺序发生）。这与直接将读锁升级为写锁有何不同？** 是否有必要使用升级锁而不是先释放再获取，升级锁的成本是什么？

我们不为这些问题提供参考答案，欢迎在 Discord 社区中自由讨论。

---

### 奖励任务

*   **更多的内存表格式**。你可以实现其他格式的内存表。例如，BTree 内存表、向量（vector）内存表和 ART (Adaptive Radix Tree) 内存表。