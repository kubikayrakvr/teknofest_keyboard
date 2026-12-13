# teknofest_keyboard

Keyboard remote control for a Teknofest autonomous vehicle. It reads single key presses in a terminal and turns them into the control signals the vehicle's ROS topics expect, so the car can be driven by hand during testing.

**ROS 1 (catkin)**, C++, Linux.

## Packages
| Package | What it does |
|---|---|
| `src/tek_keyboard/` | The keyboard node. `terminal_reader.cpp` reads keys and publishes simple `Int8` signals; `publisher.cpp` combines them and publishes the vehicle messages at 10 Hz to the `/beemobs/...` topics |
| `src/smart_can_msgs/` | Message definitions for the vehicle's CAN interface (steering, brake pedal, handbrake, motor driver, speed, sensors, ...) |
| `src/ignition_old/` | An earlier version of the same node, kept for reference |

## Controls
| Key | Action |
|---|---|
| `i` / `o` | Ignition on / off |
| `b` / `n` / `m` | Forward / neutral / reverse gear |
| `1`–`5` (`0`) | Select set value |
| `w` / `s` | Throttle / brake pedal |
| `a` / `d` | Steer left / right |
| `l` | Throttle lock |
| `t` | Brake switch |
| `q` | Quit |

## Build and run
```bash
cd ~/catkin_ws/src
git clone https://github.com/kubikayrakvr/teknofest_keyboard.git
cd ~/catkin_ws && catkin_make
source devel/setup.bash
roscore &                   # if it isn't already running
rosrun tek_telemetry tel    # then use the keys above in this terminal
```
Check the executable name in `src/tek_keyboard/CMakeLists.txt` if `rosrun` can't find it.
