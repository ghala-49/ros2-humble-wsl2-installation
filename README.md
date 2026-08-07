# ROS2 Humble Installation on WSL2 (Ubuntu 22.04)

This repository provides a clean and minimal guide for installing ROS2 Humble on Ubuntu 22.04 inside WSL2. All commands are tested and verified to work without errors.

## 1. System Requirements
- Windows 10/11
- WSL2 enabled
- Ubuntu-22.04 installed
- Stable internet connection

## 2. Update & Upgrade
sudo apt update && sudo apt upgrade -y

## 3. Install Required Tools
sudo apt install software-properties-common curl -y

## 4. Enable Universe Repository
sudo add-apt-repository universe -y

## 5. Add ROS2 Key
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg

## 6. Add ROS2 Repository
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
http://packages.ros.org/ros2/ubuntu jammy main" | \
sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

## 7. Update Package List
sudo apt update

## 8. Install ROS2 Humble Desktop
sudo apt install ros-humble-desktop -y

## 9. Auto‑Source ROS2
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc

## 10. Verification
# Check ROS2 CLI
ros2

# Check ROS2 distro
echo $ROS_DISTRO
# Expected output:
# humble

## 11. Notes
# Make sure you are inside your home directory before running commands:
cd ~
pwd

# All commands must be executed inside Ubuntu‑22.04 (WSL2).

## 12. Screenshots

### ROS2 Installation Output
![ROS2 Installation Output](ros2-installation-output.png)

### ROS2 Humble Verification
![ROS2 Humble Verification](ros2-humble-verification.png)

## 13. Common Issues Encountered

# 1) ros2: command not found
# Cause: ROS2 environment was not sourced in ~/.bashrc
# Fix:
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc

# 2) Very slow installation process
# Cause: ROS2 repositories can be slow depending on network conditions
# Fix: Re-run the command or ensure a stable/fast internet connection

# 3) ros2 --version shows usage instead of version
# Cause: ROS2 does not support the --version flag
# Fix:
echo $ROS_DISTRO
