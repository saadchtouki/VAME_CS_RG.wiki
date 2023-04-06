## Workflow overview
![](https://github.com/saadchtouki/VAME_CS_RG/blob/6630b427b0575dad2d03394b3f423e38ebc596b4/Images/Banniere_readme2.jpg)

This wiki gives some guiding on how to analyse your data with our project work, which consists of **six main steps** and optional steps to analyse your data. You can unroll the Notebook cells one by one by following the instructions in this document.

### 0 - Location of parquet files
Before starting, you need to specify the direct access to the parquet files folder. Hence, go to **functions.py** and enter the path to the folder containing the parquet files in the variable '**path_parquet**'_

![](https://github.com/saadchtouki/VAME_CS_RG/blob/c6adbda354cba2ced095c2fe4bd297ac925cb866/Images/Parquet_path.png)

### 1 - Choice of trips within a file
We recommend that you select the routes that maximise the variance of the data. This allows you to study paths with values sweeping a maximum amplitude, in order to encounter the maximum possible patterns. To do so:<br>
a) Set up the list **_columns_**, allowing you to  choose the columns you want to use, and the variable **_num_parquet_** _(str)_, representing the number of the parquet file you chose.<br>
b) In 2 cells below, define the pandas _stats_ table, using **_functions.show_parquet_stats()_**, and show it, to display the most interesting trips in terms of deviation.<br>
![](https://github.com/saadchtouki/VAME_CS_RG/blob/1b749279ca8096f924a3f73e38c4f1accc1fb1a8/Images/Trip_choice_example.png)
c) In the last cell of this part, set up the variable **_trips_** in order to specify the chosen trips.<br>

1- **Trip's choice** : Set up your project, get your data into the right format and create a training dataset for the VAME deep learning model<br>
2- Train a variational autoencoder which is parameterized with recurrent neural network to embed behavioural dynamics<br>
3-Evaluate the trained model based on its reconstruction capabilities<br>
4-Segment behavioural motifs/poses/states from the input time series<br>
Optional: Create motif videos to get insights about the fine grained poses<br>
Optional: Investigate the hierarchical order of your behavioural states by detecting communities in the resulting markov chain<br>
Optional: Create community videos to get more insights about behaviour on a hierarchical scale<br>
Optional: Visualization and projection of latent vectors onto a 2D plane via UMAP<br>
Optional: Use the generative model (reconstruction decoder) to sample from the learned data distribution, reconstruct random real samples or visualize the cluster centre for validation<br>
Optional: Create a video of an egocentrically aligned animal + path through the community space (similar to our gif on github)<br>
Some remarks about considerations of obtaining behavioural data can be found at the end of this wiki<br>