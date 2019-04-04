# 目录

* [API 约定](API-约定)
* [`autolabor::pm1::result`](result)
* [`autolabor::pm1::result::operator bool`](result_operator_bool)
* 连接控制
  * [`autolabor::pm1::serial_ports`](serial_ports)
  * [`autolabor::pm1::initialize`](initialize)
  * [`autolabor::pm1::shutdown`](shutdown)
* 动作控制
  * [`autolabor::pm1::go_straight`](go_straight)
  * [`autolabor::pm1::go_straight_timing`](go_straight_timing)
  * [`autolabor::pm1::go_arc`](go_arc)
  * [`autolabor::pm1::go_arc_timing`](go_arc_timing)
  * [`autolabor::pm1::turn_around`](turn_around)
  * [`autolabor::pm1::turn_around_timing`](turn_around_timing)
  * [`autolabor::pm1::pause`](pause)
  * [`autolabor::pm1::resume`](resume)
* 指令控制
  * [`autolabor::pm1::odometry `](struct-odometry)
  * [`autolabor::pm1::drive`](drive)
  * [`autolabor::pm1::get_odometry`](get_odometry)
  * [`autolabor::pm1::reset_odometry`](reset_odometry)
  * [`autolabor::pm1::lock`](lock)
  * [`autolabor::pm1::unlock`](unlock)
* 其他
  * [`autolabor::pm1::delay`](delay)