This section contains the benchmarks and the generated outputs for the current stable version of Fluigi. 
##Intialization Files: 
[ **fluigi.ini** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/fluigi.ini) 

[ **hmux01_fluigi.ini** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/hmux01_fluigi.ini) 

[ **net_test_fluigi.ini** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_test_fluigi.ini) 

##Design File: 
 [ **grad_gen_h.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/grad_gen_h.uf) 
``` 
DEVICE grad_gen_h

LAYER FLOW

V BANK b of 4 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
NODE n1, n2, n3, n4, n5;
H GRADIENT GENERATOR g 3 to 7 numBends=5 bendSpacing=100 bendLength=500 channelWidth=100;
PORT p1 r=100;

CHANNEL c1 from b 1 to n1 1 w=100;
CHANNEL c2 from b 2 to n2 4 w=100;
CHANNEL c3 from b 3 to n4 4 w=100;
CHANNEL c4 from b 4 to n5 3 w=100;
CHANNEL c5 from n1 3 to n2 1 w=100;
CHANNEL c6 from n2 3 to n3 1 w=100;
CHANNEL c7 from n3 3 to n4 1 w=100;
CHANNEL c8 from n4 3 to n5 1 w=100;

CHANNEL c9 from n1 2 to g 1 w=100;
CHANNEL c10 from n3 2 to g 2 w=100;
CHANNEL c11 from n5 2 to g 3 w=100;

CHANNEL c12 from g 4 to p1 4 w=100;
END LAYER


``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/grad_gen_h_device.eps.png" width="500">  
##Design File: 
 [ **grad_gen_v.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/grad_gen_v.uf) 
``` 
DEVICE grad_gen_v

LAYER FLOW
H BANK b of 4 PORT r=100 dir=DOWN spacing=1500 channelWidth=100;
NODE n1, n2, n3, n4, n5;
V GRADIENT GENERATOR g 3 to 7 numBends=5 bendSpacing=100 bendLength=500 channelWidth=100;
PORT p1 r=100;

CHANNEL c1 from b 1 to n1 4 w=100;
CHANNEL c2 from b 2 to n2 1 w=100;
CHANNEL c3 from b 3 to n4 1 w=100;
CHANNEL c4 from b 4 to n5 2 w=100;
CHANNEL c5 from n1 2 to n2 4 w=100;
CHANNEL c6 from n2 2 to n3 4 w=100;
CHANNEL c7 from n3 2 to n4 4 w=100;
CHANNEL c8 from n4 2 to n5 4 w=100;

CHANNEL c9 from n1 3 to g 1 w=100;
CHANNEL c10 from n3 3 to g 2 w=100;
CHANNEL c11 from n5 3 to g 3 w=100;

CHANNEL c12 from g 4 to p1 1 w=100;
END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/grad_gen_v_device.eps.png" width="500">  
##Design File: 
 [ **grid_4_mixer.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/grid_4_mixer.uf) 
``` 
DEVICE grid_4_mixer

LAYER FLOW
H TREE m1 1 to 4 spacing=1200 flowChannelWidth=100;
V MIXER n1 numBends=10 bendSpacing=100 bendLength=500 channelWidth=100;
V MIXER n2 numBends=10 bendSpacing=100 bendLength=500 channelWidth=100;
V MIXER n3 numBends=10 bendSpacing=100 bendLength=500 channelWidth=100;
V MIXER n4 numBends=10 bendSpacing=100 bendLength=500 channelWidth=100;
H TREE m2 4 to 1 spacing=1200 flowChannelWidth=100;
PORT p1, p2 r=100;
SQUARE CELL TRAP ct1, ct2, ct3, ct4, ct5, ct6, ct7, ct8, ct9, ct10, ct11, ct12, ct13, ct14, ct15, ct16 chamberWidth=100 chamberLength=100 channelWidth=100;

CHANNEL c1 from p1 3 to m1 1 w=100;
CHANNEL c2 from m1 2 to n1 1 w=100;
CHANNEL c3 from m1 3 to n2 1 w=100;
CHANNEL c4 from m1 4 to n3 1 w=100;
CHANNEL c5 from m1 5 to n4 1 w=100;

CHANNEL c2b from n1 2 to ct1 1 w=100;
CHANNEL c3b from n2 2 to ct2 1 w=100;
CHANNEL c4b from n3 2 to ct3 1 w=100;
CHANNEL c5b from n4 2 to ct4 1 w=100;

CHANNEL c6 from ct1 2 to ct2 4 w=100;
CHANNEL c7 from ct2 2 to ct3 4 w=100;
CHANNEL c8 from ct3 2 to ct4 4 w=100;

CHANNEL c9 from ct1 3 to ct5 1 w=100;
CHANNEL c10 from ct2 3 to ct6 1 w=100;
CHANNEL c11 from ct3 3 to ct7 1 w=100;
CHANNEL c12 from ct4 3 to ct8 1 w=100;

CHANNEL c13 from ct5 2 to ct6 4 w=100;
CHANNEL c14 from ct6 2 to ct7 4 w=100;
CHANNEL c15 from ct7 2 to ct8 4 w=100;

CHANNEL c16 from ct5 3 to ct9 1 w=100;
CHANNEL c17 from ct6 3 to ct10 1 w=100;
CHANNEL c18 from ct7 3 to ct11 1 w=100;
CHANNEL c19 from ct8 3 to ct12 1 w=100;

CHANNEL c20 from ct9 2 to ct10 4 w=100;
CHANNEL c21 from ct10 2 to ct11 4 w=100;
CHANNEL c22 from ct11 2 to ct12 4 w=100;

CHANNEL c23 from ct9 3 to ct13 1 w=100;
CHANNEL c24 from ct10 3 to ct14 1 w=100;
CHANNEL c25 from ct11 3 to ct15 1 w=100;
CHANNEL c26 from ct12 3 to ct16 1 w=100;

CHANNEL c27 from ct13 2 to ct14 4 w=100;
CHANNEL c28 from ct14 2 to ct15 4 w=100;
CHANNEL c29 from ct15 2 to ct16 4 w=100;

CHANNEL c30 from ct13 3 to m2 1 w=100;
CHANNEL c31 from ct14 3 to m2 2 w=100;
CHANNEL c32 from ct15 3 to m2 3 w=100;
CHANNEL c33 from ct16 3 to m2 4 w=100;

CHANNEL c34 from m2 5 to p2 1 w=100;

END LAYER

LAYER CONTROL
V BANK cpb1 of 4 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
V BANK cpb2 of 3 PORT r=100 dir=LEFT spacing=1500 channelWidth=100;

VALVE v1 on c6 w=100 l=300;
VALVE v2 on c7 w=100 l=300;
VALVE v3 on c8 w=100 l=300;

VALVE v4 on c9 w=300 l=100;
VALVE v5 on c10 w=300 l=100;
VALVE v6 on c11 w=300 l=100;
VALVE v7 on c12 w=300 l=100;

VALVE v8 on c13 w=100 l=300;
VALVE v9 on c14 w=100 l=300;
VALVE v10 on c15 w=100 l=300;

VALVE v11 on c16 w=300 l=100;
VALVE v12 on c17 w=300 l=100;
VALVE v13 on c18 w=300 l=100;
VALVE v14 on c19 w=300 l=100;

VALVE v15 on c20 w=100 l=300;
VALVE v16 on c21 w=100 l=300;
VALVE v17 on c22 w=100 l=300;

VALVE v18 on c23 w=300 l=100;
VALVE v19 on c24 w=300 l=100;
VALVE v20 on c25 w=300 l=100;
VALVE v21 on c26 w=300 l=100;

VALVE v22 on c27 w=100 l=300;
VALVE v23 on c28 w=100 l=300;
VALVE v24 on c29 w=100 l=300;

NET n1 from cpb1 1 to v1 3, v2 3, v3 3 channelWidth=50;

CHANNEL cc1 from v4 2 to v5 4 w=50;
CHANNEL cc2 from v5 2 to v6 4 w=50;
CHANNEL cc3 from v6 2 to v7 4 w=50;
CHANNEL cc4 from v7 2 to cpb2 1 w=50;

NET n2 from cpb1 2 to v8 3, v9 3, v10 3 channelWidth=50;

CHANNEL cc5 from v11 2 to v12 4 w=50;
CHANNEL cc6 from v12 2 to v13 4 w=50;
CHANNEL cc7 from v13 2 to v14 4 w=50;
CHANNEL cc8 from v14 2 to cpb2 2 w=50;

NET n3 from cpb1 3 to v15 3, v16 3, v17 3 channelWidth=50;

CHANNEL cc9 from v18 2 to v19 4 w=50;
CHANNEL cc10 from v19 2 to v20 4 w=50;
CHANNEL cc11 from v20 2 to v21 4 w=50;
CHANNEL cc12 from v21 2 to cpb2 3 w=50;

NET n4 from cpb1 4 to v22 3, v23 3, v24 3 channelWidth=50;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/grid_4_mixer_device.eps.png" width="500">  
##Design File: 
 [ **hmux01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/hmux01.uf) 
``` 
DEVICE hmux01

LAYER FLOW
H MUX m1 1 to 8 spacing=1000 flowChannelWidth=100 controlChannelWidth=20;
PORT p1 r=200;

CHANNEL c1 from p1 3 to m1 1 w=100;
END LAYER

LAYER CONTROL

PORT cp1, cp2, cp3, cp4, cp5, cp6 r=200;

CHANNEL cc1 from cp1 1 to m1 2 w=20;
CHANNEL cc2 from cp2 3 to m1 3 w=20;
CHANNEL cc3 from cp3 1 to m1 4 w=20;
CHANNEL cc4 from cp4 3 to m1 5 w=20;
CHANNEL cc5 from cp5 1 to m1 6 w=20;
CHANNEL cc6 from cp6 3 to m1 7 w=20;

END LAYER



``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/hmux01_device.eps.png" width="500">  
##Design File: 
 [ **logic_test_01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/logic_test_01.uf) 
``` 
DEVICE logic_test_01

LAYER FLOW

LOGIC ARRAY la flowChannelWidth=100 controlChannelWidth=50 chamberLength=200 chamberWidth=200 r=200;

END LAYER



``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/logic_test_01_device.eps.png" width="500">  
##Design File: 
 [ **logic_test_02.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/logic_test_02.uf) 
``` 
DEVICE logic_test_02

LAYER FLOW

LOGIC ARRAY la flowChannelWidth=100 controlChannelWidth=20 chamberLength=100 chamberWidth=100 r=100;
H MUX m1 1 to 8 spacing=1500 flowChannelWidth=100 controlChannelWidth=20;
NODE n1;

CHANNEL c0 from m1 1 to n1 4 w=100;
CHANNEL c1 from n1 2 to la 3 w=100;
CHANNEL c2 from n1 3 to la 2 w=100;
CHANNEL c3 from n1 1 to la 1 w=100;

END LAYER

LAYER CONTROL
H BANK b4 of 5 PORT r=100 dir=DOWN spacing=1500 channelWidth=20;
H BANK b5 of 4 PORT r=100 dir=UP spacing=1500 channelWidth=20;

CHANNEL cc21 from b4 1 to m1 2 w=20;
CHANNEL cc22 from b5 1 to m1 3 w=20;
CHANNEL cc23 from b4 2 to m1 4 w=20;
CHANNEL cc24 from b5 2 to m1 5 w=20;
CHANNEL cc25 from b4 3 to m1 6 w=20;
CHANNEL cc26 from b5 3 to m1 7 w=20;

CHANNEL cca from la 24 to b4 4 w=20;
CHANNEL ccb from la 25 to b4 5 w=20;
CHANNEL ccc from la 26 to b5 4 w=20;


H BANK b1 of 5 PORT r=100 dir=DOWN spacing=1500 channelWidth=20;
H BANK b3 of 5 PORT r=100 dir=UP spacing=1500 channelWidth=20;
V BANK b2 of 10 PORT r=100 dir=LEFT spacing=1500 channelWidth=20;

CHANNEL cc1 from b1 1 to la 4 w=20;
CHANNEL cc2 from b1 2 to la 5 w=20;
CHANNEL cc3 from b1 3 to la 6 w=20;
CHANNEL cc4 from b1 4 to la 7 w=20;
CHANNEL cc5 from b1 5 to la 8 w=20;
CHANNEL cc6 from b2 1 to la 9 w=20;
CHANNEL cc15 from b2 10 to la 18 w=20;
CHANNEL cc7 from b2 2 to la 10 w=20;
CHANNEL cc14 from b2 9 to la 17 w=20;
CHANNEL cc8 from b2 3 to la 11 w=20;
CHANNEL cc13 from b2 8 to la 16 w=20;
CHANNEL cc9 from b2 4 to la 12 w=20;
CHANNEL cc12 from b2 7 to la 15 w=20;
CHANNEL cc10 from b2 5 to la 13 w=20;
CHANNEL cc11 from b2 6 to la 14 w=20;
CHANNEL cc16 from b3 1 to la 19 w=20;
CHANNEL cc17 from b3 2 to la 20 w=20;
CHANNEL cc18 from b3 3 to la 21 w=20;
CHANNEL cc19 from b3 4 to la 22 w=20;
CHANNEL cc20 from b3 5 to la 23 w=20;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/logic_test_02_device.eps.png" width="500">  
##Design File: 
 [ **logic_test_03.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/logic_test_03.uf) 
``` 
DEVICE logic_test_03

LAYER FLOW

LOGIC ARRAY la flowChannelWidth=100 controlChannelWidth=20 chamberLength=100 chamberWidth=100 r=100;
V BANK b1 of 8 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
H IN MUX m1 8 to 1 r=100 flowChannelWidth=100 controlChannelWidth=20;


NODE n1;

CHANNEL c0 from m1 1 to n1 4 w=100;
CHANNEL c1 from n1 2 to la 3 w=100;
CHANNEL c2 from n1 3 to la 2 w=100;
CHANNEL c3 from la 1 to n1 1 w=100;

END LAYER

LAYER CONTROL
H BANK b4 of 5 PORT r=100 dir=DOWN channelWidth=20;
H BANK b5 of 4 PORT r=100 dir=UP channelWidth=20;

CHANNEL cc21 from b4 1 to m1 2 w=20;
CHANNEL cc22 from b5 1 to m1 3 w=20;
CHANNEL cc23 from b4 2 to m1 4 w=20;
CHANNEL cc24 from b5 2 to m1 5 w=20;
CHANNEL cc25 from b4 3 to m1 6 w=20;
CHANNEL cc26 from b5 3 to m1 7 w=20;

CHANNEL cca from la 24 to b4 4 w=20;
CHANNEL ccb from la 25 to b4 5 w=20;
CHANNEL ccc from la 26 to b5 4 w=20;


H BANK b1 of 5 PORT r=100 dir=DOWN channelWidth=20;
H BANK b3 of 5 PORT r=100 dir=UP channelWidth=20;
V BANK b2 of 10 PORT r=100 dir=LEFT channelWidth=20;

CHANNEL cc10 from la 13 to b2 5 w=20;
CHANNEL cc11 from la 14 to b2 6 w=20;
CHANNEL cc9 from la 12 to b2 4 w=20;
CHANNEL cc12 from la 15 to b2 7 w=20;
CHANNEL cc8 from la 11 to b2 3 w=20;
CHANNEL cc13 from la 16 to b2 8 w=20;
CHANNEL cc7 from la 10 to b2 2 w=20;
CHANNEL cc14 from la 17 to b2 9 w=20;
CHANNEL cc6 from la 9 to b2 1 w=20;
CHANNEL cc15 from la 18 to b2 10 w=20;

CHANNEL cc1 from b1 1 to la 4 w=20;
CHANNEL cc5 from b1 5 to la 8 w=20;
CHANNEL cc2 from b1 2 to la 5 w=20;
CHANNEL cc4 from b1 4 to la 7 w=20;
CHANNEL cc3 from b1 3 to la 6 w=20;


CHANNEL cc16 from b3 1 to la 19 w=20;
CHANNEL cc17 from b3 2 to la 20 w=20;
CHANNEL cc18 from b3 3 to la 21 w=20;
CHANNEL cc19 from b3 4 to la 22 w=20;
CHANNEL cc20 from b3 5 to la 23 w=20;
END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/logic_test_03_device.eps.png" width="500">  
##Design File: 
 [ **mux8.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/mux8.uf) 
``` 
DEVICE mux8

LAYER FLOW
H BANK b1 of 8 PORT r=100 dir=DOWN spacing=1200 channelWidth=100;
H MUX m0 8 to 1 spacing=1200 flowChannelWidth=100 controlChannelWidth=50;
PORT p1 r=100;
CHANNEL ca from b1 1 to m0 1 w=100;
CHANNEL cb from b1 2 to m0 2 w=100;
CHANNEL cc from b1 3 to m0 3 w=100;
CHANNEL cd from b1 4 to m0 4 w=100;
CHANNEL ce from b1 5 to m0 5 w=100;
CHANNEL cf from b1 6 to m0 6 w=100;
CHANNEL cg from b1 7 to m0 7 w=100;
CHANNEL ch from b1 8 to m0 8 w=100;
CHANNEL c1 from m0 9 to p1 1 w=100;
END LAYER

LAYER CONTROL
V BANK cb3 of 3 PORT r=100 dir=RIGHT spacing=1200 channelWidth=50;
V BANK cb4 of 3 PORT r=100 dir=LEFT spacing=1200 channelWidth=50;
CHANNEL cc57 from m0 10 to cb3 1 w=50;
CHANNEL cc58 from m0 12 to cb3 2 w=50;
CHANNEL cc59 from m0 14 to cb3 3 w=50;
CHANNEL cc60 from m0 11 to cb4 1 w=50;
CHANNEL cc61 from m0 13 to cb4 2 w=50;
CHANNEL cc62 from m0 15 to cb4 3 w=50;
END LAYER
``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/mux8_device.eps.png" width="500">  
##Design File: 
 [ **net_multi_test.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_multi_test.uf) 
``` 
DEVICE net_multi_test

LAYER FLOW
V BANK b1 of 3 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
NODE n1, n2, n3;

CHANNEL c1 from b1 1 to n1 4 w=100;
CHANNEL c2 from b1 2 to n2 4 w=100;
CHANNEL c3 from b1 3 to n3 4 w=100;

CHANNEL c9 from n1 3 to n2 1 w=100;
CHANNEL c10 from n2 3 to n3 1 w=100;

END LAYER

LAYER CONTROL
PORT cp1, cp2 r=100;

VALVE v10 on c9 w=200 l=100;
VALVE v11 on c10 w=200 l=100;

NET from cp1 1 to v11 2, v10 2 channelWidth=50;

NET from cp2 1 to v11 4, v10 4 channelWidth=50;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_multi_test_device.eps.png" width="500">  
##Design File: 
 [ **net_test.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_test.uf) 
``` 
DEVICE net_test

LAYER FLOW
PORT p1, p2 r=100;
V LONG CELL TRAP ct1 numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=50 channelWidth=100;

CHANNEL c1 from p1 3 to ct1 1 w=100;
CHANNEL c2 from ct1 2 to p2 1 w=100;

END LAYER

LAYER CONTROL
PORT p3 r=100;
VALVE v1 on c1 w=300 l=100;
VALVE v2 on c2 w=300 l=100;
NET net1 from p3 1 to v1 4, v2 4 channelWidth=50;
END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_test_device.eps.png" width="500">  
##Design File: 
 [ **net_test_2.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_test_2.uf) 
``` 
DEVICE net_test_2

LAYER FLOW
END LAYER

LAYER CONTROL
PORT p1, p2, p3 r=100;
NET from p3 1 to p1 4, p2 4 channelWidth=50;
END LAYER


``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_test_2_device.eps.png" width="500">  
##Design File: 
 [ **net_valve_test.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_valve_test.uf) 
``` 
DEVICE net_valve_test

LAYER FLOW
V BANK b1 of 8 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
H MUX m2 2 to 1 spacing=1500 flowChannelWidth=100 controlChannelWidth=20;
H BANK b3 of 2 PORT r=100 dir=DOWN spacing=1500 channelWidth=100;
NODE n1, n2, n3, n4, n5, n6, n7, n8;

CHANNEL c1 from b1 1 to n1 4 w=100;
CHANNEL c2 from b1 2 to n2 4 w=100;
CHANNEL c3 from b1 3 to n3 4 w=100;
CHANNEL c4 from b1 4 to n4 4 w=100;
CHANNEL c5 from b1 5 to n5 4 w=100;
CHANNEL c6 from b1 6 to n6 4 w=100;
CHANNEL c7 from b1 7 to n7 4 w=100;
CHANNEL c8 from b1 8 to n8 4 w=100;

CHANNEL c9 from n1 3 to n2 1 w=100;
CHANNEL c10 from n2 3 to n3 1 w=100;
CHANNEL c11 from n3 3 to n4 1 w=100;
CHANNEL c12 from n4 3 to n5 1 w=100;
CHANNEL c13 from n5 3 to n6 1 w=100;
CHANNEL c14 from n6 3 to n7 1 w=100;
CHANNEL c15 from n7 3 to n8 1 w=100;

CHANNEL c49 from n1 1 to m2 3 w=100;
CHANNEL c50 from b3 1 to m2 1 w=100;
CHANNEL c51 from b3 2 to m2 2 w=100;

END LAYER

LAYER CONTROL
PORT cp1, cp2, cp4 r=100;

CHANNEL cm1 from cp1 2 to m2 4 w=50;
CHANNEL cm2 from cp2 3 to m2 5 w=50;


VALVE v9 on c49 w=200 l=100;
VALVE v10 on c9 w=200 l=100;
VALVE v11 on c10 w=200 l=100;
VALVE v12 on c11 w=200 l=100;
VALVE v13 on c12 w=200 l=100;
VALVE v14 on c13 w=200 l=100;
VALVE v15 on c14 w=200 l=100;
VALVE v16 on c15 w=200 l=100;
NET from cp4 1 to v16 4, v10 4, v11 4, v12 4, v13 4, v14 4, v15 4, v9 4 channelWidth=50;


END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/net_valve_test_device.eps.png" width="500">  
##Design File: 
 [ **node_test_01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/node_test_01.uf) 
``` 
DEVICE node_test_01

LAYER FLOW

H IN MUX m1 of 8 PORT r=100 flowChannelWidth=100 controlChannelWidth=20;
NODE n1;
PORT p1, p2, p3 r=100;

CHANNEL c0 from m1 1 to n1 4 w=100;
CHANNEL c1 from n1 2 to p1 4 w=100;
CHANNEL c2 from n1 3 to p2 4 w=100;
CHANNEL c3 from n1 1 to p3 4 w=100;

END LAYER

LAYER CONTROL

VALVE v1 on c1 w=100 l=200;
VALVE v2 on c3 w=200 l=100;
VALVE v3 on c2 w=200 l=100;
PORT cp1, cp2, cp3 r=100;

CHANNEL cca from cp1 3 to v1 1 w=20;
CHANNEL ccb from cp2 1 to v3 4 w=20;
CHANNEL ccc from cp3 3 to v2 4 w=20;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/node_test_01_device.eps.png" width="500">  
##Design File: 
 [ **portbank01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/portbank01.uf) 
``` 
DEVICE portbank01

LAYER FLOW

H BANK bank01 of 8 PORT r=100 dir=DOWN spacing=200 channelWidth=100;

END LAYER

LAYER CONTROL

H BANK bank02 of 8 PORT r=100 dir=UP spacing=200 channelWidth=100;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/portbank01_device.eps.png" width="500">  
##Design File: 
 [ **super_mux_01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/super_mux_01.uf) 
``` 
DEVICE super_mux

LAYER FLOW
V TREE m1 8 to 1 spacing=1500 flowChannelWidth=100 controlChannelWidth=20;
V BANK b2 of 8 CELL TRAP numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=30 spacing=1500 channelWidth=100;
PORT p1, p2 r=100;
NODE n9, n10, n11, n12, n13, n14, n15, n16;

CHANNEL c24 from b2 9 to n9 4 w=100;
CHANNEL c25 from b2 10 to n10 4 w=100;
CHANNEL c26 from b2 11 to n11 4 w=100;
CHANNEL c27 from b2 12 to n12 4 w=100;
CHANNEL c28 from b2 13 to n13 4 w=100;
CHANNEL c29 from b2 14 to n14 4 w=100;
CHANNEL c30 from b2 15 to n15 4 w=100;
CHANNEL c31 from b2 16 to n16 4 w=100;

CHANNEL c32 from n9 3 to n10 1 w=100;
CHANNEL c33 from n10 3 to n11 1 w=100;
CHANNEL c34 from n11 3 to n12 1 w=100;
CHANNEL c35 from n12 3 to n13 1 w=100;
CHANNEL c36 from n13 3 to n14 1 w=100;
CHANNEL c37 from n14 3 to n15 1 w=100;
CHANNEL c38 from n15 3 to n16 1 w=100;
CHANNEL c39 from n16 3 to p2 1 w=100;

CHANNEL c40 from n9 2 to m1 1 w=100;
CHANNEL c41 from n10 2 to m1 2 w=100;
CHANNEL c42 from n11 2 to m1 3 w=100;
CHANNEL c43 from n12 2 to m1 4 w=100;
CHANNEL c44 from n13 2 to m1 5 w=100;
CHANNEL c45 from n14 2 to m1 6 w=100;
CHANNEL c46 from n15 2 to m1 7 w=100;
CHANNEL c47 from n16 2 to m1 8 w=100;

CHANNEL c48 from m1 9 to p1 4 w=100;

END LAYER

LAYER CONTROL
PORT cp5, cp6 r=100;
NODE cn9, cn10, cn11, cn12, cn13, cn14, cn15, cn16;

VALVE v17 on c32 w=200 l=100;
VALVE v18 on c33 w=200 l=100;
VALVE v19 on c34 w=200 l=100;
VALVE v20 on c35 w=200 l=100;
VALVE v21 on c36 w=200 l=100;
VALVE v22 on c37 w=200 l=100;
VALVE v23 on c38 w=200 l=100;
VALVE v24 on c39 w=200 l=100;
CHANNEL cc25 from v17 4 to cn9 2 w=20;
CHANNEL cc26 from v18 4 to cn10 2 w=20;
CHANNEL cc27 from v19 4 to cn11 2 w=20;
CHANNEL cc28 from v20 4 to cn12 2 w=20;
CHANNEL cc29 from v21 4 to cn13 2 w=20;
CHANNEL cc30 from v22 4 to cn14 2 w=20;
CHANNEL cc31 from v23 4 to cn15 2 w=20;
CHANNEL cc32 from v24 4 to cn16 2 w=20;
CHANNEL cc33 from cn9 3 to cn10 1 w=20;
CHANNEL cc34 from cn10 3 to cn11 1 w=20;
CHANNEL cc35 from cn11 3 to cn12 1 w=20;
CHANNEL cc36 from cn12 3 to cn13 1 w=20;
CHANNEL cc37 from cn13 3 to cn14 1 w=20;
CHANNEL cc38 from cn14 3 to cn15 1 w=20;
CHANNEL cc39 from cn15 3 to cn16 1 w=20;
CHANNEL cc40 from cn16 3 to cp5 1 w=20;

VALVE v25 on c40 w=100 l=200;
VALVE v26 on c41 w=100 l=200;
VALVE v27 on c42 w=100 l=200;
VALVE v28 on c43 w=100 l=200;
VALVE v29 on c44 w=100 l=200;
VALVE v30 on c45 w=100 l=200;
VALVE v31 on c46 w=100 l=200;
VALVE v32 on c47 w=100 l=200;
CHANNEL cc41 from v25 3 to v26 1 w=20;
CHANNEL cc42 from v26 3 to v27 1 w=20;
CHANNEL cc43 from v27 3 to v28 1 w=20;
CHANNEL cc44 from v28 3 to v29 1 w=20;
CHANNEL cc45 from v29 3 to v30 1 w=20;
CHANNEL cc46 from v30 3 to v31 1 w=20;
CHANNEL cc47 from v31 3 to v32 1 w=20;
CHANNEL cc48 from v25 1 to cp6 3 w=20;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/super_mux_01_device.eps.png" width="500">  
##Design File: 
 [ **super_mux_03.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/super_mux_03.uf) 
``` 
DEVICE super_mux

LAYER FLOW
V BANK b1 of 8 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
V BANK b2 of 8 CELL TRAP numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=30 spacing=1500 channelWidth=100;
V TREE m1 8 to 1 spacing=1500 flowChannelWidth=100 controlChannelWidth=20;
H MUX m2 2 to 1 spacing=1500 flowChannelWidth=100 controlChannelWidth=20;
H BANK b3 of 2 PORT r=100 dir=DOWN spacing=1500 channelWidth=100;
PORT p1, p2 r=100;
NODE n1, n2, n3, n4, n5, n6, n7, n8, n9, n10, n11, n12, n13, n14, n15, n16;

CHANNEL c1 from b1 1 to n1 4 w=100;
CHANNEL c2 from b1 2 to n2 4 w=100;
CHANNEL c3 from b1 3 to n3 4 w=100;
CHANNEL c4 from b1 4 to n4 4 w=100;
CHANNEL c5 from b1 5 to n5 4 w=100;
CHANNEL c6 from b1 6 to n6 4 w=100;
CHANNEL c7 from b1 7 to n7 4 w=100;
CHANNEL c8 from b1 8 to n8 4 w=100;

CHANNEL c9 from n1 3 to n2 1 w=100;
CHANNEL c10 from n2 3 to n3 1 w=100;
CHANNEL c11 from n3 3 to n4 1 w=100;
CHANNEL c12 from n4 3 to n5 1 w=100;
CHANNEL c13 from n5 3 to n6 1 w=100;
CHANNEL c14 from n6 3 to n7 1 w=100;
CHANNEL c15 from n7 3 to n8 1 w=100;

CHANNEL c16 from n1 2 to b2 1 w=100;
CHANNEL c17 from n2 2 to b2 2 w=100;
CHANNEL c18 from n3 2 to b2 3 w=100;
CHANNEL c19 from n4 2 to b2 4 w=100;
CHANNEL c20 from n5 2 to b2 5 w=100;
CHANNEL c21 from n6 2 to b2 6 w=100;
CHANNEL c22 from n7 2 to b2 7 w=100;
CHANNEL c23 from n8 2 to b2 8 w=100;

CHANNEL c24 from b2 9 to n9 4 w=100;
CHANNEL c25 from b2 10 to n10 4 w=100;
CHANNEL c26 from b2 11 to n11 4 w=100;
CHANNEL c27 from b2 12 to n12 4 w=100;
CHANNEL c28 from b2 13 to n13 4 w=100;
CHANNEL c29 from b2 14 to n14 4 w=100;
CHANNEL c30 from b2 15 to n15 4 w=100;
CHANNEL c31 from b2 16 to n16 4 w=100;

CHANNEL c32 from n9 3 to n10 1 w=100;
CHANNEL c33 from n10 3 to n11 1 w=100;
CHANNEL c34 from n11 3 to n12 1 w=100;
CHANNEL c35 from n12 3 to n13 1 w=100;
CHANNEL c36 from n13 3 to n14 1 w=100;
CHANNEL c37 from n14 3 to n15 1 w=100;
CHANNEL c38 from n15 3 to n16 1 w=100;
CHANNEL c39 from n16 3 to p1 1 w=100;

CHANNEL c40 from n9 2 to m1 1 w=100;
CHANNEL c41 from n10 2 to m1 2 w=100;
CHANNEL c42 from n11 2 to m1 3 w=100;
CHANNEL c43 from n12 2 to m1 4 w=100;
CHANNEL c44 from n13 2 to m1 5 w=100;
CHANNEL c45 from n14 2 to m1 6 w=100;
CHANNEL c46 from n15 2 to m1 7 w=100;
CHANNEL c47 from n16 2 to m1 8 w=100;

CHANNEL c48 from m1 9 to p2 4 w=100;

CHANNEL c49 from n1 1 to m2 3 w=100;
CHANNEL c50 from b3 1 to m2 1 w=100;
CHANNEL c51 from b3 2 to m2 2 w=100;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/super_mux_03_device.eps.png" width="500">  
##Design File: 
 [ **test.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test.uf) 
``` 
DEVICE test

LAYER FLOW

PORT p1,p2,p3 r=100;
CHANNEL c1 from p1 2 to p2 4 w=100;
CHANNEL c2 from p2 3 to p3 1 w=100;

END LAYER
``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test_device.eps.png" width="500">  
##Design File: 
 [ **test01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test01.uf) 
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

#p1 SET X 2000 SET Y 0;
#p2 SET X 2000 SET Y 10000;
#n1 SET X 2500 SET Y 5000;
#ct1 SET X 3500 SET Y 4250;
#p3 SET X 12000 SET Y 4500;

END LAYER

LAYER CONTROL
PORT cp1, cp2 r=500;
VALVE v1 on c1 w=1000 l=500;
VALVE v2 on c2 w=1000 l=500;
CHANNEL c5 from cp1 2 to v1 4 w=500;
CHANNEL c6 from cp2 2 to v2 4 w=500;

#cp1 SET X 0 SET Y 3500;
#cp2 SET X 0 SET Y 6000;
#v1 SET X 2000 SET Y 3750;
#v2 SET X 2000 SET Y 6250;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test01_device.eps.png" width="500">  
##Design File: 
 [ **test02.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test02.uf) 
``` 
DEVICE test02

LAYER FLOW

PORT p1, p2, p3, p4 r=500;
SQUARE CELL TRAP ct1 chamberWidth=500 chamberLength=500 channelWidth=500;

CHANNEL c1 from p1 3 to ct1 1 w=500;
CHANNEL c2 from p2 4 to ct1 2 w=500;
CHANNEL c3 from p3 1 to ct1 3 w=500;
CHANNEL c4 from p4 2 to ct1 4 w=500;

ct1 SET X 4250 SET Y 4250;
p1 SET X 4500 SET Y 0;
p3 SET X 4500 SET Y 9000;
p2 SET X 9000 SET Y 4500;
p4 SET X 0 SET Y 4500;

END LAYER

LAYER CONTROL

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


END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test02_device.eps.png" width="500">  
##Design File: 
 [ **test03.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test03.uf) 
``` 
DEVICE test03

LAYER FLOW
PORT p1, p2, p3 r=500;
NODE n1;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=500 chamberLength=500 chamberSpacing=100 channelWidth=500;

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
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test03_device.eps.png" width="500">  
##Design File: 
 [ **test04.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test04.uf) 
``` 
DEVICE test04

LAYER FLOW

PORT p1, p2, p3 r=500;
NODE n1;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=500 chamberLength=500  chamberSpacing=100 channelWidth=500;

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
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test04_device.eps.png" width="500">  
##Design File: 
 [ **test05.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test05.uf) 
``` 
DEVICE test05

LAYER FLOW
PORT p1, p2 r=100;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=50 channelWidth=100 ;

CHANNEL c1 from p1 2 to ct1 1 w=100;
CHANNEL c2 from ct1 2 to p2 4 w=100;


END LAYER


``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test05_device.eps.png" width="500">  
##Design File: 
 [ **test06.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test06.uf) 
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
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test06_device.eps.png" width="500">  
##Design File: 
 [ **test_chambers.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test_chambers.uf) 
``` 
DEVICE test_chambers_01 of MLSI;

LAYER flow of P;
PORT p1, p2, p3, p4, p5, p6, p7, p8 r=100;
SQUARE CELL TRAP ct1, ct2, ct3, ct4 channelWidth=100 chamberLength=100 chamberWidth=100;
NODE n1, n2, n3, n4, n5;

CHANNEL c1 from p1 2 to ct1 4 w=50;
CHANNEL c2 from p2 3 to ct1 1 w=50;
CHANNEL c3 from p3 3 to ct2 1 w=50;
CHANNEL c4 from p4 4 to ct2 2 w=50;
CHANNEL c5 from p5 4 to ct3 2 w=50;
CHANNEL c6 from p6 1 to ct3 3 w=50;
CHANNEL c7 from p7 1 to ct4 3 w=50;
CHANNEL c8 from p8 2 to ct4 4 w=50;

CHANNEL c9 from n5 1 to n1 3 w=50;
CHANNEL c10 from n5 2 to n2 4 w=50;
CHANNEL c11 from n5 3 to n3 1 w=50;
CHANNEL c12 from n5 4 to n4 2 w=50;
CHANNEL c13 from n1 4 to ct1 2 w=50;
CHANNEL c14 from n1 2 to ct2 4 w=50;
CHANNEL c15 from n2 1 to ct2 3 w=50;
CHANNEL c16 from n2 3 to ct3 1 w=50;
CHANNEL c17 from n3 2 to ct3 4 w=50;
CHANNEL c19 from n3 4 to ct4 2 w=50;
CHANNEL c19 from n4 3 to ct4 1 w=50;
CHANNEL c20 from n4 1 to ct1 3 w=50;

END LAYER;

LAYER control of N;
PORT cp1, cp2, cp3, cp4, cp5, cp6, cp7, cp8, cp9, cp10, cp11, cp12, cp15, cp16, cp17, cp18 r=100;
VALVE v1 on c1 w=100 l=200;
VALVE v2 on c2 w=100 l=200;
VALVE v3 on c3 w=100 l=200;
VALVE v4 on c4 w=100 l=200;
VALVE v5 on c9 w=100 l=200;
VALVE v6 on c10 w=100 l=200;
CHANNEL c14 from cp1 3 to v1 1 w=50;
CHANNEL c15 from v1 3 to v3 1 w=50;
CHANNEL c16 from cp2 1 to v4 3 w=50
CHANNEL c17 from v4 1 to v2 3 w=50;
CHANNEL c18 from cp3 3 to v5 1 w=50;
CHANNEL c19 from cp4 1 to v6 3 w=50;

END LAYER;

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test_chambers_device.eps.png" width="500">  
##Design File: 
 [ **test_mux_01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test_mux_01.uf) 
``` 
DEVICE test_mux_01 of MLSI;

LAYER flow of P;
PORT p1, p2, p3, p4, p5 r=100;
NODE n1, n2, n3, n4, n5, n6, n7, n8, n9;

CHANNEL c1 from p1 2 to n1 4 w=100;
CHANNEL c2 from p2 2 to n3 4 w=100;
CHANNEL c3 from p3 2 to n4 4 w=100;
CHANNEL c4 from p4 2 to n6 4 w=100;
CHANNEL c5 from n1 3 to n2 1 w=100;
CHANNEL c6 from n3 1 to n2 3 w=100;
CHANNEL c7 from n4 3 to n5 1 w=100;
CHANNEL c8 from n6 1 to n5 3 w=100;
CHANNEL c9 from n2 2 to n7 4 w=100;
CHANNEL c10 from n5 2 to n9 4 w=100;
CHANNEL c11 from n7 3 to n8 1 w=100;
CHANNEL c12 from n9 1 to n8 3 w=100;
CHANNEL c13 from n8 2 to p5 4 w=100;

END LAYER;

LAYER control of N;
PORT cp1, cp2, cp3, cp4 r=100;
VALVE v1 on c1 w=100 l=200;
VALVE v2 on c2 w=100 l=200;
VALVE v3 on c3 w=100 l=200;
VALVE v4 on c4 w=100 l=200;
VALVE v5 on c9 w=100 l=200;
VALVE v6 on c10 w=100 l=200;
CHANNEL c14 from cp1 3 to v1 1 w=50;
CHANNEL c15 from v1 3 to v3 1 w=50;
CHANNEL c16 from cp2 1 to v4 3 w=50;
CHANNEL c17 from v4 1 to v2 3 w=50;
CHANNEL c18 from cp3 3 to v5 1 w=50;
CHANNEL c19 from cp4 1 to v6 3 w=50;

END LAYER;

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test_mux_01_device.eps.png" width="500">  
##Design File: 
 [ **test_mux_02.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test_mux_02.uf) 
``` 
DEVICE test_mux_02 of MLSI;

LAYER flow of P;
PORT p1, p2, p3, p4, p5 r=100;
NODE n1, n2, n3, n4, n5, n6, n7, n8, n9;

CHANNEL c13 from n8 2 to p5 4 w=100;
CHANNEL c11 from n7 3 to n8 1 w=100;
CHANNEL c12 from n9 1 to n8 3 w=100;
CHANNEL c9 from n2 2 to n7 4 w=100;
CHANNEL c10 from n5 2 to n9 4 w=100;
CHANNEL c5 from n1 3 to n2 1 w=100;
CHANNEL c6 from n3 1 to n2 3 w=100;
CHANNEL c7 from n4 3 to n5 1 w=100;
CHANNEL c8 from n6 1 to n5 3 w=100;

CHANNEL c1 from p1 2 to n1 4 w=100;
CHANNEL c2 from p2 2 to n3 4 w=100;
CHANNEL c3 from p3 2 to n4 4 w=100;
CHANNEL c4 from p4 2 to n6 4 w=100;




END LAYER;


``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/test_mux_02_device.eps.png" width="500">  
##Design File: 
 [ **transposer.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/transposer.uf) 
``` 
3D DEVICE transposer_3d

LAYER FLOW
TRANSPOSER t1 valveRadius=1000 valveGap=400 flowChannelWidth=800 controlChannelWidth=800;
END LAYER

LAYER CONTROL
END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/transposer_device.eps.png" width="500">  
##Design File: 
 [ **transposer_test.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/transposer_test.uf) 
``` 
3D DEVICE transposer_test

LAYER FLOW

PORT p1, p2, p3, p4 r=500;
NODE n1, n2, n3, n4;
VIA v1, v2;
H 3DVALVE v3d1 radius=500 gap=200;
V 3DVALVE v3d2 radius=500 gap=200;
V 3DVALVE v3d3 radius=500 gap=200;
V 3DVALVE v3d4 radius=500 gap=200;
V 3DVALVE v3d5 radius=500 gap=200;
H 3DVALVE v3d6 radius=500 gap=200;

CHANNEL c1 from p1 2 to n1 4 w=500;
CHANNEL c2 from n1 2 to v3d1 4 w=500;
CHANNEL c3 from v3d1 2 to n2 4 w=500;
CHANNEL c4 from n2 2 to p2 4 w=500;

CHANNEL c5 from p3 2 to n3 4 w=500;
CHANNEL c6 from n3 2 to v3d6 4 w=500;
CHANNEL c7 from v3d6 2 to n4 4 w=500;
CHANNEL c8 from n4 2 to p4 4 w=500;

CHANNEL c9 from n1 3 to v3d2 1 w=500;
CHANNEL c10 from v3d2 3 to v3d5 1 w=500;
CHANNEL c11 from v3d5 3 to n4 1 w=500;

CHANNEL c12 from n2 3 to v3d3 1 w=500;
CHANNEL c13 from v3d3 3 to v2 1 w=500;
CHANNEL c14 from n3 1 to v3d4 3 w=500;
CHANNEL c15 from v3d4 1 to v1 3 w=500;

END LAYER

LAYER CONTROL
PORT cp1, cp2 r=500;

NET n1 from cp1 4 to v3d1 1, v3d6 3 channelWidth=500;
NET n2 from cp2 4 to v3d3 2, v3d5 2 channelWidth=500;
CHANNEL cc1 from v3d2 2 to v3d4 4 w=500;
CHANNEL cc2 from v3d4 2 to v3d5 4 w=500;
CHANNEL cc3 from v1 6 to v2 8 w=500;
END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/transposer_test_device.eps.png" width="500">  
##Design File: 
 [ **tree_test_01.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/tree_test_01.uf) 
``` 
DEVICE tree_test_01

LAYER FLOW

V BANK b0 of 8 PORT r=100 dir=RIGHT channelWidth=100;
H IN TREE ct0 of 8 LONG CELL TRAP numChambers=10 chamberLength=100 chamberWidth=100 chamberSpacing=30 flowChannelWidth=100 controlChannelWidth=20;
PORT p0 r=100;

CHANNEL c0 from ct0 9 to p0 4;
CHANNEL c1 from ct0 1 to b0 1;
CHANNEL c2 from ct0 2 to b0 2;
CHANNEL c3 from ct0 3 to b0 3;
CHANNEL c4 from ct0 4 to b0 4;
CHANNEL c5 from ct0 5 to b0 5;
CHANNEL c6 from ct0 6 to b0 6;
CHANNEL c7 from ct0 7 to b0 7;
CHANNEL c8 from ct0 8 to b0 8;

END LAYER

LAYER CONTROL
END LAYER 

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/tree_test_01_device.eps.png" width="500">  
##Design File: 
 [ **tree_test_02.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/tree_test_02.uf) 
``` 
DEVICE tree_test_01

LAYER FLOW

H IN TREE ct0 of 2 LONG CELL TRAP numChambers=10 chamberLength=100 chamberWidth=100 chamberSpacing=30 flowChannelWidth=100 controlChannelWidth=20;


END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/tree_test_02_device.eps.png" width="500">  
##Design File: 
 [ **tree_valve_test.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/tree_valve_test.uf) 
``` 
DEVICE tree_valve_test

LAYER FLOW
H BANK b1 of 4 PORT r=100 dir=DOWN spacing=1500 channelWidth=100;
H TREE m2 4 to 1 spacing=1000 flowChannelWidth=100 controlChannelWidth=50;

CHANNEL c1 from b1 1 to m2 1 w=100;
CHANNEL c2 from b1 2 to m2 2 w=100;
CHANNEL c3 from b1 3 to m2 3 w=100;
CHANNEL c4 from b1 4 to m2 4 w=100;

END LAYER

LAYER CONTROL
VALVE v1 on c1 w=300 l=100;
VALVE v2 on c2 w=300 l=100;
VALVE v3 on c3 w=300 l=100;
VALVE v4 on c4 w=300 l=100;

CHANNEL cc1 from v1 2 to v2 4 w=50;
CHANNEL cc2 from v2 2 to v3 4 w=50;
CHANNEL cc3 from v3 2 to v4 4 w=50;
END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/tree_valve_test_device.eps.png" width="500">  
##Design File: 
 [ **xing_h.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/xing_h.uf) 
``` 
DEVICE xing_h

LAYER FLOW
V BANK b1 of 3 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
V BANK b2 of 3 PORT r=100 dir=LEFT spacing=1500 channelWidth=100;

NODE n1, n2, n3, n4, n5, n6;

CHANNEL c1 from b1 1 to n1 4 w=100;
CHANNEL c2 from b1 2 to n2 4 w=100;
CHANNEL c3 from b1 3 to n3 4 w=100;
CHANNEL c4 from n1 2 to n4 4 w=100;
CHANNEL c5 from n2 2 to n5 4 w=100;
CHANNEL c6 from n3 2 to n6 4 w=100;
CHANNEL c7 from n4 2 to b2 1 w=100;
CHANNEL c8 from n5 2 to b2 2 w=100;
CHANNEL c9 from n6 2 to b2 3 w=100;
CHANNEL c10 from n1 3 to n2 1 w=100;
CHANNEL c11 from n2 3 to n3 1 w=100;

END LAYER

LAYER CONTROL
PORT cp1 r=100;
NODE cn1, cn2;
VALVE v1 on c10 w=200 l=100;
VALVE v2 on c11 w=200 l=100;

CHANNEL cc1 from v1 2 to cn1 4 w=50;
CHANNEL cc2 from v2 2 to cn2 4 w=50;
CHANNEL cc3 from cn1 3 to cn2 1 w=50;
CHANNEL cc4 from cn2 3 to cp1 1 w=50;
END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/xing_h_device.eps.png" width="500">  
##Design File: 
 [ **xing_v.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/xing_v.uf) 
``` 
DEVICE xing_v

LAYER FLOW
H BANK b1 of 3 PORT r=100 dir=DOWN spacing=1500 channelWidth=100;
H BANK b2 of 3 PORT r=100 dir=UP spacing=1500 channelWidth=100;

NODE n1, n2, n3, n4, n5, n6;

CHANNEL c1 from b1 1 to n1 1 w=100;
CHANNEL c2 from b1 2 to n2 1 w=100;
CHANNEL c3 from b1 3 to n3 1 w=100;
CHANNEL c4 from n1 3 to n4 1 w=100;
CHANNEL c5 from n2 3 to n5 1 w=100;
CHANNEL c6 from n3 3 to n6 1 w=100;
CHANNEL c7 from n4 3 to b2 1 w=100;
CHANNEL c8 from n5 3 to b2 2 w=100;
CHANNEL c9 from n6 3 to b2 3 w=100;
CHANNEL c10 from n1 2 to n2 4 w=100;
CHANNEL c11 from n2 2 to n3 4 w=100;

END LAYER

LAYER CONTROL
PORT cp1 r=100;
NODE cn1, cn2;
VALVE v1 on c10 w=100 l=200;
VALVE v2 on c11 w=100 l=200;

CHANNEL cc1 from v1 3 to cn1 1 w=50;
CHANNEL cc2 from v2 3 to cn2 1 w=50;
CHANNEL cc3 from cn1 2 to cn2 4 w=50;
CHANNEL cc4 from cn2 2 to cp1 4 w=50;

END LAYER
``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Base/xing_v_device.eps.png" width="500">  
