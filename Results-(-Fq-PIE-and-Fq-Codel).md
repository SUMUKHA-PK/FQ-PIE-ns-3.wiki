# Tests

Comparison for Fq-PIE and Fq-CoDel has been done in ns3 using a dumbbell topology with bottleneck as follows:

```
 
  
     100mB/s, 5ms |
  n0--------------|TCP
                  |
                  |
     100mB/s, 5ms |
  n1--------------|TCP
                  |
                  |
     100Mb/s, 5ms |TCP                      100Mb/s, 5ms
  n2--------------|                    |---------------n9 TCP sink
                  |    10Mbps, 32ms    |
                  n7------------------n8
     100Mb/s, 5ms |  QueueLimit = 100  |    
                  |                    |
                  |                    |
  n3--------------|TCP                 |---------------n10 UDP sink
                  |                        100Mb/s, 5ms
                  |
     100mB/s, 5ms |TCP
  n4--------------|
                  |
                  |
     100mB/s, 5ms |UDP
  n5--------------|
                  |
                  |
     100mB/s, 5ms |UDP
  n6--------------|
  
```

### Test:
All the n0, n1, n2, n3, n4, n5 with TCP sockets and n6, n7 with UDP sockets installed. n9 acts as a TCP sink and n10 as UDP.
All measurements for throughput was measured using n8-n9 and n8-n10 links.
***

# Result
* **Test Suite**:
    * PASS : 251
    * SKIP : 3
    * FAIL : 0
    * CRASHED : 0
    * Valgrind Errors : 0
<img src="https://github.com/SUMUKHA-PK/FQ-PIE-ns-3/blob/master/images/testsuite.png" alt="testsuite"  width="100%"/>

___

* Fq-PIE and Fq-CoDel Comparison

( Almost all the parameters were kept similar to get a close enough comparison)

|       Output      | Fq-PIE | Fq-Codel |
|:-----------------:|:------:|:--------:|
|       Drops       |  68197 |   84424  |
|     TCP (Mbps)    |  4.01  |   4.36   |
| TCP (Packets / s) | 500.35 |  748.69  |
|     UDP (Mbps)    |  6.16  |   5.92   |
| UDP (Packets / s) | 748.69 |  719.22  |


***

# Conclusion

* Fq-PIE and Fq-CoDel have comparable throughputs
* Fq-PIE is however better than Fq-CoDel in case of preventing buffer bloat as it reduces the number of drops significantly compared to Fq-CoDel.
***

# Further
* CAKE implementation and comparison with FqPIE
* Only Basic FQ-PIE has been implemented. A enhanced version can be used for better results. [Enhanced PIE](https://tools.ietf.org/html/rfc8033#appendix-B)

# References
* [Fq-PIE 7-flows Example](https://raw.githubusercontent.com/SUMUKHA-PK/FQ-PIE-ns-3/master/ns3/src/traffic-control/examples/fq-pie-example-udp-7-flows.cc)
* [Fq-CoDel 7-flows Example](https://raw.githubusercontent.com/SUMUKHA-PK/FQ-PIE-ns-3/master/ns3/src/traffic-control/examples/fq-codel-example-udp-7-flows.cc)
***
