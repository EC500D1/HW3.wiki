This section contains the benchmarks and the generated outputs for the current stable version of Fluigi. 
Intialization file: [ **fluigi.ini** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/fluigi.ini) 
##Design File: 
 [ **flow_focus.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/flow_focus.uf) 
``` 
DEVICE flow_focus

LAYER FLOW

V DROPLET GENERATOR FLOW FOCUS ff radius=100 oilChannelWidth=100 waterChannelWidth=40 angle=30 length=500;
PORT p r=100;
NODE n1;
NODE n2;
CHANNEL c1 from ff 1 to n1 1 w=100;
CHANNEL c2 from n1 3 to n2 1 w=20;
CHANNEL c3 from n2 3 to p 1 w=100;

END LAYER


``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/flow_focus_device.eps.png" width="500">  
##Design File: 
 [ **grad_cells.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/grad_cells.uf) 
``` 
DEVICE grad_cells

LAYER FLOW

V BANK pb1 of 2 PORT r=100 dir=RIGHT spacing=1200 channelWidth=100;
PORT p1 r=100;
NODE n1;
H GRADIENT GENERATOR g 1 to 4 numBends=10 bendSpacing=100 bendLength=500
channelWidth=100;
V MUX m1 1 to 4 spacing=500 flowChannelWidth=100 controlChannelWidth=50;
V TREE t1 4 to 1 spacing=500 flowChannelWidth=100;
V BANK ctb of 4 CELL TRAP numChambers=20 chamberWidth=100 chamberLength=100
chamberSpacing=30 spacing=500 channelWidth=100;
CHANNEL c1 from pb1 1 to n1 1 w=100;
CHANNEL c2 from pb1 2 to n1 3 w=100;
CHANNEL c3 from n1 2 to g 1 w=100;
CHANNEL c4 from g 2 to m1 1 w=100;
CHANNEL c5 from m1 2 to ctb 1 w=100;
CHANNEL c6 from m1 3 to ctb 2 w=100;
CHANNEL c7 from m1 4 to ctb 3 w=100;
CHANNEL c8 from m1 5 to ctb 4 w=100;
CHANNEL c9 from ctb 5 to t1 1 w=100;
CHANNEL c10 from ctb 6 to t1 2 w=100;
CHANNEL c11 from ctb 7 to t1 3 w=100;
CHANNEL c12 from ctb 8 to t1 4 w=100;
CHANNEL c13 from t1 5 to p1 4 w=100;

END LAYER

LAYER CONTROL

H BANK cpb1 of 2 PORT r=100 dir=DOWN spacing=1200 channelWidth=50;
H BANK cpb2 of 2 PORT r=100 dir=UP spacing=1200 channelWidth=50;
CHANNEL cc1 from cpb1 1 to m1 7 w=50;
CHANNEL cc2 from cpb1 2 to m1 9 w=50;
CHANNEL cc3 from cpb2 1 to m1 6 w=50;
CHANNEL cc4 from cpb2 2 to m1 8 w=50;

END LAYER


``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/grad_cells_device.eps.png" width="500">  
##Design File: 
 [ **hasty.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/hasty.uf) 
``` 
DEVICE hasty

LAYER FLOW

PORT p1, p2, p3, p4, p5 r=100;
NODE n1, n2;
V TREE t1 1 to 8 spacing=500 flowChannelWidth=100;
V TREE t2 8 to 1 spacing=500 flowChannelWidth=100;
V BANK b1 of 8 CELL TRAP numChambers=100 chamberWidth=100 chamberLength=100 chamberSpacing=30 spacing=500 channelWidth=100;
CHANNEL c1 from p1 3 to n1 1 w=100;
CHANNEL c2 from p2 2 to n1 4 w=100;
CHANNEL c3 from p3 1 to n1 3 w=100;
CHANNEL c4 from n1 2 to t1 1 w=100;
CHANNEL c5 from t1 2 to b1 1 w=100;
CHANNEL c6 from t1 3 to b1 2 w=100;
CHANNEL c7 from t1 4 to b1 3 w=100;
CHANNEL c8 from t1 5 to b1 4 w=100;
CHANNEL c9 from t1 6 to b1 5 w=100;
CHANNEL c10 from t1 7 to b1 6 w=100;
CHANNEL c11 from t1 8 to b1 7 w=100;
CHANNEL c12 from t1 9 to b1 8 w=100;
CHANNEL c13 from t2 1 to b1 9 w=100;
CHANNEL c14 from t2 2 to b1 10 w=100;
CHANNEL c15 from t2 3 to b1 11 w=100;
CHANNEL c16 from t2 4 to b1 12 w=100;
CHANNEL c17 from t2 5 to b1 13 w=100;
CHANNEL c18 from t2 6 to b1 14 w=100;
CHANNEL c19 from t2 7 to b1 15 w=100;
CHANNEL c20 from t2 8 to b1 16 w=100;
CHANNEL c21 from t2 9 to n2 4 w=100;
CHANNEL c22 from n2 1 to p4 3 w=100;
CHANNEL c23 from n2 3 to p5 1 w=100;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/hasty_device.eps.png" width="500">  
##Design File: 
 [ **logic04.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/logic04.uf) 
``` 
DEVICE logic04

LAYER FLOW

LOGIC ARRAY la flowChannelWidth=100 controlChannelWidth=50 chamberLength=100 chamberWidth=100 r=100;
V BANK b0 of 8 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
V MUX m1 8 to 1 spacing=1500 flowChannelWidth=100 controlChannelWidth=50;
NODE n1;
CHANNEL c0 from m1 9 to n1 4 w=100;
CHANNEL c1 from n1 2 to la 3 w=100;
CHANNEL c2 from n1 3 to la 2 w=100;
CHANNEL c3 from la 1 to n1 1 w=100;
CHANNEL c4 from b0 1 to m1 1 w=100;
CHANNEL c5 from b0 2 to m1 2 w=100;
CHANNEL c6 from b0 3 to m1 3 w=100;
CHANNEL c7 from b0 4 to m1 4 w=100;
CHANNEL c8 from b0 5 to m1 5 w=100;
CHANNEL c9 from b0 6 to m1 6 w=100;
CHANNEL c10 from b0 7 to m1 7 w=100;
CHANNEL c11 from b0 8 to m1 8 w=100;

END LAYER

LAYER CONTROL

H BANK b4 of 5 PORT r=100 dir=DOWN spacing=1200 channelWidth=50;
H BANK b5 of 4 PORT r=100 dir=UP spacing=1200 channelWidth=50;
CHANNEL cc21 from m1 10 to b4 1 w=50;
CHANNEL cc22 from m1 11 to b5 1 w=50;
CHANNEL cc23 from m1 12 to b4 2 w=50;
CHANNEL cc24 from m1 13 to b5 2 w=50;
CHANNEL cc25 from m1 14 to b4 3w=50;
CHANNEL cc26 from m1 15 to b5 3 w=50;
CHANNEL cca from la 24 to b4 4 w=50;
CHANNEL ccb from la 25 to b4 5 w=50;
CHANNEL ccc from la 26 to b5 4 w=50;
H BANK b1 of 5 PORT r=100 dir=DOWN spacing=1200 channelWidth=50;
H BANK b3 of 5 PORT r=100 dir=UP spacing=1200 channelWidth=50;
V BANK b2 of 10 PORT r=100 dir=LEFT spacing=1200 channelWidth=50;
CHANNEL cc10 from la 13 to b2 5 w=50;
CHANNEL cc11 from la 14 to b2 6 w=50;
CHANNEL cc9 from la 12 to b2 4 w=50;
CHANNEL cc12 from la 15 to b2 7 w=50;
CHANNEL cc8 from la 11 to b2 3 w=50;
CHANNEL cc13 from la 16 to b2 8 w=50;
CHANNEL cc7 from la 10 to b2 2 w=50;
CHANNEL cc14 from la 17 to b2 9 w=50;
CHANNEL cc6 from la 9 to b2 1 w=50;
CHANNEL cc15 from la 18 to b2 10 w=50;
CHANNEL cc1 from b1 1 to la 4 w=50;
CHANNEL cc5 from b1 5 to la 8 w=50;
CHANNEL cc2 from b1 2 to la 5 w=50;
CHANNEL cc4 from b1 4 to la 7 w=50;
CHANNEL cc3 from b1 3 to la 6 w=50;
CHANNEL cc16 from b3 1 to la 19 w=50;
CHANNEL cc17 from b3 2 to la 20 w=50;
CHANNEL cc18 from b3 3 to la 21 w=50;
CHANNEL cc19 from b3 4 to la 22 w=50;
CHANNEL cc20 from b3 5 to la 23 w=50;

END LAYER
``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/logic04_device.eps.png" width="500">  
##Design File: 
 [ **multi_input.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/multi_input.uf) 
``` 
DEVICE multi_input

LAYER FLOW

H BANK pb1 of 2 PORT r=100 dir=DOWN spacing=1200 channelWidth=100;
V BANK pb2 of 2 PORT r=100 dir=RIGHT spacing=1200 channelWidth=100;
V BANK pb3 of 2 PORT r=100 dir=LEFT spacing=1200 channelWidth=100;
H MUX m1 2 to 1 spacing=1200 flowChannelWidth=100 controlChannelWidth=50;
V TREE t1 2 to 1 spacing=1200 flowChannelWidth=100;
V TREE t2 1 to 2 spacing=1200 flowChannelWidth=100;
H MIXER x1 numBends=10 bendSpacing=100 bendLength=1000 channelWidth=100;
H MIXER x2 numBends=10 bendSpacing=100 bendLength=1000 channelWidth=100;
PORT p1 r=100;
SQUARE CELL TRAP ct1 chamberWidth=500 chamberLength=500 channelWidth=100;
CHANNEL c1 from pb1 1 to m1 1 w=100;
CHANNEL c2 from pb1 2 to m1 2 w=100;
CHANNEL c3 from m1 3 to ct1 1 w=100;
CHANNEL c4 from pb2 1 to t1 1 w=100;
CHANNEL c5 from pb2 2 to t1 2 w=100;
CHANNEL c6 from t1 3 to x1 1 w=100;
CHANNEL c7 from x1 2 to ct1 4 w=100;
CHANNEL c8 from pb3 1 to t2 2 w=100;
CHANNEL c9 from pb3 2 to t2 3 w=100;
CHANNEL c10 from t2 1 to x2 2 w=100;
CHANNEL c11 from x2 1 to ct1 2 w=100;
CHANNEL c12 from ct1 3 to p1 1 w=100;

END LAYER

LAYER CONTROL

PORT cp1, cp2, cp3, cp4 r=100;
CHANNEL cc1 from cp1 3 to m1 4 w=50;
CHANNEL cc2 from cp2 3 to m1 5 w=50;
VALVE v1 on c7 w=150 l=300;
VALVE v2 on c11 w=150 l=300;
CHANNEL cc3 from cp3 2 to v1 3 w=50;
CHANNEL cc4 from cp4 4 to v2 3 w=50;

END LAYER
``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/multi_input_device.eps.png" width="500">  
##Design File: 
 [ **net_mux.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/net_mux.uf) 
``` 
DEVICE net_mux

LAYER FLOW

V BANK b1 of 8 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
V BANK b2 of 8 CELL TRAP numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=30 spacing=1500 channelWidth=100;
V TREE m1 8 to 1 spacing=1500 flowChannelWidth=100;
H MUX m2 2 to 1 spacing=1500 flowChannelWidth=100 controlChannelWidth=50;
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

LAYER CONTROL

PORT cp1, cp2, cp3, cp4, cp5, cp6 r=100;
CHANNEL cm1 from cp1 2 to m2 4 w=50;
CHANNEL cm2 from cp2 3 to m2 5 w=50;
VALVE v1 on c1 w=150 l=300;
VALVE v2 on c2 w=150 l=300;
VALVE v3 on c3 w=150 l=300;
VALVE v4 on c4 w=150 l=300;
VALVE v5 on c5 w=150 l=300;
VALVE v6 on c6 w=150 l=300;
VALVE v7 on c7 w=150 l=300;
VALVE v8 on c8 w=150 l=300;
CHANNEL cc1 from v1 3 to v2 1 w=50;
CHANNEL cc2 from v2 3 to v3 1 w=50;
CHANNEL cc3 from v3 3 to v4 1 w=50;
CHANNEL cc4 from v4 3 to v5 1 w=50;
CHANNEL cc5 from v5 3 to v6 1 w=50;
CHANNEL cc6 from v6 3 to v7 1 w=50;
CHANNEL cc7 from v7 3 to v8 1 w=50;
CHANNEL cc8 from v8 3 to cp3 1 w=50;
VALVE v9 on c49 w=300 l=150;
VALVE v10 on c9 w=300 l=150;
VALVE v11 on c10 w=300 l=150;
VALVE v12 on c11 w=300 l=150;
VALVE v13 on c12 w=300 l=150;
VALVE v14 on c13 w=300 l=150;
VALVE v15 on c14 w=300 l=150;
VALVE v16 on c15 w=300 l=150;
NET n1 from cp4 1 to v16 4, v10 4, v11 4, v12 4, v13 4, v14 4, v15 4, v9 4 channelWidth=50;
VALVE v17 on c32 w=300 l=150;
VALVE v18 on c33 w=300 l=150;
VALVE v19 on c34 w=300 l=150;
VALVE v20 on c35 w=300 l=150;
VALVE v21 on c36 w=300 l=150;
VALVE v22 on c37 w=300 l=150;
VALVE v23 on c38 w=300 l=150;
VALVE v24 on c39 w=300 l=150;
VALVE v25 on c40 w=150 l=300;
VALVE v26 on c41 w=150 l=300;
VALVE v27 on c42 w=150 l=300;
VALVE v28 on c43 w=150 l=300;
VALVE v29 on c44 w=150 l=300;
VALVE v30 on c45 w=150 l=300;
VALVE v31 on c46 w=150 l=300;
VALVE v32 on c47 w=150 l=300;
CHANNEL cc41 from v25 3 to v26 1 w=50;
CHANNEL cc42 from v26 3 to v27 1 w=50;
CHANNEL cc43 from v27 3 to v28 1 w=50;
CHANNEL cc44 from v28 3 to v29 1 w=50;
CHANNEL cc45 from v29 3 to v30 1 w=50;
CHANNEL cc46 from v30 3 to v31 1 w=50;
CHANNEL cc47 from v31 3 to v32 1 w=50;
CHANNEL cc48 from v25 1 to cp6 4 w=50;
NET n2 from cp5 1 to v24 2, v18 2, v19 2, v20 2, v21 2, v22 2, v23 2, v17 2 channelWidth=50;

END LAYER


``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/net_mux_device.eps.png" width="500">  
##Design File: 
 [ **rotary16.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/rotary16.uf) 
``` 
DEVICE rotary16

LAYER FLOW

H BANK pb1 of 16 PORT r=100 dir=DOWN spacing=1200 channelWidth=100;
H MUX m1 16 to 1 spacing=1200 flowChannelWidth=100 controlChannelWidth=50;
V ROTARY PUMP rp radius=1000 flowChannelWidth=100 controlChannelWidth=50;
H BANK pb2 of 16 PORT r=100 dir=UP spacing=1200 channelWidth=100;
H MUX m2 1 to 16 spacing=1200 flowChannelWidth=100 controlChannelWidth=50;
CHANNEL c1 from pb1 1 to m1 1 w=100;
CHANNEL c2 from pb1 2 to m1 2 w=100;
CHANNEL c3 from pb1 3 to m1 3 w=100;
CHANNEL c4 from pb1 4 to m1 4 w=100;
CHANNEL c5 from pb1 5 to m1 5 w=100;
CHANNEL c6 from pb1 6 to m1 6 w=100;
CHANNEL c7 from pb1 7 to m1 7 w=100;
CHANNEL c8 from pb1 8 to m1 8 w=100;
CHANNEL c9 from pb1 9 to m1 9 w=100;
CHANNEL c10 from pb1 10 to m1 10 w=100;
CHANNEL c11 from pb1 11 to m1 11 w=100;
CHANNEL c12 from pb1 12 to m1 12 w=100;
CHANNEL c13 from pb1 13 to m1 13 w=100;
CHANNEL c14 from pb1 14 to m1 14 w=100;
CHANNEL c15 from pb1 15 to m1 15 w=100;
CHANNEL c16 from pb1 16 to m1 16 w=100;
CHANNEL c17 from m1 17 to rp 1 w=100;
CHANNEL c18 from rp 2 to m2 1 w=100;
CHANNEL c19 from m2 2 to pb2 1 w=100;
CHANNEL c20 from m2 3 to pb2 2 w=100;
CHANNEL c21 from m2 4 to pb2 3 w=100;
CHANNEL c22 from m2 5 to pb2 4 w=100;
CHANNEL c23 from m2 6 to pb2 5 w=100;
CHANNEL c24 from m2 7 to pb2 6 w=100;
CHANNEL c25 from m2 8 to pb2 7 w=100;
CHANNEL c26 from m2 9 to pb2 8 w=100;
CHANNEL c27 from m2 10 to pb2 9 w=100;
CHANNEL c28 from m2 11 to pb2 10 w=100;
CHANNEL c29 from m2 12 to pb2 11 w=100;
CHANNEL c30 from m2 13 to pb2 12 w=100;
CHANNEL c31 from m2 14 to pb2 13 w=100;
CHANNEL c32 from m2 15 to pb2 14 w=100;
CHANNEL c33 from m2 16 to pb2 15 w=100;
CHANNEL c34 from m2 17 to pb2 16 w=100;

END LAYER

LAYER CONTROL

V BANK cpb1 of 4 PORT r=100 dir=RIGHT spacing=1200 channelWidth=100;
V BANK cpb2 of 4 PORT r=100 dir=LEFT spacing=1200 channelWidth=100;
V BANK cpb3 of 2 PORT r=100 dir=RIGHT spacing=1200 channelWidth=100;
V BANK cpb4 of 3 PORT r=100 dir=LEFT spacing=1200 channelWidth=100;
V BANK cpb5 of 4 PORT r=100 dir=RIGHT spacing=1200 channelWidth=100;
V BANK cpb6 of 4 PORT r=100 dir=LEFT spacing=1200 channelWidth=100;
CHANNEL cc1 from m1 18 to cpb1 1 w=50;
CHANNEL cc2 from m1 20 to cpb1 2 w=50;
CHANNEL cc3 from m1 22 to cpb1 3 w=50;
CHANNEL cc4 from m1 24 to cpb1 4 w=50;
CHANNEL cc5 from m1 19 to cpb2 1 w=50;
CHANNEL cc6 from m1 21 to cpb2 2 w=50;
CHANNEL cc7 from m1 23 to cpb2 3 w=50;
CHANNEL cc8 from m1 25 to cpb2 4 w=50;
CHANNEL cc9 from m2 18 to cpb6 1 w=50;
CHANNEL cc10 from m2 20 to cpb6 2 w=50;
CHANNEL cc11 from m2 22 to cpb6 3 w=50;
CHANNEL cc12 from m2 24 to cpb6 4 w=50;
CHANNEL cc13 from m2 19 to cpb5 1 w=50;
CHANNEL cc14 from m2 21 to cpb5 2 w=50;
CHANNEL cc15 from m2 23 to cpb5 3 w=50;
CHANNEL cc16 from m2 25 to cpb5 4 w=50;
CHANNEL cc17 from rp 4 to cpb3 1 w=50;
CHANNEL cc18 from rp 5 to cpb3 2 w=50;
CHANNEL cc19 from rp 3 to cpb4 1 w=50;
CHANNEL cc20 from rp 6 to cpb4 2 w=50;
CHANNEL cc21 from rp 7 to cpb4 3 w=50;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/rotary16_device.eps.png" width="500">  
##Design File: 
 [ **rotary_cells.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/rotary_cells.uf) 
``` 
DEVICE rotary_cells

LAYER FLOW

V MUX m1 4 to 1 spacing=1200 flowChannelWidth=100 controlChannelWidth=50;
V MUX m2 1 to 4 spacing=500 flowChannelWidth=100 controlChannelWidth=50;
V BANK pb1 of 4 PORT r=100 dir=RIGHT spacing=1200 channelWidth=100;
H ROTARY PUMP rp radius=1000 flowChannelWidth=100 controlChannelWidth=50;
V BANK b1 of 4 CELL TRAP numChambers=100 chamberWidth=100 chamberLength=100
chamberSpacing=30 spacing=500 channelWidth=100;
V TREE t1 4 to 1 spacing=500 flowChannelWidth=100;
PORT p1 r=100;
CHANNEL c1 from pb1 1 to m1 1 w=100;
CHANNEL c2 from pb1 2 to m1 2 w=100;
CHANNEL c3 from pb1 3 to m1 3 w=100;
CHANNEL c4 from pb1 4 to m1 4 w=100;
CHANNEL c5 from m1 5 to rp 1 w=100;
CHANNEL c6 from rp 2 to m2 1 w=100;
CHANNEL c7 from m2 2 to b1 1 w=100;
CHANNEL c8 from m2 3 to b1 2 w=100;
CHANNEL c9 from m2 4 to b1 3 w=100;
CHANNEL c10 from m2 5 to b1 4 w=100;
CHANNEL c11 from b1 5 to t1 1 w=100;
CHANNEL c12 from b1 6 to t1 2 w=100;
CHANNEL c13 from b1 7 to t1 3 w=100;
CHANNEL c14 from b1 8 to t1 4 w=100;
CHANNEL c15 from t1 5 to p1 4 w=100;

END LAYER

LAYER CONTROL

H BANK cb1 of 2 PORT r=100 dir=DOWN spacing=1200 channelWidth=50;
H BANK cb2 of 2 PORT r=100 dir=UP spacing=1200 channelWidth=50;
H BANK cb3 of 3 PORT r=100 dir=DOWN spacing=1200 channelWidth=50;
H BANK cb4 of 2 PORT r=100 dir=UP spacing=1200 channelWidth=50;
H BANK cb5 of 2 PORT r=100 dir=DOWN spacing=1200 channelWidth=50;
H BANK cb6 of 2 PORT r=100 dir=UP spacing=1200 channelWidth=50;
CHANNEL cc1 from m1 6 to cb1 1 w=50;
CHANNEL cc2 from m1 8 to cb1 2 w=50;
CHANNEL cc3 from rp 3 to cb3 1 w=50;
CHANNEL cc4 from rp 6 to cb3 2 w=50;
CHANNEL cc5 from rp 7 to cb3 3 w=50;
CHANNEL cc6 from m2 7 to cb5 1 w=50;
CHANNEL cc7 from m2 9 to cb5 2 w=50;
CHANNEL cc8 from m1 7 to cb2 1 w=50;
CHANNEL cc9 from m1 9 to cb2 2 w=50;
CHANNEL cc10 from rp 4 to cb4 1 w=50;
CHANNEL cc11 from rp 5 to cb4 2 w=50;
CHANNEL cc12 from m2 6 to cb6 1 w=50;
CHANNEL cc13 from m2 8 to cb6 2 w=50;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/rotary_cells_device.eps.png" width="500">  
##Design File: 
 [ **simple.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/simple.uf) 
``` 
DEVICE simple

LAYER FLOW
PORT p1, p2, p3 r=100;
NODE n1;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=100 chamberLength=100
chamberSpacing=50 channelWidth=100 ;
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
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/simple_device.eps.png" width="500">  
##Design File: 
 [ **trdoplet.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/trdoplet.uf) 
``` 
DEVICE tdroplet

LAYER FLOW

H DROPLET GENERATOR T t1 radius=100 oilChannelWidth=100 waterChannelWidth=20;
H MIXER x1 numBends=5 bendSpacing=50 bendLength=1000 channelWidth=100;
H DROPLET GENERATOR T t2 radius=100 oilChannelWidth=100 waterChannelWidth=20;
H MIXER x2 numBends=5 bendSpacing=50 bendLength=1000 channelWidth=100;
V MUX m1 2 to 1 spacing=4000 flowChannelWidth=100 controlChannelWidth=50;
H LONG CELL TRAP ct1 numChambers=10 chamberWidth=100 chamberLength=100 chamberSpacing=50 channelWidth=100 ;
PORT p1 r=100;
CHANNEL c1 from t1 1 to x1 1 w=100;
CHANNEL c2 from x1 2 to m1 1 w=100;
CHANNEL c3 from t2 1 to x2 1 w=100;
CHANNEL c4 from x2 2 to m1 2 w=100;
CHANNEL c5 from m1 3 to ct1 1 w=100;
CHANNEL c6 from ct1 2 to p1 4 w=100;

END LAYER

LAYER CONTROL

PORT cp1, cp2 r=100;
CHANNEL cc1 from cp1 3 to m1 4 w=100;
CHANNEL cc2 from cp2 1 to m1 5 w=100;

END LAYER
``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Thesis/trdoplet_device.eps.png" width="500">  
