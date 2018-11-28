# Tests

Comparison for Fq-PIE and PIE has been done in ns3 using a dumbbell topology with bottleneck as follows:

```
   10Mb/s, 2ms                            10Mb/s, 4ms
   n0--------------|                    |---------------n4
                   |    1.5Mbps, 20ms   |
                   n2------------------n3
      10Mb/s, 3ms  |  QueueLimit = 100  |    10Mb/s, 5ms
   n1--------------|                    |---------------n5
  
```
The same test case was used to simulate the Fq-PIE and PIE so as to get more truthful result and the cases were run many times to get a accurate value.

### Test 1:
All the ClientHelpers(n0, n1) with TCP sockets installed

### Test 2:
n0 with UDP and n1 with TCP. In this PIE failed miserably and due to not having enough size in the queue it dropped a lot of packets. Also this caused an error in PIE simulation and this case was suppressed to get the results.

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

* **Only when there are TCP Packets in the network:**
<img src="https://github.com/SUMUKHA-PK/FQ-PIE-ns-3/blob/master/images/tcp.png" alt="TCP Only"  width="100%"/>

|       Drops       | PIE | FQ-PIE |
|:-----------------:|:---:|:------:|
|    Random Drops   | 204 |    0   |
| Queue limit Drops |  0  |    0   |

___

* **When there are both TCP and UDP packets in the network:**
<img src="https://github.com/SUMUKHA-PK/FQ-PIE-ns-3/blob/master/images/tcp_udp.png" alt="TCP and UDP"  width="100%"/>

|       Drops       |  PIE | FQ-PIE |
|:-----------------:|:----:|:------:|
|    Random Drops   | 3512 |   483  |
| Queue limit Drops |  454 |    0   |


***

# Conclusion

* Fq-PIE is a drastic increment over the already existing  problem and handles the buffer bloat problem really well. 
* As comparision of Fq-PIE with other AQMs is not done it is currently not possible to compare its performance with others. 
* These results are only representative of how better FqPie is with respect to Pie.


***

# Further
* Comparison with FqCodel and Codel is yet to be done as a test-suite could not be prepared.
* CAKE implementation and comparison with FqPIE
* Only Basic FQ-PIE has been implemented. A enhanced version can be used for better results. [Enhanced PIE](https://tools.ietf.org/html/rfc8033#appendix-B)


***
