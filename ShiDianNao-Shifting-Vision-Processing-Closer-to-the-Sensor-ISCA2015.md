# Problem
Like many processing architectures, efficiency and scalability of neural network accelerators remains severely limited by memory bandwidth constraints.
# Contribution
* Study an energy-efficient design of a visual recognition accelerator to be directly embedded with any CMOS or CCD sensor, and fast enough to process images in real time.
* Leverages the specific properties of CNN algorithms, and as a result, it is 60x more energy efficient than DianNao [3], which was targeting a broader set of neural networks.
* Achieve that level of efficiency not only by eliminating DRAM accesses, but also by carefully minimizing data movements between individual processing elements, from the sensor, and the SRAM holding the CNN model.
# Architecture Top view
![architecture](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-arch.png)
* NB: buffer for neuro
* IB: buffer for instruction used to configure functions of PE
* NFU: Neural Functional Unit
* PE: Processing Element
* Px: PE# in x-axis direction
* Py: PE# in y-axis direction
* Kernel: synapse weight
* Bank: total Px-words (word: arithmetic bit-width inside PE) for x-axis PEs in a word of bank
* Buffer controller: distribute input data from NBin to PEs, and collect output data from PEs to NBout
# NFU
![nfu](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-nfu.png)
* Total Px*Py PEs (Px# in x-axis, Py# in y-axis)
* Grey lines: distribute Px*Py words to all PEs (Px words per bank in NBin)
* Thick purple lines: to the most right PEs only. to load Py-words (one word from each bank (bank#0 ~ Py-1 or bank#Py ~ 2Py-1)
* Thin purple lines: to propagate the output result of PEs from right PE to left neighbor PE
* Blue ashes lines: to propagate the output result of PEs from down PE to upper neighbor PE
* Brown lines: all outputs of all PEs
* Red lines: controls signals derived from instructions
# PE Architecture
![pe](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-pe.png)
* Perform MAC in a cycle
* Support square, comparison for pooling
* FIFO-H: sotre data from NB or right neighbor PE
* FIFO-H: sotre data from NB or down neighbor PE
* FIFO-H/V size? (Sx: x-axis stride size, Sy: y-axis stride size). No clear description in the paper
# ALU
* Functionalities of arithmetic operators
* Division (for pooling & normalization)
* Non-linear acivation such as tanh() and sigmoid()
# NBin, NBout, SB, IB
* Split the on-chip SRAM into separate buffers (e.g., NBin, NBout, and SB) for different types of data
* NBin and NBout respectively store input and output neurons, and exchange their functionality when all output neurons have been computed and become the input neurons of the next layer
* Each of them has 2*Py banks, in order to support SRAM-to-PE data movements, as well as inter-PE data propagations
* The width of each bank is Px*2 bytes (arithmetic operator is Px-bit in PE)
* Both NBin and NBout must be sufficiently large to store all neurons of a whole layer
* SB stores all synapses of a CNN and has Py banks
In the paper a 288KB on-chip SRAM is implemented, which is sufficient for all 10 practical CNNs listed in Table 1
![sarm](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-sram.png)
## Data Orgamization in NB(in/out)
* Divide input feature map by Px*Py
* Divide NBin into 2 sets. Each has Py banks.
* May 1st Px columns in input feature map to 1st set (bank#0 ~ Py-1) and 2nd Px columns to 2nd set (bank#Py ~ 2*Py-1), and then interleavvely mapping
![nb](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-nb.png)
## NB Buffer Controller: write
* Note that here NB means NBin or NBout, but doesn't eman read/write from/to same banks
* Output register file used to temporarily store the collected results from Px*Py PEs
![nb-controller](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-controller.png)
## NB Buffer Controller: read
Here Kx*Ky is convolutional filter size
![nb-read](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-nb-read.png)
Figure 10 illustrates the six read modes of the NB controller:
* (a) Read multiple banks (#0 to #Py-1).
* (b) Read multiple banks (#Py to #2Py-1).
* (c) Read one bank.
* (d) Read a single neuron.
* (e) Read neurons with a given step size.
* (f) Read a single neuron per bank (#0 to #Py-1 or #Py to #2Py-1)
![nb-readmode](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-nb-readmode.png)
# Control Instruction
Use a 61-bit instruction to represent each HFSM state and related parameters (e.g., feature map size), which can be decoded into detailed control signals for a certain number of accelerator cycles.
![nb-hfsm](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-hfsm.png)
# Example: Convolutional Layer
* PE array = 2x3
* Kernel filter size = 3x3
* Stride = 1x1
* Need total 1 (for 1st load) + 3x3 cycles to get 4 PEs results which are final 2x2 output feature
![cnn](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-cnn.png)
# Example: Pooling Layer
* Each output neuron of continuously performs the computations of an output feature map, and will not move to the next output feature map until the current map has been constructed
* At each cycle, each PE reads an input neuron (row-first and left-first in the pooling window) from NBin (with Read Mode (e)). PEs do not mutually propagate data because there is no data reuse between PEs
* If S<K, use CONV with no synpase as Pooling
![pooling](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-pool.png)
# Example: LCN (Locally Connected Network)
![lcn](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-lcn.png)
# Parameter Setting
* ShDianNao: 8x8 PEs
* Ever played with the idea of alleviating MAC u-rate loss due to filter size smaller than 8x8 by adding complicated control logic to each PE and allowing different PEs to simultaneously work on different feature maps, we ultimately decided against this option as it appeared a poor trade-off with a detrimental impact on the programming model.
![param](https://github.com/homerican/deep-learning-research/blob/master/Accelerator/images/shidannao-param.png)
# Summary
* Pros
	* Prorgammable to use same PE array for different DL operators
	* Efficiently exploits the local locality of 2D feature maps
* Cons
	* Extra instruction SRAM
	* Fixed PE array shape
