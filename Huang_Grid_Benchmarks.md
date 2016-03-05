This section contains the benchmarks and the generated outputs for the current stable version of Fluigi. 
##Intialization File: 
 [ **fluigi.ini** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/fluigi.ini) 
##Generation Script: 
 [ **grid_gen.py** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_gen.py) 
``` 
#! /usr/bin/env python
# -*- coding: utf-8 -*-
import sys
import string
import random
import math

def newline(f):
	f.write("\n")

def inputFlowChannels(minChannel, maxChannel, minMux, minCellTrap, f):
	f.write("CHANNEL c" + str(minChannel) + " from p1 3 to m1 " + str(minMux) + " w=100;\n");
	for i in range (minChannel + 1, maxChannel+1):
		minMux=minMux+1;
		f.write("CHANNEL c" + str(i) + " from m1 " + str(minMux) + " to ct" + str(minCellTrap) + " 1 w=100;\n");
		minCellTrap=minCellTrap + 1;

def cellTrapGridH(minChannel, maxChannel, minCellTrap, f):
	for i in range(minChannel, maxChannel):
		f.write("CHANNEL c" + str(i) + " from ct" + str(minCellTrap) + " 2 to ct" + str(minCellTrap+1) + " 4 w=100;\n");
		minCellTrap = minCellTrap + 1;

def cellTrapGridV(minChannel, maxChannel, minCT1, minCT2, f):
	for i in range(minChannel, maxChannel):
		f.write("CHANNEL c" + str(i) + " from ct" + str(minCT1) + " 3 to ct" + str(minCT2) + " 1 w=100;\n");
		minCT1 = minCT1 + 1;
		minCT2 = minCT2 + 1;

def outputFlowChannels(minChannel, maxChannel, minMux, minCellTrap, f):		
	for i in range (minChannel, maxChannel-1):
		f.write("CHANNEL c" + str(i) + " from ct" + str(minCellTrap) + " 3 to m2 " + str(minMux)+ " w=100;\n");
		minCellTrap=minCellTrap + 1;
		minMux=minMux+1;
	f.write("CHANNEL c" + str(maxChannel-1) + " from m2 " +  str(minMux) + " to p2 1 w=100;\n");

def hValves(minValve, maxValve, minChannel, f):
	for i in range(minValve, maxValve):
		f.write("VALVE v" + str(i) + " on c" + str(minChannel) + " w=300 l=100;\n");
		minChannel = minChannel + 1;

def vValves(minValve, maxValve, minChannel, f):
	for i in range(minValve, maxValve):
		f.write("VALVE v" + str(i) + " on c" + str(minChannel) + " w=100 l=300;\n");
		minChannel = minChannel + 1;

def nets(net, valve, valve_range, f):
	f.write("NET n" + str(net) + " from cpb1 " + str(net) + " to");
	for i in range(valve, valve_range-1):
		f.write(" v" + str(i) + " 3,");
	f.write(" v" + str(valve_range-1) + " 3");
	f.write(" channelWidth=50;\n");

def controlChannels(minChannel, maxChannel, minValve, port, f):
	for i in range(minChannel, maxChannel):
		f.write("CHANNEL cc" + str(i) + " from v" + str(minValve) + " 2 to v" + str(minValve+1) + " 4 w=50;\n");
		minValve = minValve + 1;
	f.write("CHANNEL cc" + str(i+1) + " from v" + str(minValve) + " 2 to cpb2 " + str(port) + " w=50;\n");

grid_size = input("Enter Grid Size: ");
device_name = "grid_" + str(grid_size);
f = open(device_name + ".uf", 'w');

f.write("DEVICE " + device_name + "\n");
newline(f);
f.write("LAYER FLOW\n");
f.write("H TREE m1 1 to " + str(grid_size) +" spacing=1200 flowChannelWidth=100 ;\n")
f.write("H TREE m2 " + str(grid_size) + " to 1 spacing=1200 flowChannelWidth=100 ;\n")
f.write("PORT p1, p2 r=100;\n");
f.write("SQUARE CELL TRAP ");
for i in range(1, grid_size*grid_size):
	f.write("ct" + str(i) + ", ");
f.write("ct" + str(grid_size*grid_size) + " ");
f.write("chamberWidth=100 chamberLength=100 channelWidth=100 ;\n");
inputFlowChannels(1, grid_size+1, 1, 1, f);
newline(f);
curChannelCount = grid_size+2;
j = 2*grid_size-1
k = grid_size-1
for i in range(0, k):
	cellTrapGridH(curChannelCount + i*j, curChannelCount + i*j + k, grid_size*i+1, f)
	newline(f)
	cellTrapGridV(curChannelCount + i*j + k, curChannelCount + i*j + 2*grid_size-1, grid_size*i+1, grid_size*(i+1)+1, f)
	newline(f)
cellTrapGridH(curChannelCount + k*j, curChannelCount + k*(j+1), grid_size*k+1, f)
outputFlowChannels(curChannelCount + k*(j+1), curChannelCount + k*j + 2*grid_size, 1, grid_size*k+1, f)
newline(f);
f.write("END LAYER\n");
newline(f);
f.write("LAYER CONTROL\n");
f.write("V BANK cpb1 of " + str(grid_size) + " PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;\n");
f.write("V BANK cpb2 of " + str(grid_size-1) + " PORT r=100 dir=LEFT spacing=1500 channelWidth=100;\n");
newline(f);
for i in range(0, k):
	vValves(i*j+1, i*j + grid_size, curChannelCount + i*j, f);
	newline(f);
	nets(i+1, i*j+1, i*j+grid_size, f);
	newline(f);
	hValves(i*j + grid_size, i*j + 2*grid_size, curChannelCount + i*j +k, f);
	newline(f);
	controlChannels(i*grid_size+1, (i+1) * grid_size, i*j + grid_size, i+1, f);
	newline(f); 
vValves(k*j+1, k*j+grid_size, curChannelCount + k*j, f);
newline(f);
nets(grid_size, k*j+1, k*j+grid_size, f);
newline(f);
f.write("END LAYER");
newline(f);
f.close();






``` 
##Design File: 
 [ **grid_03.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_03.uf) 
``` 
DEVICE grid_3

LAYER FLOW
H TREE m1 1 to 3 spacing=1200 flowChannelWidth=100;
H TREE m2 3 to 1 spacing=1200 flowChannelWidth=100;
PORT p1, p2 r=100;
SQUARE CELL TRAP ct1, ct2, ct3, ct4, ct5, ct6, ct7, ct8, ct9 chamberWidth=100 chamberLength=100 channelWidth=100 ;
CHANNEL c1 from p1 3 to m1 1 w=100;
CHANNEL c2 from m1 2 to ct1 1 w=100;
CHANNEL c3 from m1 3 to ct2 1 w=100;
CHANNEL c4 from m1 4 to ct3 1 w=100;

CHANNEL c5 from ct1 2 to ct2 4 w=100;
CHANNEL c6 from ct2 2 to ct3 4 w=100;

CHANNEL c7 from ct1 3 to ct4 1 w=100;
CHANNEL c8 from ct2 3 to ct5 1 w=100;
CHANNEL c9 from ct3 3 to ct6 1 w=100;

CHANNEL c10 from ct4 2 to ct5 4 w=100;
CHANNEL c11 from ct5 2 to ct6 4 w=100;

CHANNEL c12 from ct4 3 to ct7 1 w=100;
CHANNEL c13 from ct5 3 to ct8 1 w=100;
CHANNEL c14 from ct6 3 to ct9 1 w=100;

CHANNEL c15 from ct7 2 to ct8 4 w=100;
CHANNEL c16 from ct8 2 to ct9 4 w=100;
CHANNEL c17 from ct7 3 to m2 1 w=100;
CHANNEL c18 from ct8 3 to m2 2 w=100;
CHANNEL c19 from ct9 3 to m2 3 w=100;
CHANNEL c20 from m2 4 to p2 1 w=100;

END LAYER

LAYER CONTROL
V BANK cpb1 of 3 PORT r=100 dir=RIGHT spacing=1500 channelWidth=100;
V BANK cpb2 of 2 PORT r=100 dir=LEFT spacing=1500 channelWidth=100;

VALVE v1 on c5 w=100 l=300;
VALVE v2 on c6 w=100 l=300;

NET n1 from cpb1 1 to v1 3, v2 3 channelWidth=50;

VALVE v3 on c7 w=300 l=100;
VALVE v4 on c8 w=300 l=100;
VALVE v5 on c9 w=300 l=100;

CHANNEL cc1 from v3 2 to v4 4 w=50;
CHANNEL cc2 from v4 2 to v5 4 w=50;
CHANNEL cc3 from v5 2 to cpb2 1 w=50;

VALVE v6 on c10 w=100 l=300;
VALVE v7 on c11 w=100 l=300;

NET n2 from cpb1 2 to v6 3, v7 3 channelWidth=50;

VALVE v8 on c12 w=300 l=100;
VALVE v9 on c13 w=300 l=100;
VALVE v10 on c14 w=300 l=100;

CHANNEL cc4 from v8 2 to v9 4 w=50;
CHANNEL cc5 from v9 2 to v10 4 w=50;
CHANNEL cc6 from v10 2 to cpb2 2 w=50;

VALVE v11 on c15 w=100 l=300;
VALVE v12 on c16 w=100 l=300;

NET n3 from cpb1 3 to v11 3, v12 3 channelWidth=50;

END LAYER

``` 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_03_device.eps.png" width="500">  
##Design File: 
 [ **grid_04.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_04.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_04_device.eps.png" width="500">  
##Design File: 
 [ **grid_05.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_05.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_05_device.eps.png" width="500">  
##Design File: 
 [ **grid_06.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_06.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_06_device.eps.png" width="500">  
##Design File: 
 [ **grid_07.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_07.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_07_device.eps.png" width="500">  
##Design File: 
 [ **grid_08.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_08.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_08_device.eps.png" width="500">  
##Design File: 
 [ **grid_09.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_09.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_09_device.eps.png" width="500">  
##Design File: 
 [ **grid_10.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_10.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_10_device.eps.png" width="500">  
##Design File: 
 [ **grid_11.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_11.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_11_device.eps.png" width="500">  
##Design File: 
 [ **grid_12.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_12.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_12_device.eps.png" width="500">  
##Design File: 
 [ **grid_13.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_13.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_13_device.eps.png" width="500">  
##Design File: 
 [ **grid_14.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_14.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_14_device.eps.png" width="500">  
##Design File: 
 [ **grid_15.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_15.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_15_device.eps.png" width="500">  
##Design File: 
 [ **grid_16.uf** ](/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_16.uf) 
##Output Design 
<img src="/CIDARLAB/Fluigi/wiki/Benchmarks/Huang_Grid/grid_16_device.eps.png" width="500">  
