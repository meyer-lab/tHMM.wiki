Week 1 Meyer (10/3):
•	IC50 for a compound are based on equations you fit, the concentration your drug has its half maximum effect

o	Lower IC50 means kills cancer better

•	You might want compound with greatest maximal effect, or the lowest IC50

•	There are ways of quantifying synergy: how to compounds have an effect together,

•	This all assumes cells are exactly the same, but this would mean the all they have the same response

•	What is heterogeneous about cells?

o	If a drug tackles 90% of cells, the other 10% look resistance

•	There are sequencing tools that identify gene mutations

•	Tumor cells don’t have just one differentiation status, they can look like a mix of different cell types

o	Cells can change based on the drugs you give it

	This is the most interesting

•	Differentiation status is mostly set by its ancestors, but it isnt always fixed. 

•	Noise can change cells

•	There is a chance that cells are mutated but still are not resistant or vice versa

o	Look at something more removed

•	Length of time a cell sticks around, and whether it divides

o	This will be our emissions which can predict hidden state (mutation status)

•	Other things fluctuate like methylation status and proteins. 

•	You can sequence the cells but this may not 

•	Theta is bournoulli

•	Lambda and K , Gumperts distribution

•	X is the probability 

•	Red/black tree and binary trees are similar

•	Find prices of serum, tissue culture reagents, drugs, cell lines

•	A tool kit more helpful for drug development generally

•	Weinberg lab: faq inhibitors

•	Classify cell type based solely on life span and number of division, as sequencing/in-depth identification is very hard

Week 2 Meyer (10/10):

•	Cell profiler is a software that finds where cells are, and “elastic” that deals with cell tracking

•	Computer is remotely controlled from your own computer online. Can take pictures constantly

•	Lots of efforts to take out tumors and put them in mouse models

•	Removed from clinical application and more so for use as researchers to tell us, what is cell heterogeneity in a quantifiable way. 

•	Guinea coefficient, inequality in economics

•	First tool: single condition, and few cells –> what is happening here

•	And then a bunch of conditions, what is happening

•	Gaussian mixture: gene mixture can do clustering. 

•	First experiment: have a heterogeneous mixture, and monitor it to see if the model can work

•	Each time point in normal hmm is now just the cell number

•	R and NR states have their own gompertz and Bernoulli distributions. And using these we 

•	Aim: maximize one distribution

•	EM: when you don’t know hidden states or probabilities, you hold one and find the other & and then flip the problem and find the one you just held

•	Later on: if you have another property of the cell, you could use it as an emission

•	Put in the information of the daughters into this. 

•	Find: find the parameters of gompertz used for breast cancer cells, and Bernoulli

•	Find: code to take an array and put it in a tree for a feature

o	dot would be difficult 

•	write: how we are going to use our model to accomplish goals

•	PC9 cells are a lung cancer that are susceptible to EGFR 

•	H1299 cells are overall look similar to PC9 but don’t respond to EGFR inhibitors at all

•	Combining these two with PC9, should show EGFR which ones are alive

•	You could randomly walk around and the probabities make no difference

o	But the Viterbi you have to have an order

•	You could consider one branch, think of it as linear, and move on to the next one

•	The hiddens are conditionally independent so we don’t have to worry about them
