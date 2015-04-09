## Real-time monitoring and redirection of vehicle traffic
The goal of the system is to alleviate heavy traffic roads segments in real-time by redirecting traffic to alternate routes. In addition to load balancing the road network this has other benefits as lower the time it takes to reach a destination, lower the pollution in the congested area, save fuel, etc. If we are looking at this from a higher abstraction it will also save money since people will not waste time in the car, lower fuel costs, etc.

Typical use case that this system should handle are:
* Lisa drives in her car and approaches an intersection where she has three alternative routes to take. Her intention is to continue forward. However, before she reaches the intersection the system informs her that an accident has happened on the road segment a head. In addition it also proposes an alternative route to circumvent the accident. Note: The system do not know where Lisa is traveling as such it cannot optimize her route.
* Arne sits down in his car and plots the destination he want to reach on his phone. The system chooses shorts and fastest route using both current and history data. He get his information and starts his travel.
* Karl wants to travel by car from point *A* to point *B* in a city and he wants to reach point *B* before say 12.00. He asks the system in the morning, around 08.00, which time do I need to leave so that I can reach *B* in time. The system informs him that 10.30 is a good time to start then you will reach *B* approximately 11.52. In addition it also provides promising alternatives. The system notes the choice of start time and if a change in traffic condition occur Karl is informed to take further action. 

The cases above are essentially the following from a system perspective: No, partial and complete knowledge of the end-to-end route. The case with partial knowledge can occur when the system proposes a redirection and do now know the destination of the vehicle.

Below follows links to System descriptions, Guides and links.
### System overview

### Guides
* [Development Set-up](https://github.com/resalswe/traffic/wiki/Environment-Set-up) [Update needed]

### Links

#### Simulators
* [Omnet++](http://www.omnetpp.org) is a discrete event simulator.
* [MiXiM](http://mixim.sourceforge.net) is an OMNeT++ modeling framework created for mobile and fixed wireless networks.
* [Veins](http://veins.car2x.org) is an OMNeT++ modeling framework for running vehicular network simulations together with SUMO.
* [Sumo](http://www.dlr.de/ts/en/desktopdefault.aspx/tabid-9883/16931_read-41000/) is a vehicular network simulator.

#### Intelligent Transport System (ITS)
* [Wiki page for ITS](http://en.wikipedia.org/wiki/Intelligent_transportation_system)
* [ETSI page for ITS](http://www.etsi.org/technologies-clusters/technologies/intelligent-transport)

#### Wireless Sensor Networks (WSN)
* [Acoustic Sensor Network for Vehicle Traffic Monitoring](http://www.thinkmind.org/index.php?view=article&articleid=vehicular_2012_1_10_60034)
* [Traffic Surveillance by Wireless Sensor Networks: Final Report](http://www.its.berkeley.edu/publications/UCB/2007/PRR/UCB-ITS-PRR-2007-4.pdf)
* [Wireless Sensor Networks to Improve Road Monitoring](http://cdn.intechopen.com/pdfs-wm/37868.pdf)
* [￼A wireless sensor network for traffic surveillance](http://www.laas.fr/files/LAAS/40ans_LAAS-CNRS_Varaiya_Conf.pdf)