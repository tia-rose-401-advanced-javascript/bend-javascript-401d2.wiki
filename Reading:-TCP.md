TCP (Transmission Control Protocol) Explained

* Used in the transmission of data over networks
* TCP works together with IP(Internet Protocol)
* The function of TCP is to control the transfer of data such that is is reliable
* Data is transmitted in packets, or units of data that are sent independently on the network, and are reassembled once they have reached their destination to give back the original data
* Transmission of data is done in layers
     * Once layer doing something complementary with what the other is doing
     * Called the protocol stack
     * HTTP – TCP – IP –Wifi
        * A computer accessing a web page, uses the HTTP protocol to get the web page in HTML, TCP controls the transmission, IP the channeling on the internet and Wifi the transmission on the local area network.
* TCP is responsible for ensuring reliability during transmission
   * Reliable data transmission is one in which one of the requirements are met:
       * All packets reach the destination
          * Nothing is lost
       * There is no delay that would affect data quality
       * Data packets are reassembled in order

How TCP Works
* Numbered its data packets
* Have a deadline to reach the destination (several hundred milliseconds)
* For each packet received the sending device is notified through a packet called acknowledgment
* Out of order packets are not acknowledged

TCP Addressing
* Uses numbers procided by the deice it is working on to identify where it is receiving and sending packets
    * The numbers are called ports
    * Port 80 = TCP
    * Port 25 = used or e-mail

