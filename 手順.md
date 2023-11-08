# 環境構築手順（大会用Thinkpadを想定）
```
cd /home
sudo ln -s ubuntu autoware
cd /home/autoware
git clone https://github.com/bushio/aichallenge2023-integration-final.git
ln -s aichallenge2023-integration-final autoware

/home/autoware
wget https://github.com/seigot/tools/releases/download/20231103/vi_ws.tgz
tar zxvf vi_ws.tgz

source /opt/ros/humble/setup.bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI=file:///opt/autoware/cyclonedds/cyclonedds.xml
export PATH="/usr/local/cuda/bin:$PATH"
export LD_LIBRARY_PATH="/usr/local/cuda/lib64:$LD_LIBRARY_PATH"
source /home/autoware/autoware/install/setup.bash
source /home/autoware/vi_ws/install/setup.bash
```

# ビルド手順
```
rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

# planning-simulation(psim) の実行手順
1. ターミナルを起動し下記を実行
```
source install/setup.bash
cd ~/aichallenge2023-integration-final/scripts/
./launch_psim.sh
```
2. rviz上で初期位置とゴール位置を指定(自動でinitialize している場合は不要）
3. 2つ目のターミナルを起動し下記を実行
```
cd ~/aichallenge2023-integration-final/scripts/
./set_obstacles.sh
```
4. rviz の "AUTO" を押す
