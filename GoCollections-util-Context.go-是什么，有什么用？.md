**github.com/tursom-im/context 旨在提供一个高性能的、能储存多种类型的元素的、且类型安全的 Map。** 核心思想借鉴了 Netty 的 *[FastTrheadLocal](https://github.com/netty/netty/blob/4.1/common/src/main/java/io/netty/util/concurrent/FastThreadLocal.java)*，映射方式使用数组+键在数组中的唯一索引，理论性能要比 hash map 高。

key，也就是*ContextKey*，必须通过`AllocateContextKeyWithDefault`方法分配。在每个 Context 对象的内部都有独立的原子化整数 *[keyId](https://github.com/tursom/GoCollections/blob/09bd3376a71040da36f3036bf8b5b6be9b475a57/util/Context.go#L18)*，每次分配*keyId*都会自增一并交给 *ContextKey *作为该键在数组中的索引（[link](https://github.com/tursom/GoCollections/blob/09bd3376a71040da36f3036bf8b5b6be9b475a57/util/Context.go#L60)）。当需要存取对象的时候，直接使用 key id 作为索引访问数组的对应位置（[get](https://github.com/tursom/GoCollections/blob/09bd3376a71040da36f3036bf8b5b6be9b475a57/util/Context.go#L105) 与 [set](https://github.com/tursom/GoCollections/blob/09bd3376a71040da36f3036bf8b5b6be9b475a57/util/Context.go#L115)），速度非常快。

因为Go泛型表达能力不足所致，该map的访问方式并非常规的 `map[key]`，而是相反的`key[map]`。通过*ContextKey*访问 map，可以使用其携带的泛型信息进行类型约束，提高安全性。

工作原理导致每分配一个 key，所有 map 所需的数组都会增长。为了防止数组过大，我们需要将不同工作环境的 map 区分开，由此诞生了*Context*。不同*Context*分配的 key 与 map 之间不互通，防止出现工作异常。
