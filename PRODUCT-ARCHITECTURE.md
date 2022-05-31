### PUGH CHART

## 3.1 Assign weights to the objectives
| Objectives| Weights|
|-----------|--------|
| Safety| 8|
| Cost(low)| 6|
| Storing capacity| 9|
| Dropping mechanism| 7|

## 3.2 Assign weights to the generated designs
| Objectives| Weights| Design 1| Design 2| Design 3| Design 4|
|-----------|--------|---------|---------|---------|---------|
|Safety | 8|DATUM|0 |0 |0 |
|Cost(low)| 6| DATUM|-- |-- |- |
|Storing capacity| 9|DATUM | --|+ |0 |
|Dropping mechanism| 7|datum | -|0 |0 |
|score +| ||0 |9 |0 |
|score -| | |37 |12 |6 |
|Total| | | -37| -3| -6|

 # 3.3 Justifications for score given 
|Design No.| Design objectives | Scores allocated| Justification for the score|
|--|--|--|---|
|01|saftey|datum|desgin 1 is standard for satey |
||cost|datum|most acceptable|
||storing capacity|datum|most basic design |
||dropping mechanism|datum|most basic design|
|02|safety|0|equal to design 1|
||cost|-12|too much cost when compared to design 1|
||storing capacity|-18|much less storage when compared to design 1|
||dropping mechanism|-7|less efficient when compared to design 1|
|03|safety|0|equal to design 1|
||cost|-12|much more when compare to design 1|
||storing capacity|+9|storing capacity is more efficient than design 1|
||dropping mechanism|0|equal to design 1|
|04|safety|0|equal to design 1|
||cost|-6|cost more than design 1|
||storing capacity|0|equal to design 1|
||dropping mechanism|0|equal to design 1|
## 3.4 Selected Design

## 3.6 Sub-system

|Sl.no| Sub-system|
|-----|-----------|
| 1| PLANTATION|
| 2| WATERING|
| 3| IDENTIFICATION|

## 3.7 Interaction between sub-systems

| Subsystem 1| Subsystem 2| Subsystem 3| Subsystem 4|
|------------|------------|------------|------------|
| Spatial| -|- | | 
| Data| yes|yes | |
|Material| | | |

| Subsystem 2| Subsystem 1| Subsystem 3| Subsystem 4|
|------------|------------|------------|------------|
| Spatial|- | -| | 
| Data| yes| yes| |
|Material| -| -| |

| Subsystem 3| Subsystem 1| Subsystem 2| Subsystem 4|
|------------|------------|------------|------------|
| Spatial| yes|yes | | 
| Data| yes| yes| |
|Material| yes| -| |

| Subsystem 4| Subsystem 1| Subsystem 2| Subsystem 3|
|------------|------------|------------|------------|
| Spatial| | | | 
| Data| | | |
|Material| | | |