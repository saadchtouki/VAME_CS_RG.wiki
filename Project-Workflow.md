## Workflow overview
![](https://github.com/saadchtouki/VAME_CS_RG/blob/6630b427b0575dad2d03394b3f423e38ebc596b4/Images/Banniere_readme2.jpg)

This wiki gives some guiding on how to analyse your data with our project work, which consists of **six main steps** and optional steps to analyse your data.

### 0 - Setting up the parquet files path
Before starting, you need to specify the direct access to the parquet files. Hence, go to **functions.py** and enter the path to the folder containing the parquet files in the variable '**path_parquet**'_

![](https://github.com/saadchtouki/VAME_CS_RG/blob/c6adbda354cba2ced095c2fe4bd297ac925cb866/Images/Parquet_path.png)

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