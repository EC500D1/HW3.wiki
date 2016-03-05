| Parameter                  | Description                                                                                                                         |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| minResolution              | This is the first parameter that has to be set. Its the smallest dimension that will be used for scaling down the other dimensions. |
| enforceDRC                 | (true\|false) enables/disables the DRC                                                                                              |
| **Directories**                |                                                                                                                                     |
| outputDirectory            | Directory to which the output will be written to                                                                                    |
| ufLibraryDirectory         | Directory where Fluigi searches for importable modules used in Fluigi's hierarchial design mode                                     |
| **Photomask**                  |                                                                                                                                     |
| maxDeviceWidth             | Maximum Wafer width                                                                                                                 |
| maxDeviceLength            | Maximum Wafer Length                                                                                                                |
| **Design Rules**               | (Measurements in um)                                                                                                                  |
| routingSpacing             |                                                                                                                                     |
| portSpacing                |                                                                                                                                     |
| channelSpacing             |                                                                                                                                     |
| valveSpacing               |                                                                                                                                     |
| componentSpacing           |                                                                                                                                     |
| **Place and Route Parameters** |                                                                                                                                     |
| iterations                 | Number of iterations PAR will undertake for every design                                                                            |
| Simulated Annealing        |                                                                                                                                     |
| movesPerTempPerComponent   |                                                                                                                                     |
| overlapCost                |                                                                                                                                     |
| areaCost                   |                                                                                                                                     |
| channelLengthCost          |                                                                                                                                     |
| **Routing**                    |                                                                                                                                     |
| routingBorder              |                                                                                                                                     |
| bendPenalty                |                                                                                                                                     |
| spacingPenalty             |                                                                                                                                     |
| occupiedPenalty            |                                                                                                                                     |
|                            |                                                                                                                                     |

**2D Initialization Parameters**
```
% basic initialization file
% NO SPACES IN PARAMETER LINES
% [foo]= distance/size in um
% 

% MUST BE FIRST COMMAND, used for setting other parameters
minResolution=10

outputDirectory=output/
enforceDRC=true
ufLibraryDirectory=uflibrary/

% Device Size
maxDeviceWidth=76800
maxDeviceLength=76800

% Design Rules
% Minimum spacing to leave for around components and to leave for routing channels during placement
% Measurements in um
routingSpacing=100
portSpacing=1000
channelSpacing=40
valveSpacing=100
componentSpacing=100

% Place and Route Parameters
iterations=1

% Simulated Annealing
movesPerTempPerComponent=250
overlapCost=5000
areaCost=0
channelLengthCost=2

% Routing
routingBorder=1000
bendPenalty=2
spacingPenalty=5
occupiedPenalty=10
```

**3D Initialization Parameters**
```
% basic initialization file for 3d
% NO SPACES IN PARAMETER LINES
% [foo]= distance/size in um
% 

% MUST BE FIRST COMMAND, used for setting other parameters
minResolution=100

outputDirectory=./output/

maxDeviceWidth=500000
maxDeviceLength=500000

% Minimum spacing to leave for around components and to leave for routing channels during placement
% Measurements in um
routingSpacing=1000
portSpacing=1000
channelSpacing=100
valveSpacing=1000
componentSpacing=500

% Simulated Annealing
movesPerTempPerComponent=500
```
