# Umlego


# Bewerto (TBD)


![image](https://github.com/user-attachments/assets/7eeaece8-ec0e-4521-a0ba-bf7fc5e90cdb)


In order to compute a new schedule, three factors are taken into account: the journey time, the adaptation time, and the number of transfers.

$$
D_{var, i, j} = D_{ref, i, j} * F_{JRT, i, j} * F_{ADT, i, j} * F_{NTR, i, j}
$$


## Factors

The factors are derived from the ratio of the skim matrices raised to the power of elasticity.

$$
\text{Factor} = F_{Skim, i, j}= \left( \frac{Skim_{var, i, j}}{Skim_{ref, i, j}} \right)^{Elasticity_{Skim,i, j}}
$$


For the Skim "NTR" a constant of  0.5 is added to value of the reference and to the variant

$$
\text{NTR} = F_{NTR, i, j}= \left( \frac{NTR_{var, i, j}+0.5}{NTR_{ref, i, j}+0.5} \right)^{Elasticity_{NTR,i, j}}
$$

## Skim Matrices

| Name|  Short| Short German | Description | Unit |
| -------- | ------- | ------- |------- |------|
| Journey Time  | JRT | RZ |Duration between leaving the origin zone and arriving at the destination zone.| Minutes|
| Adaptation Time| ADT| APZ |Duration between the desired departure time and the actual departure time|Minutes|
| Number of transfers| NTR| UH |Number of transfers|-|

All skim matrices are mean values weighted by the demand over all found connections.
Only Relations with demand have values for skims.

$$
\text{Mean Matrix} = \frac{\sum_{i=1}^{n} (v_i \cdot d_i)}{\sum_{i=1}^{n} d_i}
$$

## Elasticities





$$
\epsilon_{rz} = \epsilon_{rz} (ij) = \max \left( rz_{min}, \min \left[ rz_{max}, rz_{0} + rza \cdot \left( \frac{\min \left( APZ(ij, ref), OG\_{APZ} \right)}{15 \text{ Minuten}} \right) + rzb \cdot \left( \frac{RZ(ij, ref)}{45 \text{ Minuten}} \right) \right] \right)
$$


$$
\epsilon_{uh} = \epsilon_{uh} (ij) = \max \left( uh_{min}, \min \left[ uh_{max}, uh_{0} + uha \cdot \left( \frac{\min \left( APZ(ij, ref), OG\_{APZ} \right)}{15 \text{ Minuten}} \right) + uhb \cdot \left( \frac{RZ(ij, ref)}{45 \text{ Minuten}} \right) \right] \right)
$$


$$
\epsilon_{bh} = \epsilon_{bh} (ij) = \max \left( bh_{min}, \min \left[ bh_{max}, bh_{0} + bha \cdot \left( \frac{\min \left( APZ(ij, ref), OG\_{APZ} \right)}{15 \text{ Minuten}} \right) + bhb \cdot \left( \frac{RZ(ij, ref)}{45 \text{ Minuten}} \right) \right] \right)
$$


Values for 
* rz0,rza,rzb
* uh0,uha, uhb
* bh0, bha, bhb
* rzmin, rzmax
* bhmin, bhmax, 
* uhmin, uhmax


are dependent of the demand segment (Fr, Pe, Ge) and also of the relation i,j (Binnenverkehr vs International).
A relation is classified as "International" when at least one of the zones has the variable "MARKTGEBIETVARELAST" set to "Ausland". 

The Maximum value for the Adaptation Time (ADT, $OG_{APZ}$) is 90 minutes. 








## Outputs

### winner/loser

A CSV file with following columns: 
* from_zone_name
* to_zone_name
* JRT_ref
* JRT_var
* ADT_ref
* ADT_var
* NTR_ref
* NTR_var
* D_ref
* D_var
* F_JRT
* F_ADT
* F_NTR


### PuT Path File






