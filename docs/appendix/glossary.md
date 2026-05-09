## C语言与Linux拾遗💻
### `external linkage` versus `internal linkage` & `static` versus `static inline`
1. 概念对比：链接与可见性
External Linkage (默认)
机制：全局可见
风险：若在头文件中定义，被多个 .c 包含会导致 链接错误 (Multiple Definition)。

static (Internal Linkage)
机制：文件作用域可见,**每个 .c 文件持有一份私有副本。**
风险：若在头文件中定义且未被调用，编译器会报 Unused Warning（浪费代码段空间）。

static inline (Internal + Optimization)
机制：内部链接 + 编译建议。享有**政策级照顾**：
特权：未被调用直接丢弃，不报 Unused 警告。
行为：被调用时进行**“类宏文本替换”**（二进制指令层面），消除函数跳转开销。

2. 决策标准：static vs static inline
核心权衡：代码体积 (Space) vs 调用开销 (Time)

3. 总结
static 负责物理隔离（解决符号冲突）；
inline 负责逻辑展开（以空间换时间）；
static inline 是头文件工具函数的最佳工程实践。