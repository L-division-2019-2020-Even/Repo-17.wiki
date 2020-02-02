# 1.Problem Definition

**Need statement:** Due to lack of labour and to increase yield,few agriculturists in a village want to go for mechanization of various process involved in farming.Now they are in need of automated solutions for processess like seed sowing,plantation and harvesting.



## Question and answer
|S.No|  QUESTION   | ANSWER |OBJECTIVE/FUNCTION/CONSTRAINT|
|----|-------------|--------|-----------------------------|
|1.|Purpose of the machine?|Seed Sowing in trays|Function|
|2.|Machine should be fixed or portable?|The machine should be portable|Objective|
|3.|What should be the maximum weight of the machine?|Less than 3kgs|Constraint|
|4.|Should the machine be user friendly?|Yes the machine should be user friendly|Objective|
|5.|How much machine can cost?|Try to make it within Rs4000|Constraint|
|6.|Within what time you want it to be done?|Within 4 months|Constraint|
|7.|Number of seeds that a machine should sow at a time?|4-5|Constraint|
|8.|For which shape of seeds the machine should work?|The machine should work for all shape of seeds|Objective|
|9.|What should be the size of the machine?| try to make within H-20cm L-30cm W-30cm|Constraint|
|10.|Quantity of seeds that a machine can hold at a time?|Less than 100g|Constraint|
|11.|Does the machine require fuel to run?|No fuel is used|Objective|
|12.|Do you need any indication if the seed container is empty?|Yes the should be an indication of light or sound|Function|
|13.|Should the machine automatic or manual?|The machine should be automatic|Objective|  
|14.|How should we control the machine?|Using an app|Objective|
|15.|What other features are expected?|Replaceable battery|Objective| 
|16.|what all the things it has to hold|It should hold seeds|Function|



             
## 1.2 Basic survey and requirements  
|  **Observation from surveys**  |  **Requirements**  |
|----------------------------|----------------|
|1.Weight of machine|It should be easily transportable.thus it should weigh less|
|2.Motors|Different kind of motors which can run device smoothly|
|3.Use of machine|Sowing seeds in trays|
|4.Cost|Machine should be build within minimum budget|
|5.Supply of power|Through batteries|



            
## 1.3 Identify client's objectives
**Step 1**:prepare design of objectives

|**SI.no**|**Objectives**|
|---------|--------------|
|1.|Machine should be portable|
|2.|Machine should be user friendly|
|3.|Machine should not use any kind of fuels|
|4.|Machine should be automatic|
|5.|Machine should be controlled using apps|
|6.|Batteries in machine should be replaceable|

**Problem definition version 1.1**:Design a automatic,portable and user friendly seed sowing machine in tray which can sow seeds of all shapes.It should be controlled using app.It is a fuel less machine with replaceable battery.



      
## 1.4 Identify constraints
**step 1**:prepare design of constraints

|**SI.no**|**Objectives**|
|---------|--------------|
|1.|Weight of the machine should be less than 3Kgs|
|2.|Cost of the machine should be less than Rs 4000|
|3.|Machine should be ready within 4 months|
|4.|Machine should sow 4-5 seeds at a time|
|5.|Dimensions of machine will be nearly H-20cm L-30cm W-30cm|
|6.|Quantity of seeds that a machine can hold will be 100g|

**Problem definition version 1.2**:Design a automatic,portable and user friendly seed sowing machine in tray which can sow seeds of all shapes.It should be controlled using app.It is a fuel less machine with replaceable battery.Weight of the machine should be less than 3kgs and the cost should not exceed Rs4000. Maximum quantity of seeds that container can hold is 100g and it can sow about 4-5 seeds at a time.It should be ready within 4 months and dimensions of machine are nearlyQa H-20cm L-30cm W-30cm.  


         
## 1.5 Establish functions
**step 1**:prepare design of constraints

|**SI.no**|**Functions**|
|---------|--------------|
|1.|Purpose of machine is seed sowing|
|2.|It should show any kind of indication if seed container gets empty or overloaded|
|3.|It should hold seeds|

**Problem definition version 1.3**:Design an automatic,portable and user friendly seed sowing machine in tray which can sow seeds of all shapes.It should be controlled using app.It is a fuel less machine with replaceable battery.Weight of the machine should be less than 3kgs and the cost should not exceed Rs4000. Maximum quantity of seeds that container can hold is 100g and it can sow about 4-5 seeds at a time.It should be ready within 4 months and dimensions of machine are nearly H-20cm L-30cm W-30cm .Machine should indicate if the seed tray gets empty or overloaded.

# 2.Conceptual Design and Product Architecture
## 2.1 Establishing Function
|SI.NO|Functions|
|-----|---------|
|1|Seed sowing|
|2|Store seeds|
|3|Make holes|
|4|Dispense Seeds|
|5|Indicate overloading|
|6|Indicate process completion| 

## 2.2 Function Tree
![f](https://user-images.githubusercontent.com/59947795/73175561-7b3c3380-4130-11ea-9d79-d21b933791cd.png)


## 2.3 Function Clustering
![f](https://user-images.githubusercontent.com/59947795/73421433-d302b680-434b-11ea-90fb-558766fc3afc.png)

### 2.3.1 Sub Systems Identified
|SL.NO|Sub-system|
|-|----|
|1.|Sowing Unit|
|2.|Indication Unit|
|3.|Casing Unit|
|4.|Mobility Unit|

## 2.4 Establishing Means - Morphological Chart


|SI.No|FUNCTIONS|MEAN 1|MEAN 2|MEAN 3|MEAN 4|
|-----|---------|-----|------|------|------|
|1.|Store seeds|Funnle ![](https://images-na.ssl-images-amazon.com/images/I/81wnTLYkCoL._SX425_.jpg)   |Rectangular box  ![](https://www.biocompositesgroup.com/uploads/4/1/3/2/41328847/screen-shot-2019-01-24-at-12-20-33-pm.png)   | Cylindrical shaped box![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRphnrtOQNAbv3bvXePPVcv-2kacAhBMDn7nPVeWVUFt21y50BgcA&s)|Cuboidal Container![cont](https://user-images.githubusercontent.com/59947795/73564557-d8641c00-4485-11ea-94dc-b47e37bcf6e1.jpg)|
|2.|Dispensing the seeds|Small pipes ![](http://www.sembdner.com/content/sembdner_handguided_small_seed_drill_k1_for_plant_propagation_vegetable_seeds_1232.jpg)     |Seed Dispensor![images](https://user-images.githubusercontent.com/59947795/73563667-edd84680-4483-11ea-9785-1dd6941a6929.jpg)| Seed Dispensor![images (1)](https://user-images.githubusercontent.com/59947795/73563644-e31db180-4483-11ea-9131-2383c27a9d74.jpg)|Funnel ![images (2)](https://user-images.githubusercontent.com/59947795/73563655-e9139280-4483-11ea-868c-baab423112b4.jpg) |
|3.|Sensing |  Sound arduino sensor ![](https://ae01.alicdn.com/kf/HTB1Okluz5OYBuNjSsD4q6zSkFXaJ.jpg)    |IR sensor   ![](https://media-cdn.seeedstudio.site/media/catalog/product/cache/9d0ce51a71ce6a79dfa2a98d65a0f0bd/h/t/httpsstatics3.seeedstudio.comseeedimg2016-10po8b7qd0xnlnchgogziq9g3d.jpg)   |Inductive Proximity Sensor![images](https://user-images.githubusercontent.com/59947795/73566067-f41cf180-4488-11ea-97f3-55b280660ec7.jpg)|Laser Sensor![download](https://user-images.githubusercontent.com/59947795/73566183-3e9e6e00-4489-11ea-93df-c59749f609e0.jpg)|
|4.|Casing| Acrylic sheets ![](https://cdn-tp3.mozu.com/24645-37138/cms/37138/files/e9bdcc16-4fa9-4cea-a92a-e4eb9b836765?max=300&quality=40&_mzcb=_1570734420449)     |  Metal sheets  ![](https://static.wixstatic.com/media/95b554_d8ee3126d0874b91a2d25648372df131~mv2.jpg/v1/fill/w_480,h_316,al_c,lg_1,q_85/95b554_d8ee3126d0874b91a2d25648372df131~mv2.jpg)    |  Cardboard ![](https://sc01.alicdn.com/kf/HTB10JoUKXXXXXX4XpXXq6xXFXXXv/Stiff-Board.jpg)    | Foam sheets    ![](https://3.imimg.com/data3/RQ/PR/MY-14586015/foam-sheets-500x500.jpg)   |
|5.|Mobility|Conveyor Belt![12](https://user-images.githubusercontent.com/59947795/73565427-87552780-4487-11ea-8490-83b8b1a2169b.png)|Chains![images (1)](https://user-images.githubusercontent.com/59947795/73565443-8e7c3580-4487-11ea-9bb1-550008750575.jpg)|Rollers![images (2)](https://user-images.githubusercontent.com/59947795/73565455-92a85300-4487-11ea-893c-996285cc4444.jpg)|Wheels![images](https://user-images.githubusercontent.com/59947795/73565466-963bda00-4487-11ea-9282-5d57fae76e65.jpg)|
|6.|Process completion indication|Buzzer![download](https://user-images.githubusercontent.com/59947795/73562346-f1b69980-4480-11ea-8b74-ea5aaba36c31.jpg)|LED![download (1)](https://user-images.githubusercontent.com/59947795/73562546-5e319880-4481-11ea-84a3-51b15418b99a.jpg)|Speaker![download (2)](https://user-images.githubusercontent.com/59947795/73562791-d7c98680-4481-11ea-8edc-1019a80b5cf2.jpg)|LED Display![images](https://user-images.githubusercontent.com/59947795/73562931-2aa33e00-4482-11ea-97f1-4ddb63da4549.jpg)|






## 2.5 Concept Generation

### 2.5.1 Concept 1
![SS](https://user-images.githubusercontent.com/59947795/73604827-e10b3e00-45bc-11ea-979d-801a9fd5b0e6.jpeg)

### 2.5.2 Concept 2

### 2.5.3 Concept 3

### 2.5.4 Concept 4

# 2.6 Concept Selection
## 2.6.1 Weightage To Objective





|SI.No.|OBJECTIVE|WEIGHTAGE|
|------|---------|---------|
|1|Portability|   7    |
|2|User friendly|  6    |
|3|Automatic|   9   |
|4|Controlled using apps| 8  |
|5|Replaceable batteries|  5  |

## 2.6.2 Pugh Chart



|OBJECTIVE|CONCEPT 1|CONCEPT 2|CONCEPT 3|CONCEPT 4|
|---------|---------|----------|---------|---------| 
|Portability|        |          |         |        |
|User friendly|       |         |          |        |
|Automatic|         |           |           |        |
|Controlled using apps|         |          |         |       |
|Replaceable batteries|         |         |         |        |    
|+Score|      |       |        |        |
|-Score|       |        |        |         |
|Total|        |        |          |          |

## 2.6.3 Justification



|CCNCEPTS|OBJECTIVES|SCORE GIVEN|JUSTIFICATION|
|--------|----------|------------|------------|
|Concept 1| Portability|         |                                       |
|          |User friendly|        |                                      |
|          |Automatic|         |                                         |
|           |Controlled using apps|          |                             |
|         |Replaceable batteries|              |                              |
|Concept 2|Portability|        |                       |
|          |User friendly|       |                   |
|          | Automatic|       |                            |
|           |Controlled using apps|             |             |
|            |Replaceable batteries|             |                          |
|Concept 3|Portability|        |                       |
|          |User friendly|       |                      |
|          |Automatic|       |                            |
|          |Controlled using apps|      |                   |
|           |Replaceable batteries|               |                |
|Concept 4|Portability|        |                       |
|          |User friendly|       |               |
|          |Automatic|       |                            |
|              |Controlled using apps|      |                   |
|                 |Replaceable batteries|               |                |

# 2.6.4 SELECTED DESIGN