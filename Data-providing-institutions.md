## Institutions used for training

We use the data from 7 institutions for training:

* AGSO
* JAMSTEC/JAMSTEC2
* NGA/NGA2
* NGDC
* NOAA_geodas
* SIO
* US_multi

There are two institutions, JAMSTEC and NGA, that have the cruises in two subsets. We train two models for the two subsets, and test them individually, so that we can evaluate if the model trained on one subset can generalize to the other.

## Edit rate
|| overall edit rate | edit rate in train set | edit rate in validate set | edit rate in test set |
|-----------------------|-------------------|-------|-------|-------|
| **AGSO**		|	0.77 |	0.36 |	2.08 |	0.12 |
| **JAMSTEC**		|	0.55 |	0.44 |	1.29 |	0.40 |
| **JAMSTEC2**		|	7.28 |	7.80 |	10.27 |	1.67 |
| **NGA**		|	21.53 |	22.74 |	23.16 |	10.69 |
| **NGA2**		|	0.12 |	0.13 |	0.02 |	0.59 |
| **NGDC**		|	4.19 |	4.46 |	3.93 |	3.30 |
| **NOAA_geodas**		|	10.29 |	10.29 |	8.10 |	12.67 |
| **SIO**		|	13.71 |	15.43 |	13.84 |	3.41 |
| **US_multi**		|	5.30 |	5.61 |	6.43 |	2.63 |

## Number of cruises
|| total num. of cruises | num. of cruises in train set | num. of cruises in validate set | num. of cruises in test set |
|-----------------------|-------------------|-------|-------|-------|
| **AGSO**		|	48 |	35 |	7 |	6 |
| **JAMSTEC**		|	538 |	379 |	80 |	79 |
| **JAMSTEC2**		|	150 |	105 |	23 |	22 |
| **NGA**		|	1368 |	960 |	204 |	204 |
| **NGA2**		|	24 |	17 |	4 |	3 |
| **NGDC**		|	1040 |	731 |	155 |	154 |
| **NOAA_geodas**		|	3672 |	2572 |	551 |	549 |
| **SIO**		|	243 |	172 |	35 |	36 |
| **US_multi**		|	615 |	432 |	92 |	91 |


## Institutions not used

We are not using the cruises provided by these agencies:

* 3DGBR
* DNC
* IFREMER
* GEBCO
* lakes
* IBCAO
* NAVO
* NOAA
* CCOM
* GEOMAR

## Source

This wiki is generated using notebook [data-process/Count-Lines.ipynb](data-process/Count-Lines.ipynb).