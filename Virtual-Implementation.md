# 3D MODEL OF THE SUBSYSTEM:



# BILL OF MATERIALS(BOM)

|SI.No|PART NAME|MATERIAL WITH WHICH THE PART IS MADE UP OF|SPECIFICATION OF THE PART|QUANTITY REQUIRED|FABRICATION|
|---|-------|------------------------------|-------------------------------|------------------|------------------|
|   |     |                      |                             |                      |                          |

![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/Screenshot%20(7).png?raw=true)
# ELECTRONIC CIRCUIT DIAGRAM :
## SEED DISPENSING UNIT:


![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/Seed%20dispensing%20unit.png?raw=true)
## MOBILITY UNIT:
![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/Mobility.png?raw=true)
## INDICATION UNIT:
![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/Indication%20unit.png?raw=true)
## FINAL CIRCUIT:
![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/Final%20ckt.png?raw=true)
# FLOW CHART/SIMULINK MODEL :


## **MOBILITY UNIT:**

![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/mobitlity%20unit.PNG)

ALGORITHM:

STEP 1:start

STEP 2:take value from IR1 (IR1 is for checking availability of tray,that is machine should sow seeds only when it senses tray)

STEP 3:if the IR1 value is 0(that means obstacle(tray) is there)
       turn on DC MOTOR 1(motor to run front wheels of mobility unit)

STEP 4:else,stop DC MOTOR 1

STEP 5:stop


## **SENSING UNIT:**

![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/sensing%20unit.PNG)

ALGORITHM:

STEP 1:start

STEP 2:take value from IR2 (IR2 is for checking availability of seeds,that is machine should sow seeds only when it senses seeds in seed container)

STEP 3:if the IR2 value is 0(that means obstacle(sees) is there)
       turn on DC MOTOR 2(motor for dropping mechanism)

STEP 4:else,stop DC MOTOR 2

STEP 5:stop

**SOWING UNIT**

![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/Capture.PNG)




**SEED SOWING MACHINE**



![](https://github.com/L-division-2019-2020-Even/Repo-17/blob/master/SEED%20SOWING.PNG)



# VIRTUAL INTEGRATION:

## Functional Specification:


|FUNCTION              |SPECIFICATION               |
|----------------------|----------------------------|
|Sowing seed           | The machine must sow 2 to 3 seeds at a time|
|Store seeds            |The machine should store 100 grams of seed|
|Dispense seeds                      | The machine should dispensee 2 to 3 seeds at a time                            |
|Indicate overloading /empty  | Beep for 1 sound  |
|Indicate completion of process| Light|

