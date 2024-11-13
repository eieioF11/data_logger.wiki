# How to use data_logger
## Install
### Installation with apt
Go to the following site to add a repository \
※Installation by rosdep is also possible by adding a repository. \

https://eieiof11.github.io/ppa/

Execute the following command to install
```bash
sudo apt install ros-$ROS_DISTRO-data-logger
```
### Build Manually
```bash
cd ros2_ws/src
git clone https://github.com/eieioF11/data_logger.git
cd ../
colcon build --symlink-install
```

## Start the data_logger node
### Topic
- Name : /data_logger/log
- Type : std_msgs::msg::String
- QoS : rclcpp::QoS(10).reliable()

### Parameters
- Name : log_dir
- Description : Absolute path of the directory where the log is saved.

### Example data_logger.launch.py

```python
import os
import sys
from glob import glob
from launch_ros.descriptions import ComposableNode
from launch_ros.actions import Node
from launch_ros.actions import ComposableNodeContainer
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration
from launch.actions import DeclareLaunchArgument
from launch.actions import IncludeLaunchDescription
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription


def generate_launch_description():
    share_dir = get_package_share_directory('data_logger')
    idx = share_dir.find("/install/data_logger/share/data_logger")
    ws_dir = share_dir[:idx]
    list = [
        Node(
            package='data_logger',
            executable='data_logger',
            namespace='',
            # output="screen",
            # arguments=['--ros-args', '--log-level', 'WARN'],
            parameters=[{"log_dir" : os.path.join(ws_dir,"data_log")}],
            respawn=True,
        )
    ]

    return LaunchDescription(list)
```

## How to use the log publishing library
If you want to use extention_node, please refer to the following URL. \
https://github.com/eieioF11/extension_node/wiki
### package.xml settings
Add the following to package.xml

```xml
  <depend>data_logger</depend>
```
### Include 

```c++
#include <data_logger_utils/log_publisher.hpp>
```
### Function
#### Declaration

```C++
data_logger::LogPublisher log;
```

#### Initialization
Set rclcpp::Node, filename, and column name.

```C++
log.set_node(rclcpp::Node);
log.set_name("file name");
log.init_data_logger({"column1", "column2", "column3"});
```

When setting the file name and column name at the same time.

```C++
log.set_node(rclcpp::Node);
log.init_data_logger("file name", {"column1", "column2", "column3"});
```

#### Value Set

```C++
T value;
log.set<T>("column1",value);
```

#### Publish log

```C++
log.publish();
```

#### Simple example
```C++
#pragma once
#include <iostream>
#include <data_logger_utils/log_publisher.hpp>

using namespace std::chrono_literals;
class ExampleNode : public rclcpp::Node
{
private:
        data_logger::LogPublisher log_;
public:
	ExampleNode(const rclcpp::NodeOptions &options) : ExampleNode("", options) {}
	ExampleNode(const std::string &name_space = "", const rclcpp::NodeOptions &options = rclcpp::NodeOptions()) : rclcpp::Node("example_node", name_space, options)
	{
		//Initialization of data_logger
		log.set_node(this);
		log.init_data_logger("file name", {"column1", "column2", "column3"});
		︙
		//data set
		log_.set("column1", value1);
		log_.set("column2", value2);
		log_.set("column3", value3);
		//log publish
		log_.publish();	
	}
};
```