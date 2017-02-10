# The Low Pin Count Bus

The LPC bus was ratified by Intel ye'old 1998 as a software emulation of the aging ISA bus found on eariler PC-compat machines. The LPC bus clocks at `33.3MHz` and physically has seven signals bus lines and since no connectors are defined as the topology of things on the bus are specific to the mainboard no device discovery is supported. The bus contains the following seven signals:

```
 LCLK, LRESET#, LFRAME#, LAD[3:0], LDRQ#, SERIRQ, CLKRUN#, LPME#, LPCPD#, LSMI#
```

..