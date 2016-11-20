# Understanding DDR Memory Training

The following is to aid in understanding both the electronic and software aspects of training up DDR memory controllers in 'librecore'. This particular aspect is one of the most challenging aspects of modern firmware and is typically not well documented for new comers.

## Signaling Fundamentals

The DDR system is composed of two fundamental blocks, the DDR controller and the DIMM modules themselves. These two blocks are connected across the mainboard by way of traces that form specific data lines.

These data lines are named as follows:

 * CA
 * CLK
 * DQ
 * DQS

connected in the following way:

```
  +----------+                 +---------+
  | D   C    |<----- CA ------>|  D   M  |
  | D   O    |<----- CLK ----->|  I   O  |
  | R   N    |                 |  M   D  |
  |     T    |<----- DQ ------>|  M   U  |
  |     R    |<----- DQS ----->|      L  |
  |     L.   |                 |      E. | 
  +----------+                 +---------+
```

Typically the DDR interface is a wide and parallel interface and there are three important timings; The 'CA' (Command Address) is sampled by the 'CLK' (Clock), 'DQ' (Data) is sampled by the 'DQS' (Data Strobe) and finally the 'CLK' and 'DQS' being aligned so the domain crossing between the 'CLK' and 'DQS happens properly.

In order to make all these timings optimal there are various training modes that have been introduced to aid in optimizing all the timings.

In DDR2 some examples are;

 * OCD calibration or the automatic version, ZQ calibration. 
 * RD training (read training pattern) to align the DTS/DQ.
 * CA training to allow the host to tune the CA relationship.

In DDR3 a fly-by topology was introduced as depicted;
```
           [ DRAM modules ]
 .--[-]--[-]--[-]--[-]--[-]--[-]--> CA bus "fly-by"
 |   ^    ^    ^    ^    ^    ^
 |   |    |    |    |    |    |
  \__|____|____|____|____|____|__.<
     |    |    |    |    |    |
      \   \     \   /    /   /
       .....( DQ + DQS ).....
```

In order to align the 'CLK' to 'DQS', the 'WL' (write-leveling) training algorithm was introduced.

In DDR4, 'WR' (write) training was introduced to try to align the write DQS arriving at the DRAM. Also 'CBT' (Command Bus Training) was introduced.