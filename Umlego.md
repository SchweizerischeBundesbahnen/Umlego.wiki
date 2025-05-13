# Bewerto

In order to compute a new schedule, three factors are taken into account: the journey time, the adaptation time, and the number of transfers.

$$
D_{var, i, j} = D_{ref, i, j} * F_{JRT, i, j} * F_{ADT, i, j} * F_{NTR, i, j}
$$


## Factors

The factors are derived from the ratio of the skim matrices raised to the power of elasticity.

$$
\text{Factor} = F_{Skim, i, j}= \left( \frac{Skim_{var, i, j}}{Skim_{ref, i, j}} \right)^{Elasticity_{Skim,i, j}}
$$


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


