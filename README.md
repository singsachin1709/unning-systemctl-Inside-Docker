# Running-systemctl-Inside-Docker
## 🛠️ Method 1: Running systemd Directly in the Container
You can run systemd as the init system within the container. This approach is suitable for testing or development environments.

Steps:

## 1.Create a Dockerfile:
```
FROM centos:7

# Install systemd and other necessary packages
RUN yum -y update && yum -y install systemd

# Set the default command to run systemd
CMD ["/usr/sbin/init"]
```
## 2.Build the Docker image:
```
docker build -t centos-systemd .
```
## 3.Run the container with necessary mounts:
```
docker run -d --privileged \
  -v /sys/fs/cgroup:/sys/fs/cgroup:ro \
  -v /run/systemd/system:/run/systemd/system \
  -v /var/run/dbus/system_bus_socket:/var/run/dbus/system_bus_socket \
  centos-systemd
```

This command mounts the necessary volumes and runs the container in privileged mode to allow ```systemd``` to function properly .
