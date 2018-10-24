Welcome to the px4_simulation_stack wiki!

px4_simulation_stack

PX4 SITLガゼボシミュレーションのためのパッケージ。

## Docker

### Build Image

```
cd ~/catkin_ws/src/px4_simulation_stack/docker
docker build -t uenota/px4sim:1.0 .
```
  参考：[Dockerfile](https://github.com/kaiyuryozin/px4_simulation_stack/blob/master/docker/Dockerfile)

### Run Container

**コンテナを実行する**
[http://wiki.ros.org/docker/Tutorials/GUI](http://wiki.ros.org/docker/Tutorials/GUI)を参照してください。
はじめにPX4ファイルを構築する。
```
make posix_sitl_defalut gazebo
```

## Without Docker

### PX4 Installation

See [https://dev.px4.io/en/setup/dev_env_linux_ubuntu.html](https://dev.px4.io/en/setup/dev_env_linux_ubuntu.html).  

`.bashrc`と`.profile`に設定を書き込むと便利です。
Firmwareディレクトリに
```
echo "source $(pwd)/Tools/setup_gazebo.bash $(pwd) $(pwd)/build/posix_sitl_default" >> ~/.bashrc
echo "export ROS_PACKAGE_PATH=\$ROS_PACKAGE_PATH:$(pwd)" >> ~/.bashrc
echo "export ROS_PACKAGE_PATH=\$ROS_PACKAGE_PATH:$(pwd)/Tools/sitl_gazebo" >> ~/.bashrc
echo "export GAZEBO_PLUGIN_PATH=\$GAZEBO_PLUGIN_PATH:$(pwd)/build/posix_sitl_default/build_gazebo" >> ~/.bashrc
```

### Setting Up PX4 SITL

See [https://dev.px4.io/en/simulation/ros_interface.html](https://dev.px4.io/en/simulation/ros_interface.html).

### Exporting Gazebo Model Path

In px4_simulation_stack directory,

px4_simulation_stackディレクトリで、  
```
echo "export GAZEBO_MODEL_PATH=\$GAZEBO_MODEL_PATH:$(pwd)/Tools/sitl_gazebo/models" >> ~/.bashrc
```
これらの設定を.bashrcと.profileに書き込む場合は、初めてソースを忘れることはありません。  

## Run Gazebo Remotely
### Export Environment Variables

サーバーマシンで、
```
export ROS_MASTER_URI=http://server_ip:11311
export ROS_IP=host_ip_server
```
クライアントマシンで、
```
export ROS_MASTER_URI=http://server_ip:11311
export ROS_IP=host_ip_client
export GAZEBO_MASTER_URI=http://server_ip:11345
```
実行することによって各マシンのhost_ipを確認することができます
```
hostname -I
```

### Run Launch Files
**Gazebo**

Gazeboだけを実行する場合は、サーバーマシンで次のコマンドを実行します。
```
roslaunch px4_simulation_stack gzserver.launch
```
クライアントマシンで、
```
roslaunch px4_simulation_stack gzclient.launch
```

**Gazebo and PX4 SITL**

GazeboとPX4 SITLを実行する場合は、サーバーマシンで次のコマンドを実行します。
```
roslaunch px4_simulation_stack posix_sitl_remote_server.launch
```
クライアントマシンで、
```
roslaunch px4_simulation_stack gzclient.launch
```

## Launch Files

### hexa_urdf_sitl.launch

`hexa_urdf_sitl.launch`を起動するには、ガゼボモデルデータベースのガゼボモデルを`GAZEBO_MODEL_PATH`に配置する必要があります。 ガゼボモデルデータベースのガゼボモデルは、[https：//bitbucket.org/osrf/gazebo_models/overview](https://bitbucket.org/osrf/gazebo_models/overview)からダウンロードできます。

[この起動ファイル](http://answers.gazebosim.org/question/18014/gazebo-7-ambulance-model-and-other-invalid-mesh-filename-extension-crash/)には、Gazebo 7.4.0以降が必要です。 ここでは、OSRFリポジトリからのGazeboのインストールについて説明します。 ROS Kineticは、[このページ](http://gazebosim.org/tutorials?tut=ros_wrapper_versions)のGazebo 7.xシリーズで使用する必要があります。