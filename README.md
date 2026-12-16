# Cyber Security Internship – Task 4
## Setup and Use a Firewall on Windows

### 1. Objective
To configure and test basic firewall rules using Windows Defender Firewall. The task demonstrates how firewalls allow or block network traffic based on predefined security rules.

### 2. Tools Used
- Windows Defender Firewall with Advanced Security
- Windows PowerShell
- Windows Operating System

### 3. Practical Implementation

**Step 1: Open Windows Firewall**

Opened Windows Defender Firewall with Advanced Security using `wf.msc`.

**Step 2: View Existing Firewall Rules**

Navigated to Inbound Rules to view the existing firewall rules and their configurations.

**Step 3: Create a Firewall Rule**

Created a new inbound firewall rule with the following configuration:

- Rule Name: Block Telnet Port 23
- Rule Type: Port
- Protocol: TCP
- Local Port: 23
- Action: Block the connection
- Profiles: Domain, Private, Public

**Step 4: Test the Firewall Rule**

Used the following PowerShell command to verify the firewall rule:

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" | Format-List DisplayName,Enabled,Direction,Action,Profile
```

Attempted a connection using:

```powershell
Test-NetConnection -ComputerName localhost -Port 23
```

The `TcpTestSucceeded` result was checked to determine whether a TCP connection could be established.

**Step 5: Remove the Test Rule**

Removed the temporary firewall rule using:

```powershell
Remove-NetFirewallRule -DisplayName "Block Telnet Port 23"
```

Verified its removal using:

```powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23"
```

The command returned no matching firewall rule, confirming its removal.

### 4. Screenshots

All practical screenshots are available in the `Screenshots` folder.

1. Firewall Dashboard
2. Existing Inbound Rules
3. Block Port 23 Rule
4. Firewall Rule Testing
5. Firewall Rule Removal

### 5. How Does a Firewall Filter Traffic?

A firewall monitors incoming and outgoing network traffic and applies predefined rules to determine whether traffic should be allowed or blocked. It helps prevent unauthorized access and protects systems from unwanted network connections.

### 6. Interview Questions and Answers

**1. What is a firewall?**

A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

**2. Difference between stateful and stateless firewall?**

- Stateful Firewall: Monitors active connections and keeps track of the state of network traffic.
- Stateless Firewall: Examines individual packets independently without tracking connection states.

**3. What are inbound and outbound rules?**

- Inbound Rules: Control network traffic coming into a computer.
- Outbound Rules: Control network traffic going out of a computer.

**4. How does UFW simplify firewall management?**

UFW (Uncomplicated Firewall) provides a simple command-line interface to manage firewall rules on Linux systems without requiring complex configurations.

**5. Why block port 23 (Telnet)?**

Port 23 is commonly used by Telnet, which transmits data, including login credentials, without encryption. Blocking it helps prevent insecure remote access.

**6. What are common firewall mistakes?**

- Allowing unnecessary ports.
- Creating overly permissive rules.
- Forgetting to update firewall rules.
- Disabling the firewall completely.
- Not monitoring firewall activity.

**7. How does a firewall improve network security?**

A firewall improves network security by filtering unwanted traffic, blocking unauthorized connections, reducing network threats, and controlling access to system resources.

**8. What is NAT in firewalls?**

NAT (Network Address Translation) is a technique that translates private IP addresses into public IP addresses and vice versa. It helps multiple devices share a public IP address and can hide internal network addressing.

### 7. Outcome

Successfully configured and tested a Windows Firewall inbound rule to block TCP port 23. Verified the rule configuration and removed the temporary rule after testing.

### 8. Conclusion

This task provided practical experience with Windows Firewall configuration, network traffic filtering, port management, and basic firewall security concepts.
