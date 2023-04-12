## Workflow overview
![](https://github.com/saadchtouki/VAME_CS_RG/blob/6630b427b0575dad2d03394b3f423e38ebc596b4/Images/Banniere_readme2.jpg)

This wiki gives some guiding on how to analyse your data with our project work, which consists of **six main steps** and optional steps to analyse your data. You can unroll the Notebook cells one by one by following the instructions in this document.

###  Before starting
As a beginning, you may be concerned with installations of some Python modules :<br>
`pyarrow`<br>
`fastparquet`<br>
`colorama`<br>
`fastparquet`<br>
`umap`<br>
`hmmlearn`<br>
`ruamel_yaml`<br>
`umap-learn`<br>
`numba`

As a reminder, to install a module `module_name` : <br>
`pip install module_name`

To update a module `module_name` : <br>
`pip install module_name --upgrade pip` 

### 0 - Location of parquet files
You need to specify the direct access to the parquet files folder. Hence, go to `functions.py` and enter the path to the folder containing the parquet files in the variable `path_parquet`.

![](https://github.com/saadchtouki/VAME_CS_RG/blob/c6adbda354cba2ced095c2fe4bd297ac925cb866/Images/Parquet_path.png)

### 1 - Choice of trips within a file
We recommend that you select the routes that maximise the variance of the data. This allows you to study paths with values sweeping a maximum amplitude, in order to encounter the maximum possible patterns. To do so:<br>
a) Set up the list `columns`, allowing you to  choose the columns you want to use, and the variable `num_parquet` _(str)_, representing the number of the parquet file you chose.<br>
b) In the 2 cells below, define the pandas `stats` table, using `functions.show_parquet_stats()`, and show it, to display the most interesting trips in terms of deviation (Maximizing Deviation score).<br>
![](https://github.com/saadchtouki/VAME_CS_RG/blob/1b749279ca8096f924a3f73e38c4f1accc1fb1a8/Images/Trip_choice_example.png)
c) In the last cell of this part, set up the variable `trips` in order to specify the chosen trips.<br>

### 2 - Project creation
In this section, we will initialize a new project: <br>
a) Execute `functions.Vame_parquet()` in order to create a new folder for the project (It also creates all the dependent files needed for training and visualisation).

You can specify a **name** for your project. Once you executed the cell, a folder with the following nomenclature rule is created:<br>
VAME-`num_parquet`-`name`-today's date<br>
**Example**: If you choose  `num_parquet`='0090_0094',  `name`="7Clusters-5s"  and if today's date is March 29, 2023, the folder will be named : 

VAME-0090_0094-7Clusters-5s-Mar29-2023

![](https://github.com/saadchtouki/VAME_CS_RG/blob/e6a1c3f689cb95009dda750c69450c848c0c591f/Images/Example_folder_creation.png)

**Warning** : You only need tu run this cell the first time you create the project. Once it is created, you will be able to access it using a path on your computer (explained below)

b) Once the project is created, you can copy the link displayed in the output, and paste it into the cell below to set the variable `config`. The variable `config` contains the path to the file `config.yaml` that is in the folder of your project, which is the file that centralises the project's settings. (It is with this path that you can retrieve your project at each new use)

![](https://github.com/saadchtouki/VAME_CS_RG/blob/204134852cb39d8124675441d33b133ac139bb90/Images/Illustration_Initialization.jpg)


You can now train the model. But before, make sure the **choose the model parameters** (`n_cluster`, `time_window` ...). You can do that by modifying the file `config.yaml` in the folder of your project. 

### 3 - Model training
After finishing the initialization of your project and the arrangement of the data we can finally start to train the VAME variational autoencoder which is parameterized by a recurrent neural network as encoder, decoder and prediction decoder. <br>
**Execute** the cell `vame.train_model(config)`.

### 4 - Model Evaluation
**Execute** the cell `vame.evaluate_model(config)`.<br>
After the training has finished you can evaluate your model performance by inspecting the loss curves, but more importantly but inspecting its reconstruction capabilities (five top plots in second Figure). Prediction capabilities are also plot (five bottom plots in second figure) but these can be somewhat neglected as it the prediction decoder serves as a regularization for the dynamics.

### 5 - Segmentation into clusters
After successfully training the VAME model we can finally start to segment the behavioural time series into motifs via:

`vame.pose_segmentation(config)`<br>

Afterwards, you can establish the hierarchical communities within the dataset with : 

`vame.community(config, show_umap=False, cut_tree=2)`

This also statically displays the hierarchical tree representing the communities. (A dynamic visualisation method is explained below)

![](https://github.com/saadchtouki/VAME_CS_RG/blob/d65717a998e800b4438d55da312e3d2986118189/Images/tree_illustration.png)

### 6 - Clusters Visualization & Analysis

#### Displaying the transition matrix
The first cell of the visualization and analysis part displays the transition matrix, useful to get an idea of the proximities between clusters.

![](https://github.com/saadchtouki/VAME_CS_RG/blob/8518f43c9fc745541d7f92097eaba7c0546421a6/Images/Tr_matrix.jpg)

#### T-sne Visualization
By applying `vame.visualization(config, label='motif')`, you will display the TSNE, giving another idea about the proximity between clusters.

![](https://github.com/saadchtouki/VAME_CS_RG/blob/a38a1ffc527b22ec5eacf71c15a4389743b623da/Images/TSNE.jpg)

#### Frequency and stability
Once you have run the cell to retrieve the labeling data, you get the vector `data_label`, concentrating the cluster information of the frames in your dataset. <br>
Thus, by executing `functions.frequency_stability(data_label,config)` just below, you can display the **frequency** and **stability** informations of the clusters.

![](https://github.com/saadchtouki/VAME_CS_RG/blob/d6931afc33bc8867eecb970466a654e93adb7dfe/Images/Freq_stab.jpg)

**Frequency** : Simply the frequency of presence of a cluster. If the frequency of `cluster X` is 8%, it means that `cluster X` is present 8% of the time.<br>
**Stability** : Stability rate of a cluster. If the stability of a `cluster X` is **6**, it means that when the `cluster X` appears, it appears on average for **6 time steps** (so 6 tenths of second)

#### Plot signals
By executing `functions.plot_par_cluster(cluster_echantillon, df, columns, config, mean=True, show=True, save=False)`, you can display the different plots per clusters, for each cluster. 

Deep dive into parameters:<br>
**Mean** : Boolean indicating if the displayed signals are averaged (in a single curve), or not.<br>
**Show** : Boolean indicating if you want to show the plots. Obviously you'd better leave it at "True".<br>
**Save** : Boolean indicating if you want to save the plots.

By executing `#functions.plot_par_signal(cluster_echantillon, df, columns, config, mean=True, show_title=False)`, you can display the different plots per clusters, for each cluster. 

Deep dive into parameters:<br>
**Mean** : Boolean indicating if the displayed signals are averaged (in a single curve), or not.<br>
**Show_title** : Boolean indicating if you want to display the titles of the clusters associated with the signals, in addition to the legend already present on the right.<br>

#### Dynamic tree

Once your model is trained and evaluated. You can now study your results by displaying the dynamic tree.

The tree represents the cluster tree. You can hover over a node of the tree to display in the lower left corner the signals specific to the cluster. The previous cluster, once another node is hovered over, remains displayed for immediate visual comparison.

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