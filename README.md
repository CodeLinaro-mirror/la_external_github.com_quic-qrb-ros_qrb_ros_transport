# QRB ROS Transport

[qrb_ros_transport](https://github.com/qualcomm-qrb-ros/qrb_ros_transport) is a zero-copy ROS 2 message transport library for Qualcomm robotics platforms. It provides:

* Zero-copy intra-process communication based on [REP 2007](https://ros.org/reps/rep-2007.html), eliminating unnecessary data copies between ROS nodes.
* Type adapters for common sensor message types, backed by DMA buffers from [lib_mem_dmabuf](https://github.com/qualcomm-qrb-ros/lib_mem_dmabuf).
* Seamless conversion between custom transport types and standard ROS interfaces.

## 🔎 Table of contents
  * [Supported types](#-supported-types)
  * [Supported targets](#-supported-targets)
  * [Usage](#-usage)
  * [Build from source](#-build-from-source)
  * [License](#-license)

## 📦 Supported types

The following table lists the currently supported types:

| QRB ROS Transport Type | ROS Interface |
| ---------------------- | ------------- |
| [qrb_ros::transport::type::Image](./qrb_ros_transport_image_type/include/qrb_ros_transport_image_type/image.hpp) | [sensor_msgs::msg::Image](https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/Image.msg) |
| [qrb_ros::transport::type::PointCloud2](./qrb_ros_transport_point_cloud2_type/include/qrb_ros_transport_point_cloud2_type/point_cloud2.hpp) | [sensor_msgs::msg::PointCloud2](https://github.com/ros2/common_interfaces/blob/rolling/sensor_msgs/msg/PointCloud2.msg) |

## 🎯 Supported targets

- Qualcomm Dragonwing™ RB3 Gen2
- Qualcomm Dragonwing™ IQ-9075 EVK

---

## 🚀 Usage

This section shows how to use `qrb_ros_transport` in your projects, using `qrb_ros::transport::type::Image` as an example.

Add the dependencies in your `package.xml`:

```xml
<depend>qrb_ros_transport_image_type</depend>
```

Configure dependencies in your `CMakeLists.txt`:

```cmake
find_package(ament_cmake_auto REQUIRED)
ament_auto_find_build_dependencies()
```

Use the adapted type in your ROS node:

```c++
#include "qrb_ros_transport_image_type/image.hpp"

// Create message
auto msg = std::make_unique<qrb_ros::transport::type::Image>();
msg->header = std_msgs::msg::Header();
msg->width = width;
msg->height = height;
msg->encoding = "nv12";

// Allocate dmabuf for image data
auto dmabuf = lib_mem_dmabuf::DmaBuffer::alloc(size, "/dev/dma_heap/system");
// ... write image data to dmabuf
msg->dmabuf = dmabuf;

// Publish message (zero-copy intra-process)
pub->publish(std::move(msg));
```

---

## 👨‍💻 Build from source

Source is located at `sources/quic-qrb-ros/qrb_ros_transport/` in the workspace.

```bash
cd build-utils/ubuntu/
python3 build.py --gen-debians --package ros-jazzy-qrb-ros-transport-image-type
python3 build.py --gen-debians --package ros-jazzy-qrb-ros-transport-point-cloud2-type
```

Built `.deb` files are output to:

```
<workspace>/debian_packages/oss/ros-jazzy-qrb-ros-transport-image-type/
<workspace>/debian_packages/oss/ros-jazzy-qrb-ros-transport-point-cloud2-type/
```

### Build dependencies

| Package | Source |
| ------- | ------ |
| lib_mem_dmabuf | [github.com/qualcomm-qrb-ros/lib_mem_dmabuf](https://github.com/qualcomm-qrb-ros/lib_mem_dmabuf) |

## 📜 License

Project is licensed under the [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause.html) License.
