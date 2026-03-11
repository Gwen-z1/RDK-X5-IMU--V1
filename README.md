# RDK-X5-IMU--V1
本仓库适用于X5 4.0.x之前的系统镜像版本，
TODO：4.0.x之后的版本需要修改代码中data_sync相关部分

BMI088 i2c配置
准备步骤
- 跳线帽连接
采用五个跳线帽将靠近I2C的两个针脚进行连接，如下图所示：
![alt text](image.png)
- root用户登录!!!root用户登录!!!root用户登录!!!
RDK X5系统版本3.4.x之前的相关配置
1. I2C设备配置：
  1. 输入以下指令检查I2C设备
i2cdetect -y -r 5
若输出如下则表示检测到设备：
![alt text](image-1.png)
若输出如下，则表示已经使用I2C设备，可直接跳至第二步：
![alt text](image-2.png)
  2. 开启IMU配置
    1. 输入：
srpi-config
    2. 选择3 Interface Options
![alt text](image-3.png)
    3. 选择 I6 IMU
![alt text](image-4.png)
    4. 选择I2C-Interface
![alt text](image-5.png)
    5. 回车后选择Finish，然后重启设备
2. 查看是否生成设备文件（input文件序号根据挂载顺序排列）
 ls /sys/devices/virtual/input/input1/
![alt text](image-6.png)
3. 编译可执行文件
  1. 将代码功能包放置在ros工作空间下
  2. 修改bmi088.yaml文件
```
name: "bmi088"
# i2c_bus serial number
i2c_bus: 5
# accelerometer range, unit 'g'
acc_range: 12
# gyroscope range, unit 'deg/s'
gyro_range: 1000
# accelerometer low pass filter bandwidth
acc_bandwidth: 40
# gyroscope low pass filter bandwidth
gyro_bandwidth: 40
# group_delay of imu,
# which means the latency of the motion of body to data ready, unit 'ms'
group_delay: 7
# imu_data_path from which we read imu data
#event文件序号根据挂载顺序排列
imu_data_path: "/dev/input/event3"
# imu_virtual_path from which we init imu
imu_virtual_path: "/sys/devices/virtual/input/input1/"
```

  注意：imu_data_path需要根据上一步生成的设备文件来定义
  3. 执行下列命令编译功能包
```
source /opt/tros/humble/setup.bash
pip install -U colcon-common-extensions

# cd到hobot_imu_sensor目录下
colcon build --packages-select imu_sensor
```

4. 启动launch脚本
ros2 launch imu_sensor imu_sensor.launch.py
![alt text](image-7.png)
5. 开启另一个终端echo /imu_data 确认消息是否发布正常
source /opt/tros/humble/setup.bash
ros2 topic echo /imu_data
![alt text](image-8.png)
6. 若无消息请测量sck引脚确保有高低电平变化信号



