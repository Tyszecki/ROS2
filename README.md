# Podstawowa wersja systemu ROS2.

TERMINAL 1 - W jednym oknie Talker wysyła liczby, a Listener je odbiera - (Topics + Launch):
ros2 launch my_robot_app my_launch.py

TERMINAL 2 - System zwraca sumę liczb - (Service + Własne wiadomości).
source install/setup.bash   xserwisx    ros2 service call /get_total_sum tutorial_interfaces/srv/GetSum {}

TERMINAL 2 - W terminalu pojawia się odliczanie 5, 4, 3, 2, 1 i informacja o sukcesie - (Actions):
ros2 action send_goal /countdown_action tutorial_interfaces/action/Countdown "{seconds: 5}" --feedback
