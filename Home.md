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






## Run Gazebo Remotely
### Export Environment Variables
### Run Launch Files
**Gazebo**
**Gazebo and PX4 SITL**

## Launch Files

### hexa_urdf_sitl.launch

`hexa_urdf_sitl.launch`を起動するには、ガゼボモデルデータベースのガゼボモデルを`GAZEBO_MODEL_PATH`に配置する必要があります。 ガゼボモデルデータベースのガゼボモデルは、[https：//bitbucket.org/osrf/gazebo_models/overview](https://bitbucket.org/osrf/gazebo_models/overview)からダウンロードできます。

[この起動ファイル](http://answers.gazebosim.org/question/18014/gazebo-7-ambulance-model-and-other-invalid-mesh-filename-extension-crash/)には、Gazebo 7.4.0以降が必要です。 ここでは、OSRFリポジトリからのGazeboのインストールについて説明します。 ROS Kineticは、[このページ](http://gazebosim.org/tutorials?tut=ros_wrapper_versions)のGazebo 7.xシリーズで使用する必要があります。