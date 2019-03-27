# 约定

* 命名空间

   `autolabor::pm1`

* 参数

  | 参数类型   | 单位  | 取值范围  | 正方向 |
  | :-------: | :---: | :------: | :----: |
  | *线速度*   | m/s   | 实数     | 前     |
  | *角速度*   | rad/s | 实数     | 逆时针 |
  | *轨迹路程* | m     | 非负实数 | -      |
  | *转向路程* | rad   | 非负实数 | -      |
  | *转弯半径* | m     | 实数     | 逆时针 |
  | *时间段*   | s     | 非负实数 | -      |

* 坐标系

  * 所有坐标系为右手性的平面直角坐标系；
  * 机器人启动时或里程计清零时，认为机器人坐标系和里程计坐标系重合；
  * 机器人坐标系正方向向机器人前方；

# 连接控制

- `std::vector<std::string> serial_ports()`

  - 描述：列出当前系统上所有串口的名字
  - 返回：串口名字列表

- `result<void> initialize(std::string port = "")`

  - 描述：初始化
  - 参数 `port`：串口名，若为空，选取任意一个可用的串口
  - 返回：指令执行的结果

- `result<void> shutdown()`

  - 描述：关闭
  - 返回：指令执行的结果

# 行为交互

## 阻塞控制

- 走简单几何路径

  - `result<void> go_straight(double speed, double distance)`

    - 描述：直走
    - 参数 `speed`：*线速度*
    - 参数 `distance`：*轨迹路程*
    - 返回：指令执行的结果

  - `result<void> go_straight_timing(double speed, double time)`

    - 描述：直走
    - 参数 `speed`：*线速度*
    - 参数 `time`：*时间段*
    - 返回：指令执行的结果

  - `result<void> go_arc(double speed, double r, double rad)`

    - 描述：走圆弧
    - 参数 `speed`：*线速度*
    - 参数 `r`：*转弯半径*
    - 参数 `rad`：*转向路程*
    - 返回：指令执行的结果

  - `result<void> go_arc_timing(double speed, double r, double time)`
    - 描述：走圆弧
    - 参数 `speed`：*线速度*
    - 参数 `r`：*转弯半径*
    - 参数 `time`：*时间段*
    - 返回：指令执行的结果

  - `result<void> turn_around(double speed, double rad)`
    - 描述：原地转
    - 参数 `speed`：*角速度*
    - 参数 `rad`：*转向路程*
    - 返回：指令执行的结果

  - `result<void> turn_around_timing(double speed, double time)`

    - 描述：原地转
    - 参数 `speed`：*角速度*
    - 参数 `time`：*时间段*
    - 返回：指令执行的结果

- 过程控制

  - `result<void> pause()`

    - 描述：暂停执行阻塞控制
    - 返回：指令执行的结果

  - `result<void> resume()`

    - 描述：恢复执行阻塞控制
    - 返回：指令执行的结果

  - `result<void> delay(double time)`

    - 描述：延时
    - 参数 `time`：*时间段*

## 状态交互

- `struct odometry { double x, y, yaw, vx, vy, w; }`

- result<odometry> `get_odometry()`
  - 描述：获取里程计值
  - 返回：里程计的计量值

- result<void> `reset_odometry()`
  - 描述：清除里程计累计值
  - 返回：指令执行的结果

- `result<void> drive(double v, double w)`

  - 描述：控制机器人运行
  - 参数 `v`：*线速度*
  - 参数 `w`：*角速度*
  - 返回：指令执行的结果

- `result<void> lock()`

  - 描述：锁定底盘
  - 返回：指令执行的结果

- `result<void> unlock()`

  - 描述：解锁底盘
  - 返回：指令执行的结果
  