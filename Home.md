## Cyber Lane Documentation  

### Table of Contents


#### Summary

#### Hardware

- ###### System

- ###### External Hard drive

- ###### Network Tap

#### Software

- ###### Wireshark

- ###### Tshark

- ###### Elasticsearch

- ###### Kibana

- ###### Logstash

- ###### SentiNL Watcher

- ###### Webhook

#### Tasks with step by step instructions

- ###### Logon to bluerange0 Elasticsearch/Kibana

- ###### Check indexes

- ###### Test Json Script (for searches, etc.)

- ###### Check Index sizes

- ###### View the Dashboard

- ###### Watcher Configuration steps

- ###### Execute a watcher automatically

- ###### Execute a watcher manually

- ###### Edit a watcher

- ###### Delete a watcher

- ###### Check Alarms

#### Appendix A: Issues

#### Appendix B: Resources

#### Appendix C: (Watcher Scripts)

- ###### Safehouse AP: connected devices

- ###### Safehouse AP: ssh attempts

- ###### Camera: connected devices

#### Summary

The Cyber lane's main goal is to detect cyber-attacks and vulnerabilities. All Internet traffic as well as the Safehouse Access Point system files are downloaded and analyzed for suspicious activity. Watcher (alert) scripts report anomalies via a webhook notification that is indexed in ElasticSearch. These notifications are tied into the Safehouse 3D model and appear as color changes which inform the viewer that a potential malicious activity is occurring.

#### Hardware

__System:__ Laptop running POP!_ OS (Ubuntu Linux) which is tethered to the Safehouse via a dedicated ethernet cable. The laptop must remain powered on as it will be downloading packets in real time. The laptop can, however, be configured so the screen can remain closed while powered on.

__External Hard drive:__ Extra storage for the laptop to help with storage of pcap data.

__Network TAP (USR4503):__ This is an external monitoring device that is placed (undetected) on the network to capture all incoming and outgoing traffic. It is located in the safehouse on top of the wall next to the switch. A dedicated ethernet cable goes from the Network Tap to the laptop.

All pcap (packet capture) data from the network tap is being dumped onto the laptop via the ethernet cable.
