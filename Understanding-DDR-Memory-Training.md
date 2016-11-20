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