# The Netlist

The Mint/netlist file is a plain text file that has the extension '.uf' (eg. device.uf).

**The basic structure of the netlist as follows:**

1. (Optional) Import the modules you will need to use in the design.
1. Declare the type of device and the device name.
1. (Optional) Instantiate the imported modules.
1. Declare each layer present in the device.
1. Within each layer declare the components and channels on that layer.
1. (Optional) Within each layer, set the position of the components in that layer.

**Example of the basic structure**

```
#Single Comments start with '#' symbol. There is no current support for multiline comments

IMPORT nameofdevicetoimport

DEVICE nameofthisdevice

nameofdevicetoimport instance1, instance2, .... ;

LAYER FLOW

...

END LAYER

LAYER CONTROL

...

END LAYER

```

# Examples

## test01.uf
```
DEVICE test01

LAYER FLOW
PORT p1, p2, p3 r=500;
NODE n1;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=500 chamberLength=500 chamberSpacing=100 channelWidth=500 ;

CHANNEL c1 from p1 3 to n1 1 w=500;
CHANNEL c2 from p2 1 to n1 3 w=500;
CHANNEL c3 from n1 2 to ct1 1 w=500;
CHANNEL c4 from ct1 2 to p3 4 w=500;

p1 SET X 2000 SET Y 0;
p2 SET X 2000 SET Y 10000;
n1 SET X 2500 SET Y 5000;
ct1 SET X 3500 SET Y 4250;
p3 SET X 12000 SET Y
```

##test02.uf
```
DEVICE test02 of MLSI;

LAYER flow of P;
PORT p1, p2, p3, p4 r=500;
SQUARE CELL TRAP ct1 channelWidth=500 chamberLength=500 chamberWidth=500;

CHANNEL c1 from p1 3 to ct1 1 w=500;
CHANNEL c2 from p2 4 to ct1 2 w=500;
CHANNEL c3 from p3 1 to ct1 3 w=500;
CHANNEL c4 from p4 2 to ct1 4 w=500;

ct1 SET X 4250 SET Y 4250;
p1 SET X 4500 SET Y 0;
p3 SET X 4500 SET Y 9000;
p2 SET X 9000 SET Y 4500;
p4 SET X 0 SET Y 4500;

END LAYER;

LAYER control of N;
PORT cp1, cp2, cp3, cp4 r=500;
VALVE v1 on c1 w=1000 l=500;
VALVE v3 on c3 w=1000 l=500;
VALVE v2 on c2 w=500 l=1000;
VALVE v4 on c4 w=500 l=1000;
CHANNEL c5 from cp1 4 to v1 2 w=500;
CHANNEL c6 from cp2 1 to v2 3 w=500;
CHANNEL c7 from cp3 2 to v3 4 w=500;
CHANNEL c8 from cp4 3 to v4 1 w=500;

cp1 SET X 9000 SET Y 2000;
cp2 SET X 7000 SET Y 9000;
cp3 SET X 0 SET Y 7000;
cp4 SET X 2000 SET Y 0;
v1 SET X 4500 SET Y 2250;
v2 SET X 7250 SET Y 4500;
v3 SET X 4500 SET Y 7250;
v4 SET X 2250 SET Y 4500;

END LAYER;
```

##test03.uf
```
DEVICE test03

LAYER FLOW
PORT p1, p2, p3 r=500;
NODE n1;
LONG CELL TRAP ct1 channelWidth=500 numChambers=10 chamberLength=500 chamberWidth=500 chamberSpacing=100 orientation=h;

CHANNEL c1 from p1 3 to n1 1 w=500;
CHANNEL c2 from p2 1 to n1 3 w=500;
CHANNEL c3 from n1 2 to ct1 1 w=500;
CHANNEL c4 from ct1 2 to p3 4 w=500;

END LAYER

LAYER CONTROL
PORT cp1, cp2 r=500;
VALVE v1 on c1 w=1000 l=500;
VALVE v2 on c2 w=1000 l=500;
CHANNEL c5 from cp1 2 to v1 4 w=500;
CHANNEL c6 from cp2 2 to v2 4 w=500;

END LAYER

```

##test04.uf
```
DEVICE test04;

LAYER FLOW
PORT p1, p2, p3 r=500;
NODE n1;
LONG CELL TRAP ct1 channelWidth=500 numChambers=10 chamberLength=500 chamberWidth=500 chamberSpacing=100 orientation=h;

CHANNEL c3 from n1 2 to ct1 1 w=500;
CHANNEL c4 from ct1 2 to p3 4 w=500;
CHANNEL c1 from p1 3 to n1 1 w=500;
CHANNEL c2 from p2 1 to n1 3 w=500;

END LAYER

LAYER CONTROL
PORT cp1, cp2 r=500;
VALVE v1 on c1 w=1000 l=500;
VALVE v2 on c2 w=1000 l=500;
CHANNEL c5 from cp1 2 to v1 4 w=200;
CHANNEL c6 from cp2 2 to v2 4 w=200;

END LAYER

```

##test05.uf
```
DEVICE test05

LAYER FLOW
PORT p1, p2 r=100;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=50 channelWidth=100 ;

CHANNEL c1 from p1 2 to ct1 1 w=100;
CHANNEL c2 from ct1 2 to p2 4 w=100;


END LAYER

LAYER CONTROL

END LAYER

```

##test06.uf
```
DEVICE test06

LAYER FLOW
PORT p1, p2, p3 r=100;
NODE n1;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=50 channelWidth=100 ;

CHANNEL c1 from p1 3 to n1 1 w=100;
CHANNEL c2 from p2 1 to n1 3 w=100;
CHANNEL c3 from n1 2 to ct1 1 w=100;
CHANNEL c4 from ct1 2 to p3 4 w=100;

END LAYER

LAYER CONTROL
PORT cp1, cp2 r=100;
VALVE v1 on c1 w=300 l=100;
VALVE v2 on c2 w=300 l=100;
CHANNEL c5 from cp1 2 to v1 4 w=50;
CHANNEL c6 from cp2 2 to v2 4 w=50;

END LAYER

```
