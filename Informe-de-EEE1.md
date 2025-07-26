Los informes no deben ser excesivamente extensos.

Para los flujos de carga es preferible usar los reportes ACCC que resumen las peores contingencias y los elementos más cargados.

```
* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *

                              ACCC POST-CONTINGENCY VIOLATIONS
                              acc/savnw.acc
                              Sat Jul 26 20:27:55 2025

* * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * *

Flow Violations > 80% of rating RATE1
-------------------MONITORED ELEMENT------------------ -RATING- -MVAFLOW-- -AMPFLOW-- -NVIO- -AVERAGE%- --WORST%-- -WORST CNT--
   203     EAST230     230.00    154     DOWNTN      230.00 1    200.0      159.5      178.0      1       89.0       89.0 LOSE2LINESWE
   205     SUB230      230.00    154     DOWNTN      230.00 1    600.0     1237.6     1284.3      4      119.8      214.1 LOSEEASTLOAD
  3008     CATDOG      230.00    154     DOWNTN      230.00 1    400.0      386.8      401.4      1      100.4      100.4 LOSEEASTLOAD
  3008     CATDOG      230.00   3018     CATDOG_G    13.800 1    150.0      128.1      130.3      6       85.3       86.8 LOSE2LINESWE
                                        INTERFACE WEST    200.0     1355.1                 2      484.4      677.6 LOSEEASTLOAD
                                        INTERFACE EAST    350.0     1073.5                 1      306.7      306.7 LOSEEASTLOAD

Low Voltage Range Violations
--------MONITORED BUS-------- ---MONITOR LABEL---- ---TYPE-- -V MIN-- -V INIT- -V LOW-- -NVIO- AVERAGE- -WORST-- -WORST CNT--
   203     EAST230     230.00               AREA 2     RANGE  0.94000  0.96664  0.92847      3  0.00779  0.01153 LOSE2LINESWE
   205     SUB230      230.00               AREA 2     RANGE  0.94000  0.94925  0.90770      4  0.02313  0.03230 LOSE2LINESWE

Low Voltage Deviation Violations
--------MONITORED BUS-------- ---MONITOR LABEL---- ---TYPE-- -V MIN-- -V INIT- -V LOW-- -NVIO- AVERAGE- -WORST-- -WORST CNT--
  3018     CATDOG_G    13.800               ZONE 5 DEVIATION  0.06000  1.02198  0.92798      1  0.03400  0.03400  LOSEWESTGEN

High Voltage Range Violations
--------MONITORED BUS-------- ---MONITOR LABEL---- ---TYPE-- -V MAX-- -V INIT- -V HIGH- -NVIO- AVERAGE- -WORST-- -WORST CNT--
   211     HYDRO_G     20.000               AREA 2     RANGE  1.06000  1.04034  1.09714      3  0.02258  0.03714 LOSE2LINESWE

Load Curtailments
-------------BUS------------- LDSHED(MW)  ---LABEL----
   205     SUB230      230.00   1200.0    LOSEEASTLOAD


```