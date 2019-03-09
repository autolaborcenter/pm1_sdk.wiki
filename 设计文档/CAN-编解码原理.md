# CAN 编解码原理

本节介绍机器人底盘与上位机通信使用的 `AutoCAN` 协议，以及 C++ 模板元加速编解码的原理。

*命名空间：`autolabor::can`*

## AutoCAN 协议

`AutoCAN` 协议实际上是 CAN 总线链路层协议在串行总线中的映射。在 `AutoCAN` 协议中定义了两种包：

|            | 包长度  | 对应 CAN 协议 |
| ---------- | ------- | ------------- |
| 无数据域包 | 6 字节  | 远程帧        |
| 有数据域包 | 14 字节 | 数据帧        |

两种包结构基本相同，唯一区别是是否包含一个 8 字节的数据域：

`| 头部（1）| 包信息（3）| 帧序号（1）| 数据域（0 或 8）| CRC 校验（1）`

其中，包信息的 3 个字节又分为：

`| 信息0 | 信息1 | 消息类型 |`

### 包数据结构

包数据结构直接对应于协议结构：

```c++
/** 无数据域 CAN 包 */
struct can_pack_no_data {
	uint8_t head;
	uint8_t info0;
	uint8_t info1;
	uint8_t type;
	uint8_t reserve;
	uint8_t crc;
	
	can_message_info info() const;
};
	
/** 有数据域 CAN 包 */
struct can_pack_with_data {
	uint8_t head;
	uint8_t info0;
	uint8_t info1;
	uint8_t type;
	uint8_t frame_id;
	uint8_t data[8];
	uint8_t crc;
		
	can_message_info info() const;
};
```



