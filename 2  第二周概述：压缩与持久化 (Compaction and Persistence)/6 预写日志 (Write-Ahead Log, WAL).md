## 章节概述
![[Pasted image 20250920034213.png]]
在本章中，你将：

*   实现预写日志 (WAL) 文件的编码和解码。
*   在系统重启时从 WALs 中恢复内存表。

要将测试用例复制到初始代码并运行它们，请执行：

```bash
cargo x copy-test --week 2 --day 6
cargo x scheck
```

---

### 任务 1: WAL 编码

在此任务中，你需要修改：

*   `src/wal.rs`

在上一章中，我们实现了清单文件，使得 LSM 状态可以被持久化。并且我们实现了 `close` 函数，在停止引擎前将所有内存表刷写成 SSTs。现在，如果系统崩溃（例如，断电）了怎么办？我们可以将内存表的修改记录到 **WAL (预写日志)** 中，并在重启数据库时恢复 WALs。WAL 仅在 `self.options.enable_wal = true` 时启用。

WAL 的编码格式很简单，就是一系列的键值对：

| `key_len` | `key` | `value_len` | `value` |
|---|---|---|---|

你还需要实现 `recover` 函数来读取 WAL 并恢复一个内存表的状态。

请注意，我们使用 `BufWriter` 来写入 WAL。使用 `BufWriter` 可以减少对操作系统的系统调用次数，从而降低写入路径的延迟。当用户修改一个键时，数据并不保证被立即写入磁盘。相反，引擎只保证在调用 `sync` 时数据被持久化。为了正确地将数据持久化到磁盘，你需要首先通过调用 `flush()` 将数据从缓冲写入器刷写到文件对象，然后通过 `get_mut().sync_all()` 对文件执行 `fsync`。请注意，你只需要在引擎的 `sync` 被调用时执行 `fsync`。你不需要在每次写入数据时都执行 `fsync`。

---

### 任务 2: 集成 WALs

在此任务中，你需要修改：

*   `src/mem_table.rs`
*   `src/wal.rs`
*   `src/lsm_storage.rs`

`MemTable` 有一个 `wal` 字段。如果 `wal` 字段被设置为 `Some(wal)`，你在更新内存表时需要追加到 WAL。在你的 LSM 引擎中，如果 `enable_wal = true`，你需要创建 WALs。当新的内存表被创建时，你还需要使用 `ManifestRecord::NewMemtable` 记录来更新清单文件。

你可以通过使用 `create_with_wal` 函数来创建一个带有 WAL 的内存表。WAL 应该被写入存储目录中的 `<memtable_id>.wal`。如果这个内存表被刷写成一个 L0 SST，那么内存表的 ID 应该与 SST 的 ID 相同。

---

### 任务 3: 从 WALs 恢复

在此任务中，你需要修改：

*   `src/lsm_storage.rs`

如果启用了 WAL，在加载数据库时，你需要根据 WALs 来恢复内存表。你还需要实现数据库的 `sync` 函数。`sync` 的基本保证是，引擎确信数据已经被持久化到磁盘（并且在重启时将被恢复）。要实现这一点，你可以简单地同步与当前内存表对应的 WAL。

```bash
cargo run --bin mini-lsm-cli -- --enable-wal
```

记住要从状态中恢复正确的 `next_sst_id`，它应该是 `max{memtable id, sst id} + 1`。在你的 `close` 函数中，如果 `enable_wal` 被设置为 `true`，你不应该将内存表刷写成 SSTs，因为 WAL 本身提供了持久性。在关闭数据库之前，你应该等待所有的压缩和刷写线程退出。

---

### 测试你的理解

1.  **在你的引擎中，什么时候应该调用 `fsync`？如果你过于频繁地调用 `fsync`（例如，在每个 `put` 键请求时）会发生什么？**
2.  **通常在 SSD（固态硬盘）上，`fsync` 操作的成本有多高？**
3.  **你什么时候可以告诉用户他们的修改（put/delete）已经被持久化了？**
4.  **你如何处理 WAL 中损坏的数据？**
5.  **是否可以设计一个没有 WAL 的 LSM 引擎（例如，使用 L0 作为 WAL）？这种设计的含义会是什么？**

我们不为这些问题提供参考答案，欢迎在 Discord 社区中自由讨论。