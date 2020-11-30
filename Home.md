# Rate Adaptation Algorithms Compatible with IEEE 802.11ac implemented in NS-3

NS-3 supports ​ three ​ rate-adaptation algorithm Which works with IEEE standard ​802.11c​, namely
1. ConstantRate
2. MinstrelHt 
3. Ideal

Implementation of Each of them can be found in ns-3/modules/...
1. ns3::ConstantRateWifiManager​ - use constant rates for data and RTS
transmissions. This class always uses the same transmission rate for
every packet sent.
2. ns3::IdealWifiManager​ - This class implements an 'ideal' rate control
algorithm similar to RBAR in spirit (see A rate-adaptive MAC protocol
for multihop wireless networks by G.
3. ns3::MinstrelHtWifiManager​ - Minstrel-HT is a rate adaptation
mechanism for the 802.11n/ac standard based on Minstrel, and is
based on the approach of probing the channel to dynamically learn
about working rates that can be supported

For the comparison these Rate Adaptation Algorithms, We have referred the below paper.
 Reference Paper : [A comparative simulation study of rate adaptation algorithms in wireless LANs](https://www.researchgate.net/publication/262295886_A_comparative_simulation_study_of_rate_adaptation_algorithms_in_wireless_LANs)

![Used Topology](https://github.com/DodiyaParth/802.11ac_compatible_RAAs_Performance_Analysis_in_NS3/blob/main/topology.png)

The above figure shows the topology we used for the comparison of the RAAs which we created by modifying the file “​ examples/tutorials/third.cc” ​ in ns-3. The topology contains 10 wired LAN nodes connected to each other and one of the nodes is connected to the stationary Access Point(AP) of the Wireless Network using a point to point link with 50Mbps bandwidth and 10ms delay.



