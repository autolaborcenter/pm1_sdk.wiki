本节介绍机器人底盘与上位机通信使用的 `AutoCAN` 协议，以及 C++ 模板元加速编解码的原理。

*命名空间：`autolabor::can`*

# AutoCAN 协议

`AutoCAN` 协议实际上是 CAN 总线链路层协议在串行总线中的映射。在 `AutoCAN` 协议中定义了两种包：

|            | 包长度  | 对应 CAN 协议 |
| ---------- | ------- | ------------- |
| 无数据域包 | 6 字节  | 远程帧        |
| 有数据域包 | 14 字节 | 数据帧        |

两种包结构基本相同，唯一区别是是否包含一个 8 字节的数据域：

`| 头部（1）| 包信息（3）| 帧序号（1）| 数据域（0 或 8）| CRC 校验（1）`

其中，包信息的 3 个字节又分为：

`| 信息 0 | 信息 1 | 消息类型 |`

### 包数据结构

包数据结构直接对应于协议结构：

```c++
/** 无数据域 CAN 包 */
struct pack_no_data {
	uint8_t head;
	uint8_t info0;
	uint8_t info1;
	uint8_t type;
	uint8_t reserve;
	uint8_t crc;
};
		
/** 有数据域 CAN 包 */
struct pack_with_data {
	uint8_t head;
	uint8_t info0;
	uint8_t info1;
	uint8_t type;
	uint8_t frame_id;
	uint8_t data[8];
	uint8_t crc;
};
```

> 源码在[这里](https://github.com/autolaborcenter/pm1_sdk/blob/master/src/main/internal/can/pack.h)。实际的实现中还有解释 2 个信息字节`信息 0` 和`信息 1` 的结构。

## CRC 校验

> TODO

# 字节映射

C/C++ 的 `union` 特性使得同一块内存可以用两种不同的方式解释，因此，与协议结构字节对应的数据结构可以**毫无编解码开销**，因为按数据解释内存就相当于解码，按字节数组解释就相当于编码。*按字节数组解释*的模板定义如下：

```c++
template<class t>
union msg_union {
	uint8_t bytes[sizeof(t)];
	t       data;
};
```

那么，*按字节数组解释 CAN 包*的定义为：

```c++
using union_no_data   = msg_union<pack_no_data>;
using union_with_data = msg_union<pack_with_data>;
```

这样，CAN 包就能被直接定义和解读：

```c++
autolabor::can::union_no_data pack{}; // 默认初始化，按字节数组值初始化到 0
pack.data.type = 0x80; // 直接赋值，影响也提现到字节数组
std::cout << pack << std::endl; // 显示，`operator<<` 来自重载
```

返回值：

```shell
network:        0x0
data_field:     false
property:       0
node_type:      0x0
node_index:     0
msg_type:       0x80
crc_check:      false
can pack:       [ 00 00 00 80 00 00 ]
```

# 静态预编码

```c++
/**
 * CAN 包信息定义
 *
 * @tparam _data_t     使用的数据结构
 * @tparam _network    网络号
 * @tparam _property   优先级
 * @tparam _node_type  节点类型
 * @tparam _node_index 节点序号
 * @tparam _type       消息类型
 */
template<class _data_t,
	     uint8_t _network,
		 uint8_t _property,
		 uint8_t _node_type,
		 uint8_t _node_index,
		 uint8_t _type>
class info {
public:
	using data_t = _data_t;
	
	static_assert(std::is_same<_data_t, union_no_data>::value
	              || std::is_same<_data_t, union_with_data>::value,
	              "struct must be a can pack type");
	static_assert(_network <= autolabor::can::mask(2), "network in 2 bits");
	static_assert(_property <= autolabor::can::mask(3), "property in 3 bits");
	static_assert(_node_type <= autolabor::can::mask(6), "node type in 6 bits");
	static_assert(_node_index <= autolabor::can::mask(4), "node index in 4 bits");
			
	constexpr static auto network    = _network;
	constexpr static auto data_field = std::is_same<_data_t, union_with_data>::value;
	constexpr static auto property   = _property;
	constexpr static auto node_type  = _node_type;
	constexpr static auto node_index = _node_index;
	constexpr static auto type       = _type;
		
	constexpr static uint8_t bytes[]{
			static_cast<uint8_t>(network << 6u)
			| (data_field ? (1u << 5u) : 0u)
			| (property << 2u)
			| (node_type >> 4u),
			static_cast<uint8_t>(node_type << 4u) | node_index,
			type};
			
	inline static bool match(const data_t &msg) {
		const auto info = msg.data.info();
		return info.node_type() == node_type
		       && info.node_index() == node_index
		       && msg.data.type == type;
	}
};
```

> TODO

