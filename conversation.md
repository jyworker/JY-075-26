# 修复 DecodersCpmMap 并发写入问题

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-26

---

**User**

修复  DecodersCpmMap  静态初始化  HashMap  在多线程首次加载时存在并发写入风险，可能导致  ConcurrentModificationException  的问题，应改为在 static 初始化块中构建 Map 后包装为  Collections.unmodifiableMap ，确保初始化完成后只读。

**Assistant**

我来帮你修复这个并发安全问题。首先让我找到 `DecodersCpmMap` 类的位置。

让我也查看一下测试文件，了解 `replaceDecoder` 和 `putDecoder` 方法的使用情况：


让我检查一下 `replaceDecoder` 和 `putDecoder` 方法在实际代码中的使用情况：



我来创建任务列表来规划修复工作：


现在开始修复工作。



现在修改 `DecodersCpmMap.java`，将静态初始化改为使用临时 HashMap 构建后包装为 `unmodifiableMap`，并移除修改方法：




现在移除不再需要的 `ConcurrentHashMap` 导入语句：



现在简化 static 块中的 HashMap 构造调用：








现在更新测试代码，移除依赖已删除方法的测试用例：






现在让我检查项目的构建配置，以便运行测试：






现在运行测试来验证修复：






测试通过了！让我再运行一下完整的测试套件，确保修改没有破坏其他代码：








修复已完成！让我查看一下最终修改后的文件内容：



修复已完成！以下是所做的修改总结：

## 修改内容

### 1. [DecodersCpmMap.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-26/src/main/java/com/emv/qrcode/core/configuration/DecodersCpmMap.java)

**关键修改（第 58-73 行）：**

```java
private static final Map<Class<?>, Class<? extends DecoderCpm<?>>> MAP_DECODERS;

static {
  final Map<Class<?>, Class<? extends DecoderCpm<?>>> decoders = new HashMap<>();
  decoders.put(BERTLBinary.class, BERTLBinaryDecoder.class);
  // ... 其他 put 操作
  MAP_DECODERS = Collections.unmodifiableMap(decoders);
}
```

**主要改进：**
- 移除了 `ConcurrentHashMap`，改用临时 `HashMap` 在 static 初始化块中构建
- 构建完成后用 `Collections.unmodifiableMap` 包装，确保初始化完成后完全只读
- 移除了 `replaceDecoder` 和 `putDecoder` 方法（这些方法仅在测试中使用，与只读设计冲突）
- 简化了 `getConfiguration()` 方法，直接返回已包装好的不可变 Map

### 2. [DecodersCpmMapTest.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-26/src/test/java/com/emv/qrcode/core/configuration/DecodersCpmMapTest.java)

- 移除了依赖已删除方法的测试用例
- 添加了 `testMapIsImmutableAfterInitialization` 测试，验证 Map 的不可变性

## 技术原理

**修复前的问题：**
- 虽然使用了 `ConcurrentHashMap`，但在多线程首次加载时，仍存在类初始化并发风险
- `put`、`replace`、`remove` 等修改操作在运行时可被调用，存在 `ConcurrentModificationException` 风险

**修复后的保障：**
1. JVM 类加载机制保证 static 初始化块只执行一次，且线程安全
2. `Collections.unmodifiableMap` 包装后，任何修改操作（put/remove/clear）都会抛出 `UnsupportedOperationException`
3. 彻底消除了运行时并发修改的可能性

所有测试已通过 ✅

---

