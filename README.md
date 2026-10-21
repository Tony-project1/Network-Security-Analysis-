 # Network Traffic Analysis and Security Monitoring Using Wireshark

This project focuses on network traffic analysis and security monitoring using **Wireshark on Kali Linux** within the TECHNOVA LTD scenario. It explores the use of display filters to examine TCP connections, DNS queries and responses, TCP analysis events, and HTTP requests to support the investigation of potentially suspicious network activity.

## Table of Contents

- Project Overview
- Network Topology
- Tools and Technologies
- Configuration Steps
- Results and Findings
- Author

## Project Overview

TECHNOVA LTD was described as lacking foundational network security monitoring tools, limiting its visibility into suspicious internal login anomalies and potentially exposing confidential customer financial data to security risks.

The purpose of this project was to use Wireshark to inspect network traffic, apply relevant display filters, and support the identification of potentially suspicious network activity.

The project objectives were to:

- Inspect network traffic using Wireshark.
- Examine TCP connection attempts and related traffic patterns.
- Filter DNS queries and responses for investigation.
- Review TCP analysis indicators and retransmissions.
- Inspect HTTP GET and POST requests.
- Recommend improvements to network security monitoring and incident investigation.

The project document does not establish that a successful attack or data breach occurred.

## Network Topology

The supplied document describes a network traffic investigation using Wireshark on Kali Linux. However, it does not provide a detailed network topology, device inventory, IP addresses, subnet information, or network diagram.

The documented investigation environment can be summarized as follows:

- **Analysis workstation:** Kali Linux.
- **Network analysis tool:** Wireshark.
- **Traffic source:** A network traffic file provided for analysis.
- **Investigation target:** Network activity associated with the TECHNOVA LTD scenario.

No specific IP addresses, routers, switches, servers, or endpoints were identified in the supplied document.

## Tools and Technologies

- **Kali Linux:** Operating system used for the network traffic investigation.
- **Wireshark:** Network protocol analyzer used to inspect and filter network packets.
- **TCP:** Protocol examined to identify initial connection attempts and TCP analysis events.
- **DNS:** Protocol examined to distinguish DNS queries from responses.
- **HTTP:** Protocol examined to identify GET and POST requests.
- **Network traffic capture file:** Packet data intended for analysis.

## Configuration Steps

### 1. Prepare the analysis environment

Use Kali Linux as the operating environment and Wireshark as the primary network traffic analysis tool.

### 2. Load or capture network traffic

The project document states that a network traffic file was provided for analysis and describes configuring Wireshark to capture and log traffic across network interfaces.

The exact interface settings and capture commands were not documented.

### 3. Filter TCP connection attempts

Apply the following Wireshark display filter:

```
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

This filter displays TCP packets with the SYN flag set and the ACK flag unset, commonly associated with initial TCP connection attempts.

### 4. Filter DNS queries and responses

To display DNS queries:

```
dns.flags.response == 0
```

To display DNS responses:

```
dns.flags.response == 1
```

To display both queries and responses:

```
dns.flags.response == 0 || dns.flags.response == 1
```

The original document used `dns.flags.response == 0 && dns.flags.response == 1`. This expression was corrected because a single packet cannot simultaneously satisfy both conditions.

### 5. Inspect TCP analysis events

Use the following display filter:

```
tcp.analysis.flags || tcp.analysis.retransmission
```

This filter displays packets identified by Wireshark as having TCP analysis flags or retransmissions. These indicators may help investigate communication problems or unusual traffic patterns but do not independently confirm malicious activity.

### 6. Inspect HTTP GET and POST requests

To display GET requests:

```
http.request.method == "GET"
```

To display POST requests:

```
http.request.method == "POST"
```

To display either request method:

```
http.request.method == "GET" || http.request.method == "POST"
```

### 7. Review and interpret the traffic

Examine the filtered packets for activity that may require further investigation. Correlate any suspicious observations with relevant authentication logs, firewall records, endpoint telemetry, and other available evidence before drawing conclusions.

## Results and Findings

### Documented project outcomes

- Wireshark was selected for network traffic analysis in a Kali Linux environment.
- Display filters were identified for TCP connection attempts, DNS traffic, TCP analysis events, and HTTP requests.
- The DNS and HTTP filter expressions in the original document were identified as requiring correction.
- The project established a documented approach for examining selected network traffic characteristics.
- Recommendations for improving monitoring and incident investigation were identified.

### Security observations

The project scenario highlighted limited network visibility as a potential security weakness at TECHNOVA LTD. Appropriate network monitoring could help investigators examine suspicious communications and support incident response.

However, the supplied document does not provide sufficient packet-level evidence to confirm:

- Unauthorized access or malicious login activity.
- A successful cyberattack.
- Data exfiltration or a customer financial data breach.
- Malicious DNS requests or confirmed command-and-control communications.
- Specific malicious IP addresses or compromised devices.

The original packet capture and detailed Wireshark results would be required to substantiate such findings.

### Recommendations

- Implement suitable network and endpoint monitoring solutions.
- Centralize relevant security logs using a SIEM platform.
- Monitor authentication events for unusual login patterns.
- Use correctly configured Wireshark filters during investigations.
- Preserve packet captures and document evidence for incident analysis.
- Establish clear incident response and escalation procedures.

## Author

**Aleke Anthony**

- **Location:** Port Harcourt, Nigeria
- **Professional Focus:** Cybersecurity Analysis, SOC Operations, Linux Administration, and Network Security
- **GitHub:** [https://github.com/Tony-project1]
- **LinkedIn:** [http://linkedin.com/in/anthony-aleke-758027188]
- **Email:** [louisanthony128@gmail.com]



Add concrete analysis resultsSeparate corrections from findings
