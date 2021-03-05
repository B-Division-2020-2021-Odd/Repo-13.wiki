* #  Mass of the  Components

|Sl no |component name|Mass|
|-------|---------------|-----|
|1|dc motor |300 grams|
|2|relay|40 grams|
|3|arudino|40 grams|
|4|Battery|800 grams |
|5|Metal rods | 400 grams|
|6|Rangoli |250 grams|
|7|Servo motor|20 grams|
|8|other loads |150 grams|

## Motor sizing

* F= Fa + mg (sin∅+ucos∅) where u=0.4
* T =(F*D/2n) where n =0.9

### After calculation we need one dc motor of 15 rpm
   

* F=m.g
* T=F*r*1.5

### After calculation  we  need two dc motor of 10 rpm

* F=u*w

 *  T=F*r*FOS

|Stall torque|operating voltage |Stall current|
|------------|--------------------|-----------|
|1.2Kg-cm|3V-7.2V|650ma|


# Battery sizing

|Components|Stall current|voltage|
|---------|------------|-------|
|Dc motor|900mA|12V|
|Servo motor|650mA|5V|
|Ir sensor|40mA|5V|
|Arudino|100mA|5V-12v|
|Relay module|160mA|5V|


 ### Total current required by the components of 12v is 2.91 A/h
###  Total current required by the components of 5v  is  3.42 A/h



