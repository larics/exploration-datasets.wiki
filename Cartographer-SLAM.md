sudo apt-get install -y  clang  git google-mock libboost-all-dev libcairo2-dev libcurl4-openssl-dev libeigen3-dev libgflags-dev libgoogle-glog-dev liblua5.2-dev libsuitesparse-dev libceres-dev 

 

cd  catkin_ws/src 

git clone https://github.com/larics/cartographer.git 

cd cartographer 

git checkout erl 

cd .. 

git clone https://github.com/larics/cartographer_ros.git 

cd cartographer_ros 

git checkout erl 

 

catkin build cartographer_rviz (time se buildaju cartographer, cartographer_ros, carographer_ros_msgs)