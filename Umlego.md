# Bewerto

In order to compute a new schedule, three factors are taken into account: the journey time, the adaptation time, and the number of transfers.


## Skim Matrices

| Name|  Short| Short German | Description |
| -------- | ------- | ------- |------- |
| Journey Time  | JRT | RZ |Duration between leaving the origin zone and arriving at the destination zone.|
| Adaptation Time| ADT| APZ |Duration between the desired departure time and the actual departure time|
| Number of transfers| NTR| UH |Number of transfers|

All skim matrices are mean values weighted by the demand over all found connections.

$$
\text{Mean Matrix} = \frac{\sum_{i=1}^{n} (v_i \cdot d_i)}{\sum_{i=1}^{n} d_i}
$$

## Elasticities


