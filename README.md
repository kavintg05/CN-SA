# Ring Topology with 8 End Devices

## Abstract
Ring topology is a type of computer network in which each device is connected to exactly two neighboring devices, forming a circular communication path. Data travels sequentially from one device to another until it reaches the destination. This topology provides equal access to all devices and minimizes data collisions. In this experiment, 8 end devices were connected using Cisco Packet Tracer with Cisco 2950-24 switches arranged in a ring structure. ICMP ping tests were performed to verify successful communication between devices. The simulation confirmed successful packet transmission with 0% packet loss, proving the reliability and efficiency of ring topology.

---

# 1. Introduction

A Ring Topology is a network configuration where every device is connected to two neighboring devices to form a circular path. Data moves through the network in one direction or both directions depending on the type of ring topology used.

Ring topology is widely used in networking environments because it provides:
- Predictable performance
- Collision-free communication
- Equal network access
- Easy fault detection

The main concept behind ring topology is that packets travel node by node through the ring until they reach the intended destination.

In this experiment:
- 8 PCs were connected
- Cisco switches formed the ring backbone
- ICMP ping was used to test connectivity
- Cisco Packet Tracer was used for simulation

---

# 2. Objectives

The objectives of this experiment are:

- To understand the working principle of ring topology
- To design a ring topology network using Cisco Packet Tracer
- To configure end devices with IP addresses
- To establish communication between devices
- To test network connectivity using ICMP ping
- To analyze packet movement through the ring structure

---

# 3. Concept of Ring Topology

In ring topology:
- Each device connects to exactly two neighboring devices
- Data travels around the ring
- The last device reconnects to the first device
- Communication occurs sequentially

## Types of Ring Topology

### Single Ring
- Data travels in only one direction
- Simple implementation
- Low cost

### Dual Ring
- Data flows in both directions
- Provides redundancy
- Better fault tolerance

### Token Ring
- Uses token passing mechanism
- Only the device with token can transmit data
- Prevents collisions

This experiment uses a **Single Ring Topology**.

---

# 4. Components Required

| Component | Quantity | Purpose |
|---|---|---|
| PCs | 8 | End devices |
| Cisco 2950-24 Switches | 8 | Ring backbone |
| Ethernet Cables | 16+ | Device connections |
| IP Addresses | 8 | Network communication |
| Cisco Packet Tracer | 1 | Simulation software |

---

# 5. Network Design

## Ring Structure

```text
Switch0 → Switch1 → Switch9 → Switch7 → Switch6
→ Switch5 → Switch8 → Switch2 → Switch0
```

## PC Connections

```text
PC0 → Switch0
PC7 → Switch1
PC8 → Switch9
PC5 → Switch6
PC4 → Switch6
PC3 → Switch5
PC9 → Switch8
PC1 → Switch2
```

## Data Direction

- Clockwise
- Unidirectional transmission

---

# 6. IP Address Configuration

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC3 | 192.168.1.3 | 255.255.255.0 |
| PC4 | 192.168.1.4 | 255.255.255.0 |
| PC5 | 192.168.1.5 | 255.255.255.0 |
| PC7 | 192.168.1.6 | 255.255.255.0 |
| PC8 | 192.168.1.7 | 255.255.255.0 |
| PC9 | 192.168.1.8 | 255.255.255.0 |

---

# 7. Procedure

## Step 1
Open Cisco Packet Tracer software.

## Step 2
Place:
- 8 PCs
- 8 Cisco 2950-24 switches

## Step 3
Connect each PC to its corresponding switch using copper straight-through cable.

## Step 4
Connect switches in circular ring format.

## Step 5
Assign unique IP addresses to all PCs.

## Step 6
Switch to Simulation Mode.

## Step 7
Use Add Simple PDU tool.

## Step 8
Send ICMP packet from PC7 to PC5.

## Step 9
Observe packet movement through the ring.

## Step 10
Verify successful communication.

---

# 8. Working Principle

The working process of ring topology is explained below:

1. Each PC connects to a switch
2. Switches are connected in circular form
3. Source PC sends packet
4. Packet enters source switch
5. Switch forwards packet to next switch
6. Data travels around the ring
7. Destination switch receives packet
8. Packet delivered to target PC

---

# 9. Simulation Analysis

## Simulation Screenshot 1 – Packet Initiated
<img width="1456" height="820" alt="image" src="https://github.com/user-attachments/assets/e3fafbc2-fe7e-43bc-9625-0cc31efd5250" />

- Packet starts from PC7
- Enters Switch1
- Time = 0.008 seconds

### Packet Path
```text
PC7 → Switch1
```

---

## Simulation Screenshot 2 – Packet at Switch1
<img width="1456" height="817" alt="image" src="https://github.com/user-attachments/assets/35960dcc-4e4a-43e8-9be2-8c9a12dc1400" />

- Packet forwarded successfully
- Ring transmission confirmed
- Time = 0.010 seconds

### Packet Path
```text
PC7 → Switch1 → Switch9
```

---

## Simulation Screenshot 3 – Packet Through Switch9 and Switch7
<img width="1456" height="818" alt="image" src="https://github.com/user-attachments/assets/9498a544-4a87-4dd9-bcfa-68e137662d61" />

- Sequential forwarding observed
- Correct ring operation verified

### Packet Path
```text
PC7 → Switch1 → Switch9 → Switch7
```

---

## Simulation Screenshot 4 – Packet Successfully Delivered
<img width="1456" height="819" alt="image" src="https://github.com/user-attachments/assets/88cbb046-a666-4153-9685-3d1a3bcf7d5a" />

- Packet reaches PC5
- Status = Successful
- Packet Loss = 0%

### Final Path
```text
PC7 → Switch1 → Switch9 → Switch7 → Switch6 → PC5
```

---

# 10. Results

| Parameter | Result |
|---|---|
| Source Device | PC7 |
| Destination Device | PC5 |
| Protocol Used | ICMP |
| Packet Loss | 0% |
| Status | Successful |
| Total Simulation Time | 0.016 seconds |

---

# 11. Advantages of Ring Topology

- Equal access for all devices
- No data collisions
- Predictable performance
- Organized communication
- Easy fault detection
- Better than bus topology in traffic handling

---

# 12. Disadvantages of Ring Topology

- Failure in one cable affects entire network
- Difficult to reconfigure
- Network expansion is difficult
- Data passes through many devices
- Troubleshooting may be complex in large rings

---

# 13. Real-Time Applications

## Industrial Automation
Used in factories for machine communication.

## SCADA Systems
Used for monitoring industrial equipment.

## Token Ring LANs
Used in local area networking.

## FDDI Networks
Fiber-based dual-ring communication systems.

## Metropolitan Area Networks
Used for city-wide networking.

---

# 14. Comparison with Other Topologies

| Feature | Star | Bus | Ring |
|---|---|---|---|
| Reliability | Medium | Low | Medium |
| Cost | Medium | Low | Medium |
| Scalability | High | Low | Low |
| Collision | None | Possible | None |
| Complexity | Low | Low | Medium |
| Fault Tolerance | High | Low | Medium |

---

# 15. Applications of Ring Topology

- Campus backbone networks
- Fiber optic communication
- Banking networks
- Manufacturing industries
- Real-time monitoring systems

---

# 16. Conclusion

The ring topology network with 8 end devices was successfully designed and simulated using Cisco Packet Tracer. All devices were assigned unique IP addresses and connected using Cisco 2950-24 switches arranged in a circular ring structure.

The ICMP ping test from PC7 to PC5 showed:
- Successful communication
- 0% packet loss
- Proper packet forwarding through the ring

The experiment proves that ring topology provides reliable, collision-free, and deterministic communication between devices.

---

# Viva Questions and Answers

## 1. What is Ring Topology?
Ring topology is a network structure where each device connects to two neighboring devices forming a circular path.

## 2. How does data travel in ring topology?
Data travels sequentially around the ring until it reaches the destination.

## 3. What protocol was used in this experiment?
ICMP protocol.

## 4. Which software was used?
Cisco Packet Tracer.

## 5. What are the advantages of ring topology?
- No collisions
- Equal access
- Predictable communication

## 6. What happens if one cable fails?
The entire network may fail in a single ring topology.

## 7. What is Token Ring?
A ring network using token passing for communication.

## 8. What is FDDI?
Fiber Distributed Data Interface using dual-ring topology.

---

# MCQs

## 1. Each device in ring topology connects to:
a) One device  
b) Two devices  
c) Three devices  
d) Hub  

**Answer:** b

---

## 2. Which protocol was used for testing?
a) HTTP  
b) FTP  
c) ICMP  
d) SMTP  

**Answer:** c

---

## 3. Ring topology mainly prevents:
a) Voltage  
b) Collisions  
c) Addressing  
d) Encryption  

**Answer:** b

---

## 4. Which topology uses token passing?
a) Star  
b) Mesh  
c) Ring  
d) Tree  

**Answer:** c

---

## 5. FDDI uses:
a) Single ring  
b) Dual ring  
c) Bus  
d) Star  

**Answer:** b

---

# Short Questions

1. Define ring topology.
2. Explain token passing.
3. What is ICMP?
4. What is packet loss?
5. State advantages of ring topology.
6. Mention real-time applications.
7. What is FDDI?
8. Compare ring and bus topology.

---

# Long Questions

1. Explain ring topology with neat diagram.
2. Discuss working principle of ring topology.
3. Explain advantages and disadvantages of ring topology.
4. Compare star, bus, and ring topology.
5. Explain simulation process in Cisco Packet Tracer.
