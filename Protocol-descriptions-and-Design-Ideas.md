# Welcome to the FQ-PIE-ns-3 wiki!

### About the protocol PIE: 

1. FQ-PIE is FlowQueue combined with Proportional Integral controller Enhanced (PIE) algorithm to address the problem of bufferbloat in the network. 

2. Bufferbloat is a phenomenon in which excess buffers in the network cause high latency and latency variation. 

3. PIE,Proportional Integrated controller Enhanced can effectively control the average queuing delay to a target value.

4. PIE, aims to keep the benefits of RED(Random Early Detection) and also include easy implementation and scalability to high speeds(Both are the reasons why RED failed).

5. PIE drops random packets at the onset of congestion (like RED, for congestion control) but congestion detection is based on queuing latency rather than the queuing length as with RED. PIE uses a derivative of queuing latency to help determine congestion levels and an appropriate response. The control parameters of PIE are chosen by control theory but can also be made self tuning based on circumstances.  

6. The structure of PIE  
  
    <pre>
    
        Random Drop
                /               --------------
        -------/  -------------->    | | | | | -------------->
              /|\                   | | | | |
                |               --------------
                |             Queue Buffer   \
                |                     |       \
                |                     |Queue   \
                |                     |Length   \
                |                     |          \
                |                    \|/         \/
                |          -----------------    -------------------
                |          |     Drop      |    |                 |
                -----<-----|  Probability  |<---|   Latency       |
                           |  Calculation  |    |  Calculation    |
                           -----------------    -------------------
    </pre>
  
    When a packet arrives, a random decision is made regarding whether to drop thepacket.  The drop probability is updated periodically based on how far the current latency is away from the target value and whether thequeuing latency is currently trending up or down.  The queuing latency can be obtained using direct measurements or using estimations calculated from the queue length and the dequeue rate.  

7. **Random dropping:** Dropping of an incoming packet is decided based upon a certain _drop probability_ which is obtained from the _drop-probability-calculation-component_ of PIE. The random drop is bypassed if the older queue delay sample is less than half the target latency value when the drop probability is <0.2 or queue has less than a couple of packets.  
    
    In conclusion,on packet arrival,
      
      ```c
      if ( (PIE->qdelay_old_ < QDELAY_REF/2 && PIE->drop_prob_ < 0.2)
          || (queue_.byte_length() <= 2 * MEAN_PKTSIZE) )
              return ENQUE;
      else
        randomly drop the packet with a probability of
        PIE->drop_prob_.
      ```

8. **Drop probability calculation:** The drop probability is periodically updated based on the latency samples collected over a period of time. But when the congestion period ends, we might end up with high drop probabilty values, so PIE algorithm has a mechanism by which the drop probability decays exonentially when congestion doesn't exist. The update interval (T_UPDATE) of the drop-probability is defaulted to 15ms(MAY be reduced in high speed links for smoother response). 

    The control parameters _alpha_ and _beta_(in Hz) are designed using feedback loop analysis. If T_UPDATE is cut in half, alpha must also be cut in half and beta must be increased by 0.25*alpha.   

9. **Latency calculation:** 
  
    * Little's law method: current_qdelay = queue_.byte_length()/dequeue_rate;
  
    * The packets can be time-stamped at enqueue which will be used to calculate latency later.  
   
10. **Burst tolerance:** PIE does not penalize short term packet bursts. Its calculated as follows:  
    ```c
      if PIE->burst_allowance_ > 0
        enqueue packet;
      else
        drop_packet(drop_probability);

      if (PIE->drop_prob_ == 0 and current_qdelay < QDELAY_REF/2 and
          PIE->qdelay_old_ < QDELAY_REF/2)
              PIE->burst_allowance_ = MAX_BURST;
      
      PIE->burst_allowance_ = max(0,PIE->burst_allowance_ - T_UPDATE);
    ```
---

### About FQ-PIE

1. FQ-PIE is the combination of FQ-CoDel's FlowQueue logic with PIE queue management on every dynamically created sub-queue.

2. Goal - Control queuing delays while sharing bottleneck capacity relatively evenly among competing flows.

3. We set each instance of PIE to use timestamps (ts) rather than departure rate estimation (dre) in the context of FQ-PIE.


![FQ-PIE parameters/options](images/FQ-PIE-parameters.png)

4. FQ-PIE Parameters
  
    a. **target**: The acceptable persistent queue delay. Drop probability increases as queue delay increases higher than _target_.

    b. **tupdate**: The frequency of drop probability recalculation.

    c. **alpha and beta** are drop probability weights.

    d. **max_burst**: The maximum period of time that PIE does not drop/mark packets.

    e. **max_ecnth**: When ECN is enabled, PIE drops packets instead of marking them when drop probability becomes higher than ECN probability threshold _max\_ecnth_.

    f. **quantum**: number of bytes a queue can be served before being moved to the tail of old queues list.

    g. **limit**: hard size limit of all queues managed by an instance of the fq_pie scheduler.

    h. **flows**: number of flow queues that fq_pie creates and manages.

5. FQ-PIE Options
    
    a. [no] ecn: enable (**ecn**) or disable (**noecn**) ECN marking for ECN-enabled TCP flows.

    b. [no] capdrop: enable (**capdrop**) or disable (**nocapdrop**) cap drop adjustment.

    c. [no] derand: enable or disable drop probability de-randomisation. De-randomisation eliminates the problem of dropping packets too close or too far.

    d. onoff: enable turning FQ-PIE on and off depending on queue load. PIE turns on when over 1/3 of queue becomes full.

    e. [dre/ts]: calculate queue delay using departure rate estimation (dre) or timestamps (ts).
    
    
---

### About FQ

1. The intention of FQ-CoDel's scheduler is to give each flow its own queue, hence the term 'flow queuing'. Rather than a perfect realization of this, a hashing based scheme is used, where flows are hashed into a number of buckets, each of which has its own queue.

2. The number of buckets is configurable and presently defaults to 1024 in the Linux implementation.

3. By default, the flow hashing is performed on the 5-tuple of source and destination IP addresses, source and destination port numbers, and protocol number.

4. FQ-CoDel's DRR scheduler is byte-based, employing a DRR mechanism between queues. This works by keeping a track of the current number of "byte-credits" of each queue. This number is initialized to the configurable quantum; each time a queue gets dequeue opportunity, it gets to dequeue packets, thus decreasing the number of credits by the packet size for each packet. This continues until the value of the byte credits counter becomes zero or less, at which point the counter is increased by one quantum, and the dequeue opportunity ends.


---

### 24-10-18: 
Studied ns3 code of pie-example, pie-queue-disc, codel, fq-codel. Obtained a basic idea of how exactly the codes work and how exactly our part of the port must be executed

No Flow queueing in Codel, single queue:
```
CoDelQueueDisc::CoDelQueueDisc ()
  : QueueDisc (QueueDiscSizePolicy::SINGLE_INTERNAL_QUEUE),
    m_count (0),
    m_lastCount (0),
    m_dropping (false),
    m_recInvSqrt (~0U >> REC_INV_SQRT_SHIFT),
    m_firstAboveTime (0),
    m_dropNext (0),
    m_state1 (0),
    m_state2 (0),
    m_state3 (0),
    m_states (0)
{
  NS_LOG_FUNCTION (this);
}
```
The flow queueing factor of "multiple queues" added in FQ-Codel:

```
FqCoDelQueueDisc::FqCoDelQueueDisc ()
  : QueueDisc (QueueDiscSizePolicy::MULTIPLE_QUEUES, QueueSizeUnit::PACKETS),
    m_quantum (0)
{
  NS_LOG_FUNCTION (this);
}
```

The part where traffic control is added in pie-example:

```
 queueDiscs = tchPie.Install (devn2n3);
```
So, when we write a test/example file, we need to build appropriate topology and change the above parameter to link to fq-pie

---

**Implementation of fq-pie-queue-disc.cc**
* Doenqueue : The incoming packet is hashed on to the right queue using, ```h = item->Hash (m_perturbation) % m_flows;``` or ```h = ret % m_flows;```. Then the dropping routine occurs the queues. (To be thought of, based on which queue drops occur in and how the queues enqueue)

* Dodequeue : Here the DRR algorithm is used in order to determine which queue has to dequeue. While checking for flows to dequeue, new flows are checked first. A flow is rendered old right after its checked for a packet to DQ. If there are no appropriate packets in new flow, an old flow is considered. (Dont know how old and new flows are populated, debate on this)

* The ```QueueDiscSizePolicy``` is set to ```MULTIPLE_QUEUES```, we still have to figure out about the addition of quantum of deficit to the queues(DRR related- added to how many of the queues and when)

* Existance of packet filters in fq-pie is to be debated

* In pie-queue-disc, the Calculate P has not considered certain portions, find out why.

Other parameters of PIE have to be plugged into the functions. (Parameters must be independent for each queue, which is maintained as a flow in the form of a std::list)

**Implementation of fq-pie-example.cc**
Currently the changes are limited to installing a different traffic control mechanism in the same topology as used for pie-example. All these necessary changes and dependency requirements are met. Further plans are to write a new topology for the same.

**Implementation of fq-pie-queue-disc.h**  
* New functions used are to be added in here along with the variables and constants. Unused variables and functions have to be cleaned up.
* A new flow class called ```FqPieFlow``` was added to maintain the multiple flows. So the flows will be maintained in a list, each based on this class. 

