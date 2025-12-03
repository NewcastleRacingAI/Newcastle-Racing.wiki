# HOKUYO 2D LiDAR Setup

HOKUYO 2D LiDAR ROS2 driver node is required and needs to be built from source.

https://github.com/Hokuyo-aut/urg_node2

Build the package with the given instructions from the GitHub repo and use the docs from the github repo.

Unfortunately HOKUYO 2D LiDAR doesn’t have DHCP therefore we need to set it up manually.

Run `nmcli con show` then find the name of the wired connection.

Run `nmcli con mod "<name of the wired connection>" ipv4.method manual ipv4.addresses "192.168.0.79/24" ipv4.gateway "192.168.0.10" ipv4.dns "" ipv4.ignore-auto-dns yes` to set up manually and then the HOKUYO 2D LiDAR will be working.