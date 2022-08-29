# What is this?
This is a teleop starter project to get new and returning members familiar with the new ecosystem that we will be using to both run the GUI and publish/subscrive to topics in our new ROS ecosystem.
# What will the project involve?
This project will involve the creation of a drive control test bench, in which you will create an override for the joystick that we use to control the rover, display the input joystick values on the GUI, send these joystick values to a backend node where they will be mathematically converted to drivetrain values, then display these drivetrain values back on the GUI.
# How do I get started?
Similar to the main mrover repository, this project is set up to be built with catkin. First you will need to make a folder for your workspace and clone the starter code.
```bash
mkdir -p ~/teleop_training_catkin_ws/src
cd ~/teleop_training_catkin_ws/src
git clone https://github.com/umrover/mrover-ros.git mrover
```

Next you need to initialize your catkin workspace:
```bash
cd ~/teleop_training_catkin_ws
source /opt/ros/noetic/setup.bash
catkin init
```
Then source your ROS setup files:
```bash
source /opt/ros/noetic/setup.bash
source /teleop_training_catkin_ws/devel/setup.bash
```
Then install dependencies and build with catkin
```bash
sudo rosdep init
rosdep update
rosdep install --from-paths ~/teleop_training_catkin_ws/src/ --ignore-src -y --rosdistro=noetic
cd ~/teleop_training_catkin_ws
catkin build
source /teleop_training_catkin_ws/devel/setup.bash
```
Then you'll need to install yarn and install your node packages using it
```bash
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt update && sudo apt install yarn
cd src/teleop_training/
yarn install
```
Finally you can launch the gui with
```bash
roslaunch teleop_training teleop.launch
```

You can begin the actual coding tutorial here
