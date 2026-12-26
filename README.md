# elegoo_src_ros2_interfaces

![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314e?logo=ros)
![Build](https://img.shields.io/badge/Build-colcon%20%7C%20ament__cmake-blue)
![License](https://img.shields.io/badge/License-MIT-green)

Custom ROS 2 messages for the ELEGOO Smart Robot Car stack ([`elegoo_src_ros2`](https://github.com/koh43/elegoo_src_ros2), [`elegoo_src_base`](https://github.com/koh43/elegoo_src_base)).

## Messages

| Message | Fields | Published by |
|---|---|---|
| `Ultrasonic` | `std_msgs/Header header`, `float64 data` — distance in meters | `pub_serial_raw` on `/arduino/serial/raw/ultrasonic` (only when an echo returns) |
| `Voltage` | `std_msgs/Header header`, `float64 data` — battery voltage | `pub_serial_raw` on `/arduino/serial/raw/voltage` |
| `LineTracker` | `std_msgs/Header header`, `float64 l`, `float64 m`, `float64 r` — left/middle/right line tracker readings | `pub_serial_raw` on `/arduino/serial/raw/linetracker` |

## Build

```bash
colcon build --packages-select elegoo_src_ros2_interfaces
source install/setup.bash
```

## Usage

```python
from elegoo_src_ros2_interfaces.msg import Ultrasonic, Voltage, LineTracker
```

## License

See [LICENSE](LICENSE).
