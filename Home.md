# 1. SSNpipe directories and file structures
## 1.1 Main results directory
The main results folder, named with a date-time stamp  (YYYYMMDD_HHMMSS). Created when the user runs:  2.1: “Create SSNs”.

### 1.1.1 Log file
•	Every run in SSNpipe generates a log file with a corresponding date-time stamp.

### 1.1.2 Error file
•	Every run in SSNpipe, even if no errors or warnings occur, generates an error log file with a corresponding date-time stamp.
•	In case of unexpected errors or troubles with SSNpipe, please send this file, as well as the log file to ssnpipe@ahv.dk for technical help or bug reporting.

### 1.1.3 MASTER.txt file
•	The MASTER.txt file is a modified BLASTP output file created during 2.1: “Create SSNs”.
•	It can be used to speed-up the refinement of SSNs during 2.2: “Refine SSNs”.

### 1.1.4 NodeTable_ff.txt file
•	This files contains translation from the SSNpipe generated numerical IDs to the original sequence headers (Labels).
•	Created during 2.1: “Create SSNs”.
•	ff = visualization software; cs = Cytoscape, gp = Gephi or Tulip. 

## 1.2 “networks” subfolder
The networks subfolder is created when the user runs: 2.1: “Create SSNs”.

### 1.2.1 NETWORK_ff_pp_n_.txt files
•	These are the network files, which can visualized in a network viewer.
•	ff = visualization software; cs = Cytoscape, gp = Gephi or Tulip, pj = Pajek
•	pp = threshold parameter; ev = E-value, bs = Bitscore.
•	n = network threshold.

## 1.3 “metanodes” subfolder
The metanodes subfolder is created from: 2.3: “Create Metanodes”.

### 1.3.1 Metanodes_n_m_Info.txt file
•	This file contains information about which sequence represents the metanode, the size, and which sequences are merged into it.
•	n = Network threshold.
•	m = Metanode threshold.

### 1.3.2 METANODES-NETWORKS_ff_pp_n_m_.txt file
•	These are metanode-network files, which can visualized in a network viewer.
•	ff = visualization software; cs = Cytoscape, gp = Gephi or Tulip, pj = Pajek
•	pp = threshold parameter; ev = E-value, bs = Bitscore.
•	n = Network threshold.
•	m = Metanode threshold.

## 1.4 “analysis” subfolder
The analysis subfolder is created when the user runs: 2.4: “Group Analysis”

### 1.4.1 GROUPS_n_Info.txt file
•	This file contains information about which sequences belong to which group.
•	n = Network threshold.
 
# 2. SSNpipe Usage Examples 
The examples provided here use a sequence dataset included in the SSNpipe directory/examples/clanB.fasta. The dataset contain 278 biochemically characterized proteins from Glycoside Hydrolase Family 7 (GH7, 74 sequences) and Glycoside Hydrolase Family 16 (GH16, 204 sequences), which shares a common ancestor and constitutes clan B (1) in the Carbohydrate Active Enzymes database (2).

## 2.1: “Create SSNs” 
…from sequences in a FASTA file.

1.	Use clanB.fasta from the SSNpipe examples folder as input.
2.	Pick a results folder.
3.	Fill in a description. This is written to the log file. 
4.	Select E-value as parameter.
5.	Set the thresholds to minimum: 0, maximum: 10, and step: 5. 
6.	Set output format to Cytoscape.
7.	Click “Generate SSNs”. 

This will create:
•	1.1 Main results directory
•	1.1.1 Log file
•	1.1.2 Error file
•	1.1.3 MASTER.txt file
•	1.1.4 NodeTable_ff.txt file
•	1.2 “networks” subfolder
•	1.2.1 NETWORK_ff_pp_n_.txt files
 
 
## 2.2: “Refine SSNs” 
…from a MASTER.txt file.

1.	Use the MASTER.txt file in the main results directory chosen in 2.1: “Create SSNs” as input.
2.	SSNPipe will set the results folder to the results folder created in 2.1: “Create SSNs”
3.	Select E-value as parameter.
4.	Set the thresholds to minimum: 15, maximum: 60, and step: 5. 
5.	Set output format to Cytoscape.
6.	Click “Refine SSNs”. 

This will create:
•	1.1.1 Log file
•	1.1.2 Error file
•	1.2.1 NETWORK_ff_pp_n_.txt files
 
 
## 2.3: “Create Metanodes”
…for a large network.

1.	Use the NETWORK_cs_ev_0_.txt from the networks subfolder chosen in 2.1: “Create SSNs” as input. 
2.	SSNPipe will set the results folder to the results folder created in 2.1: “Create SSNs” as results folder.
3.	Click “Initiate”.
4.	Set Metanodes threshold to 5. 
5.	Click “Create Metanodes”. 

This will create: 
•	1.1.1 Log file
•	1.1.2 Error file
•	1.3 “metanodes” subfolder
•	1.3.1 Metanodes_n_m_Info.txt file
•	1.3.2 METANODES-NETWORKS_ff_pp_n_m_.txt file
 
 
## 2.4: “Group Analysis”
…of a network, to know which sequences belong to each group.

1.	Use the NETWORKS_cs_ev_5_.txt in the networks subfolder chosen in 2.1: “Create SSNs” as input file. 
2.	SSNPipe will set the results folder to the results folder created in 2.1: “Create SSNs” as results folder.
3.	Click “Initiate”. 
4.	Click “Run Analysis”. 

This will create: 
•	1.1.1 Log file
•	1.1.2 Error file
•	1.4 “analysis” subfolder
•	1.4.1 GROUPS_n_Info.txt file

In this example 204 sequences (GH16) belong to group 1, and 74 sequences (GH7) belong to group 2. Sequences not belonging to any group are indicated with a 0, however, in this example there are none.
	 
 
### 3. Visualization of SSNs in Cytoscape
The following visualization examples requires that Cytoscape is installed as well as the yFiles layout algorithms. yFiles layouts can be installed through Cytoscape: Apps in the top menu > App Manager… > Middle selection pane > Scroll down to “yFiles layout Algorithms” > Install.

## 3.1 Visualize networks from “Create SSNs” or “Refine SSNs”
This visualization example requires that you have files created from: 2. SSNpipe Usage Examples.

1.	File > Import > Networks from File… > Select the file NETWORK_cs_ev_0_.txt in the networks subfolder > Open > OK.
2.	File > Import > Table from File… > Select the file NodeTable_cs.txt in the results folder > Open > OK.
3.	File > Import > Table from File… > Select the file Analysis_5_Info.txt in the analysis subfolder > Open > OK.

Now, a network and associated information is imported into Cytoscape. To style the network according to the imported files from SSNPipe:

4.	Click Style in the left side panel.
5.	Fill color > Select “Subgroup” in Column > Select “Discrete mapping” in Mapping type > Select colors.
6.	Label > Select “Label” as column > Select “Passthrough mapping” in Mapping type.
7.	Set the width and height to 100.
8.	Set border width to 3, and border paint to black.
9.	Select Eclipse as shape. 
10.	In the top menu, select Layout and select “yFiles Organic Layout”.

Networks imported into the current network collection will take the same style, try by importing a filtered network:

11.	File > Import > Networks from File > Select the file NETWORK_cs_ev_55_.txt in the networks subfolder > Open > OK.

To export the figures:

12.	Click File > Export > Network to Image.

The above should create two networks similar to Figure S1A and S1B, below. 

 
## 3.2 Visualize a network from “Create Metanodes”
This visualization example requires that you have files created from: 2. SSNpipe Usage Examples.

1.	File > Import > Networks from File… > NETWORK_cs_ev_0_5_.txt in the metanodes subfolder > Open > OK.
2.	File > Import > Table from File… > Select the file NodeTable_cs.txt in the results folder > Open > OK.
3.	File > Import > Table from File… > Select the file Analysis_5_Info.txt in the analysis subfolder > Open > OK.
4.	File > Import > Table from File… > Select the file Metanodes_5_info.txt in the metanodes subfolder > Open > OK.

Now, a metanode network and associated information is imported into Cytoscape. To style the network according to the imported files from SSNPipe:

5.	Click Style in the left side panel.
6.	Fill color > Select “Subgroup” in Column > Select “Discrete mapping” in Mapping type > Select colors
7.	Label > Select “Label” as column > Select “Passthrough mapping” in Mapping type
8.	Set border width to 3, and border paint to black.
9.	Select Eclipse as shape.
10.	Height > Set default to 10 and Select “Size” in Column > Select “Passthrough mapping” in Mapping type.
11.	Width > Set default to 10 and Select “Size” in Column > Select “Passthrough mapping” in Mapping type.
12.	In the top menu, select Layout and select “yFiles Organic Layout”. 

To export the figures:

13.	Click File > Export > Network to Image.

The above should create a network consisting of 2 nodes and 1 edge similar to Figure S1C, below.

