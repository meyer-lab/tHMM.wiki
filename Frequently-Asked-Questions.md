## Q1: We just wanted to know what the project workflow would look like. 
We were thinking it starts with 
1. example data (lineage trees from real data). 
2. We then feed the data into MLE to find the parameters of the Gompertz distribution (R, lambda, determines cell lifetime) and Bernoulli distribution (theta, chance of division vs. death). 
3. We then use those learned parameters to be able to generate new trees. 
- our trees would have to stored in some form of an array, where it holds data for the start and end times of the lives of the cells, the event at the end time (division or death), and a pointer to its parent
4. Furthermore, we could validate our old data with the generated new trees. 
- design or find some distance metric to see how "far" apart two trees are (if this is even a valid thing to do)
5. Learning these parameters is also important because we can then begin to model heterogeneity by seeing what cells or cancer cell lines correspond to what parameters. 
6. Ultimately, we would  take our generated data and our collected real data as input for our HMM. 
- Our HMM has two hidden states (K=2 discrete states), **resistant** to drug or **not resistant** to drug. 
- Our observed states or emissions would be just the passage of time(?) or an segmented image of the cell at each time point from frames of a video or a sequence of timed photos, or the value of some biomarker at some time point (some fluorescence intensity).
7. Using the HMM, we can then 
- **learn (or teach?)** our model: to find out the parameters for the HMM given a sequence of observations, and a number of hidden states;
- **evaluate** our model: by finding the probability (or the likelihood) that our model generates a sequence of observations given a sequence of observations; 
- **decode** our model: to find the most probable sequence of hidden states given a sequence of observations;
- **predict**: find out the next observation or the next sequence of observations given a sequence of observations.
8. Validate our model using a real experiment with controlled cell lines and known drug responses.

## Q2: How many cells will we be dealing with? Are we going to be dealing with data on the scale of hundreds of thousands of cells or tens of cells?
- Will help wet lab team know how they should capture their data

## Q3: (a) What are the specific cell measurements we plan on obtaining in order to determine each cell's lifespan and parent? (b) If analyzing frames of images for each cell, is there a software that can analyze each image of a cell and provide time frames of its longevity, as well as provide which cell numbers it divided into?

