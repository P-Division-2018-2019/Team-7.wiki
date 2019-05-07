### Problem definition 
"Design a system which can play flute with good quality of sound. It should be cost effective, supporting latest technology.It should be portable and ease to use. It should accept data from user and play music of their choice. It should hold the flute and automatic air blow should be provided. The cost of bot should be less than  Rs.4000/- and  its maximum weight should be 5 kg. The size of bot should be less than (2 * 2 * 2) feet in dimensions and should play at least 3 different tunes, with each tune duration of one minutes."


| Inputs  |     Outputs      |
|---------|------------------|
|1.Power(AC source)|1.sound energy|
|2. Select the  music|2.display(playlist)|
|3. Air from blower|3.Air through the holes of flute|


***


### Black Box Representation
  
![img_20190213_142608 1](https://user-images.githubusercontent.com/46949745/52699368-9c495a00-2f9b-11e9-9ec8-a641a830e0ea.jpg)


## Functions of the musical bot:
 1.Code authentication
 2.Holding unit
 3.Supplying air through blower
 4.Playing flute


## Functional Tree

![](https://user-images.githubusercontent.com/46949704/52950298-b8d30100-33a4-11e9-9842-79d89b8b9140.jpg)


## Glass Box Representation

![](https://user-images.githubusercontent.com/46949704/52950189-62fe5900-33a4-11e9-9952-9054ed9d8f68.jpg)


## Morphological Chart

|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|---------|------|------|------|------| 
|1.Accepting data|voice detection|touch screen|button system|remote control|
|2.Holding the flute|robotic arms|fixing on board|placing horizontal|rotatable stand|
|3.Blocking of holes|brushes|plates|robotic arms|rubber cap|
|4.Flute|wooden|metal|plastic|fiber|


## Design 1 

![](https://user-images.githubusercontent.com/46949704/52658865-189f5700-2f22-11e9-8d76-18c8996ce4f5.jpg)



## Design 2

![](https://user-images.githubusercontent.com/46949745/52693079-bed37700-2f8b-11e9-9e07-85e57d88332a.jpg)


## Design 3

![](https://user-images.githubusercontent.com/46949845/52697356-248d1800-2f26-11e9-84f1-eada48952f16.jpg)


## Design 4

![](https://user-images.githubusercontent.com/46949745/52698272-2a701100-2f99-11e9-867c-131f45869465.jpg)


## Weightage for the Stated Objectives

|Objectives|Weightage|
|----------|---------|
|Cost|6|
|Quality|9|
|Latest technology|3|
|Portable|4|
|Ease of use|8|


## PUGH chart

|Objectives|Weightage|Design 1|Design 2|Design 3|Design 4|
|------|-----|----|----|-----|-----|
|Cost|6|+|--|Datum|0|
|Quality|9|++|+|Datum|+|
|latest Technology|3|+|++|Datum|-|
|Portable|4|0|--|Datum|+|
|Ease of use|8|-|-|Datum|0|
|+Score||27|15|0|13|
|-Score||8|28|0|13|
|Total||19|13|0|10|

### The Best Concept selected is Design Idea 1.

|Design Idea No.|Objective|Score given|Justification|
|-----|-------|------|-----|
||Cost|6|As compared to datum it is cheap|
||Quality|18|it produces good quality sound compared to datum|
|1|Latest technology|3|some new technology are used for giving input|
||Portability|0|same as datum|
||Ease of use|-8|it is bit difficult to use|
|_________|_________|________|________|
||Cost|-12|It costs more compared datum|
||Quality|9|Quality of sound is better compared to datum|
|2|Latest technology|6|New technology like touch screen is used|
||Portability|-8|Too heavy to shift|
||Ease of use|-8|Not so easy to use|
|_________|_________|________|________|
||Cost|0|-|
||Quality|0|-|
|3|Latest technology|0|-|
||Portability|0|-|
||Ease of use|0|-|
|_________|_________|________|________|
||Cost|0|It is of same cost of that of datum.|
||Quality|9|As the datum makes huge noise because of blocking of holes whereas design 4 gives only music no unwanted sound is made.|
|4|Latest technology|-3|this does not include any latest technology. |
||Portability|4|Compared to datum it is light in weight and easily portable.|
||Ease of use|0|As it is automatic only one click of finger is required for bot to start working.|

#### The Best Concept selected is  Design Idea 1.

![](![]((https://user-images.githubusercontent.com/46949704/52658865-189f5700-2f22-11e9-8d76-18c8996ce4f5.jpg)]))


## Clustering of Sub-Functions into Sub-System in Glass Box

![](https://user-images.githubusercontent.com/46949702/53098603-050b7600-354a-11e9-8b1f-4386b69ad376.jpg)


## Identified list of Sub-Systems
1. Display
2. Holding unit
3. Data authentication
4. Playing flute


## Functional tree v/s Component hierarchy

### Functional tree

![](https://user-images.githubusercontent.com/46949704/52950298-b8d30100-33a4-11e9-9842-79d89b8b9140.jpg)


### Component hierarchy

![](https://user-images.githubusercontent.com/46949702/53100056-186c1080-354d-11e9-86aa-e08dc2ceef9d.jpg)


## System Interaction Details for all Sub Systems

### Identified Sub Systems list:

|Sl.No|Sub Systems name|
|-----|--------------------------|
|1|Display|
|2|Holding unit|
|3|Data Authentication|
|4|Playing flute|

#### Interaction Details:

#### Display System sub system
|               | Holding unit Sub-System|Data Authentication Sub-System|Playing Flute Sub-System|
|---------------|---------------------|--------------------------|--------------------|
|Energy Interaction|No|Yes|No|
|Data Interaction|No|Yes|No|
|Material Interaction|No|No|No|
|Spatial Interaction|No|No|No|

#### Explanation:
There is electrical energy transmitted from display system to data authentication system. Electrical signals are received at data authentication system by display system.  

#### Holding unit Sub-System
|               | Display Sub-System|Data Authentication Sub-System|Playing Flute Sub-System|
|---------------|------------|------------|------------|
|Energy Interaction|No|No|No|
|Data Interaction|No|No|No|
|Material Interaction|No|No|Yes|
|Spatial Interaction|No|No|Yes|

#### Explanation:
There is no interaction between holding unit system with other systems.

#### Data Authentication Sub-System
|               | Display Sub-System|Holding unit Sub-System|Playing Flute Sub-System|
|---------------|---------------|--------------------|--------------------|
|Energy Interaction|Yes|No|Yes|
|Data Interaction|Yes|No|Yes|
|Material Interaction|No|No|Yes|
|Spatial Interaction|No|No|No|
#### Explanation:
There is electrical energy transmitted between data authentication system to playing flute system. Electrical signals are also processed as a part of data interaction.Air is flowing in form of material between data authentication system and playing flute system.There is energy and data interaction between data authentication system and display system  

#### Playing Flute Sub-System
|               | Display Sub-System|Holding unit Sub-System|Data Authentication Sub-System|
|---------------|------------|------------|------------|
|Energy Interaction|Yes|No|No|
|Data Interaction|Yes|No|No|
|Material Interaction|No|No|No|
|Spatial Interaction|No|Yes|No|

#### Explanation:
Electrical signals and energy is transferred between playing flute system and display system. 

#### Flow  chart of display system
![](https://user-images.githubusercontent.com/46949745/57272858-095c1f80-70b3-11e9-915d-f8f0dfa22116.png)

#### Assembly of flute

![flute assembly](https://user-images.githubusercontent.com/46949745/57274434-e2085100-70b8-11e9-8763-d7d515ad2c7e.png)


#### Flowchart of flute playing mechanism


![](![sub sys](https://user-images.githubusercontent.com/46949845/57276075-4abde200-7055-11e9-9f54-65bcce627943.png))



####circuit diagram


![](![circuit diagram](https://user-images.githubusercontent.com/46949845/57276416-65dd2180-7056-11e9-8360-4b01c25954c8.png))



### BILL

![](![BILL](https://user-images.githubusercontent.com/46949745/57281257-41ba2880-70c8-11e9-87d8-1e28d79c74fc.png))