---
title: Getting Started
sidebar_label: Getting Started
sidebar_position: 1
---

# Getting Started with ZaraOS app development

This guide will very quickly show you how build a Hello World ROS app and deploy it onto
ZaraOS. This is a good way to quickly learn the entire app development process, from
initialization to deployment. At the end, we give recommended things to read/learn next.

## Quickstart

Prerequisites:
- Have ROS and the `ros2` CLI installed (tip: use the [nix flake in the Core repository](https://github.com/KoalbyMQP/Core/blob/main/flake.nix))
- Have the `colcon` CLI installed
- Have Docker and the `docker` CLI installed

*Note that some steps are different depending on if you use Python or C++.*

### Step 1: Create a ROS package

The first step to creating an app is to **initialize a ROS package**. This can be done by
running the following command from your ROS workspace source folder (replace text in
`<angle_brackets>` with actual values).

#### Python-based

```sh
ros2 pkg create <package_name> \
    --build-type ament_python \
    --maintainer-email "<email>" \
    --maintainer-name "<name>" \
    --description "<description" \
    --license <license>
```

This will create a new directory `package_name` with the following contents.

```
package_name/
|-- package_name/
|   |-- __init__.py
|-- resource/
|   |-- package_name
|-- test/
|-- LICENSE
|-- package.xml
|-- setup.py
|-- setup.cfg
```

#### C++ based

```sh
ros2 pkg create <package_name> \
    --build-type ament_cmake \
    --maintainer-email "<email>" \
    --maintainer-name "<name>" \
    --description "<description" \
    --dependencies rclcpp \
    --license <license>
```

This will create a new directory `package_name` with the following contents.

```
package_name/
|-- include/package_name/
|-- src/
|-- LICENSE
|-- package.xml
|-- CMakeLists.txt
```

### Step 2: Create a ROS node

The next step is to **create a ROS node** and add an entry point for the ROS package. Our
example is intentionally minimal, we just want to create a program that prints something
as quick as possible. You should consult ROS2 documentation for a more in-depth guide on
developing ROS nodes (see next steps below).

#### Python-based

Create `package_name/package_name/hello_world_node.py` with the following contents:

```python
# hello_world_node.py
import rclpy
from rclpy.node import Node


class HelloWorldNode(Node):
    def __init__(self):
        super().__init__("hello_world")
        self.get_logger().info("Hello, World!")


def main(args=None):
    rclpy.init(args=args)
    node = HelloWorldNode()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

Then, in `setup.py`, add an entry point for the main function:

```py
# setup.py
setup(
    # ... (existing things)
    entry_points={
        'console_scripts': [
            # Add the following:
            'hello_world = package_name.hello_world_node:main'
        ],
    },
)
```

#### C++ based

Create `package_name/src/hello_world_node.cpp` with the following contents:

```cpp
// hello_world_node.cpp
#include <memory>
#include "rclcpp/rclcpp.hpp"

class HelloWorldNode : public rclcpp::Node {
public:
  HelloWorldNode() : Node("hello_node") {
    RCLCPP_INFO(this->get_logger(), "Hello, World!");
  }
};

int main(int argc, char * argv[]) {
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<HelloWorldNode>());
  rclcpp::shutdown();
  return 0;
}
```

Then, in `CMakeLists.txt`, add the following after the "find dependencies" section to
create the executable for the program:

```cmake
# CMakeLists.txt
add_executable(hello_world src/hello_world_node.cpp)
ament_target_dependencies(hello_world rclcpp)

install(TARGETS
  hello_world
  DESTINATION lib/${PROJECT_NAME}
)
```

### Step 3: Create ZaraOS manifest

Create a `zaraos.json` file in the root of your app directory with the following contents:

```json
{
  "name": "package_name",
  "essential": false,
  "autostart": false,
  "depends": [],
  "env": {
    "ROS_DOMAIN_ID": "42",
    "RMW_IMPLEMENTATION": "rmw_cyclonedds_cpp"
  }
}
```

### Step 4: Write a Dockerfile

The next step is to **write a Dockerfile for your app**. This will be used to build your
ROS package into a containerized application that can run on ZaraOS.

```dockerfile
FROM ros:jazzy

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    python3-pip \
    ros-jazzy-rmw-cyclonedds-cpp && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /ros_ws
COPY pkgs/package_name /ros_ws/src/package_name

RUN /bin/bash -c 'source /opt/ros/jazzy/setup.bash && \
    if [ ! -f /etc/ros/rosdep/sources.list.d/20-default.list ]; then rosdep init; fi && \
    rosdep update && \
    apt-get update && \
    rosdep install --from-paths src --ignore-src -r -y && \
    rm -rf /var/lib/apt/lists/* && \
    colcon build --packages-up-to package_name && \
    rm -rf build log'

COPY pkgs/package_name/zaraos.json /etc/zaraos/package.json

ENV ROS_DOMAIN_ID=42
ENV RMW_IMPLEMENTATION=rmw_cyclonedds_cpp

ENTRYPOINT ["/bin/bash", "-c", \
    "source /opt/ros/jazzy/setup.bash && \
     source /ros_ws/install/setup.bash && \
     exec ros2 run package_name hello_world"]
```

Build your Dockerfile by running the following command from the **root of your ROS 
workspace** (the parent of the source folder):

```sh
docker build \
    --platform linux/arm64 \
    -t package-name:dev \
    -f src/package_name/Dockerfile .
```
*Note: you have to build for `linux/arm64` because that is the architecture of the
Raspberry Pi 5*.

Test your container locally by running:

```sh
docker run --rm -it --platform linux/arm64 package-name:dev 
```

### Step 5: Deploy to ZaraOS

#todo
- Sideloading
- Publishing to GHCR
- 

## Next steps

If you have never used ROS before, start with the 
[official guide](https://docs.ros.org/en/jazzy/First-Steps.html).
In particular, the following pages are good resources:
1. [Configuring environment](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html)
2. [Understanding nodes](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html),
   [Understanding topics](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html),
   and [Understanding services](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html)
3. Everything in [Client libraries](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries.html) up to "Writing a simple service and client"

If you have never written a Dockerfile before, check out the 
[official guide](https://docs.docker.com/learn/content/write-your-first-dockerfile/).
Also check out the [Dockerfile reference](https://docs.docker.com/reference/dockerfile/).

Once you are comfortable with ROS and Docker, you can check out the following guides for
app development on ZaraOS:
- #todo

