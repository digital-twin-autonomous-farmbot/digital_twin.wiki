# Enabling Communication Between Dockerized ROS 2 Nodes Across Multiple Devices via Tailscale VPN

The primary goal of today was to establish seamless, real-time communication between two ROS 2 (Robot Operating System 2) containers running on two separate physical devices—a Raspberry Pi 5 and a laptop—using Docker. The aim was to allow ROS 2 nodes (`talker` and `listener`) in different containers, on different machines, to discover each other and exchange messages reliably.

The primary attempt to connect the two containers was to define the `ROS_DOMAIN_ID` and `ROS_IP` in both containers. This is how communication is usually configured when two devices with ROS 2 in the same network want to connect. This attempt did not work. The devices could be pinged from the containers, but the containers themselves could not reach each other.

To support communication over potentially dynamic and non-local networks, **Tailscale VPN** was introduced as a virtual private network overlay. Tailscale was chosen to:

* Create a private, secure, and multicast-capable network between devices,
* Bypass firewall and NAT-related issues, and
* Provide stable IP addressing (via 100.x.x.x Tailscale IPs) needed for ROS 2's `ROS_STATIC_PEERS` configuration.

This allowed the devices to behave as though they were on the same local network, regardless of physical location.

---

## Initial Setup and Challenges

The initial test environment included:

- A Raspberry Pi 5 running Raspberry Pi OS (Linux)
- A Windows 11 laptop running ROS 2 inside Docker Desktop

Both systems had Docker installed, and ROS 2 containers were started with the intent to use `--network host` for full host network access. Environment variables were configured to support DDS-based ROS 2 discovery:

```bash
export ROS_DOMAIN_ID=42
export ROS_AUTOMATIC_DISCOVERY_RANGE=off
export ROS_STATIC_PEERS=<peer-IP>
```

### Problem Encountered

Although both containers could successfully ping each other’s host machines (indicating basic IP connectivity), ROS 2 nodes failed to communicate. The root issue was that Docker Desktop on Windows does not support true host networking, and blocks UDP multicast, which is required for ROS 2’s DDS-based discovery.

---

### Transition to Ubuntu-Based Laptop

To address the limitations posed by Docker Desktop on Windows, the setup was migrated to a laptop running Ubuntu natively. Initially, Docker Desktop for Linux was installed. However, the same networking limitations persisted—Docker Desktop used an internal virtual machine for container isolation, preventing the containers from accessing host interfaces such as `tailscale0`.

This again prevented proper DDS discovery and ROS 2 message exchange between containers.

### Diagnosis and Docker Desktop Limitations

Detailed examination revealed that Docker Desktop on Linux behaves similarly to its Windows/macOS counterparts:

* It abstracts container networking via an internal VM, and

* Does not support true --network host access.

Consequently, the containers could not utilize Tailscale’s virtual network interface (tailscale0), nor could they reliably send or receive multicast messages required by ROS 2.

This led to the decision to uninstall Docker Desktop and switch to the native Docker Engine, installed directly through Ubuntu’s package management system.

## Final Setup and Solution

Following the removal of Docker Desktop and the installation of native Docker Engine (following [Docker’s official Ubuntu guide](https://docs.docker.com/engine/install/ubuntu/)), the containers were launched using:

```docker run -it --rm --network host ros:jazz```

With this configuration, the containers successfully:

* Accessed the hosts full networking stack,

* Detected and used the tailscale0 interface,

* Participated in multicast and peer-to-peer DDS discovery.

Each host had Tailscale installed and authenticated with the same account. The containers were configured with the appropriate ROS 2 networking environment variables:

```bash
export ROS_DOMAIN_ID=42
export ROS_AUTOMATIC_DISCOVERY_RANGE=off
export ROS_STATIC_PEERS=<other host’s Tailscale IP>
```

Tests using `ros2 run demo_nodes_cpp talker` and `listener` confirmed working inter-container communication between the Raspberry Pi and the Ubuntu laptop.

### Additional Testing

Additionally, the laptop was connected to a different network than the Raspberry Pi, to test whether the nodes in the containers would still be able to communicate with each other. The attempt was successful. Communication between the nodes was maintained via the Tailscale VPN.

---

### Next Steps

* Create a docker-compose.yml file with the minibot_image and a Tailscale image (for both server and Raspberry Pi).

* Run the Compose file on the server and Raspberry Pi.

* Verify whether the two containers can communicate with each other.
