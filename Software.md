![](images/wireshark_logo.png)

<br>
Open source network protocol analyzer (or sniffer) – It allows us to see what is happening on the network (analyzes the contents of packets being receive
  d and sent).

<h2>Tshark</h2>
<br>
Command line version of Wireshark.

Wireshark and Tshark should both be installed onto the laptop and configured to analyze the pcap dump from the network wiretap.


<img src='images/elastic_search.png' width=35% height=35% ALIGN="left"/>
<br><br><br><br><br><br>
Open-source search and analytics engine that is installed on the laptop.

<br><br><br>
<img src='images/kibana-logo.png' width= 20% height=20% ALIGN="left"/>
<br><br><br><br>
Web interface that is used to visualize the Elasticsearch data.

<br><br>
<img src='images/Logstash_logo.png' width= 25% height=25% ALIGN="left"/>

<br><br><br>
Tool for collecting, parsing, and storing logs for future use.

- Elasticsearch/Kibana should be installed in a docker container on the cyber laptop.

- A pcap index in Elasticsearch should be created into which all the packets from the wiretap are dumped.

- A logstash index should be created into which the syslogs from the Safehouse access point are downloaded.

<br><br>
<img src='images/Sentinl_logo.png' width= 15% height=15% ALIGN="left"/>
<br><br><br>
Plugin for Elasticsearch that allows the creation of watcher (alert) scripts written in JSon that search for and report anomalies. Json (JavaScript Object Notation) is a lightweight subset of the JavaScript programming language which is used for transferring data.

<br><br>
<img src='images/Webhooks.png' width= 25% height=25% ALIGN="left"/>

<br><br>
Event notification via HTTP POST (occurs when something happens and posts the message).

Each watcher uses a webhook that downloads "hits" into an Elasticsearch index.

The "hits" automatically generate an event in the Safehouse 3d model such as turning an icon into a different color. This means that a potential malicious event has been detected.
<br><br>

<h2>Watchers</h2>
<br>
The following five Watchers were created:
<br><br>

![](images/Watcher_table.png)

See [Appendix C](https://github.com/stevenserisky/mad-jack/wiki/Appendix-C) to view the watcher scripts
<img src='images/google.png' width= 25% height=25% ALIGN="left"/>
