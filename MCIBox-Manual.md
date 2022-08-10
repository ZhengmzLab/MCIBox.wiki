# MCIBox Manual
Welcome to the MCIBox wiki!
***
# MIC-view Window
![image](https://user-images.githubusercontent.com/88769457/175489935-2f81e844-b7c6-438d-819d-ec4caaf86cbf.png)



***
# Panel Selection

![image](https://user-images.githubusercontent.com/88769457/175482726-b241fe20-331d-461a-a911-2a3b05fcb0c6.png)

1. FIN --- Input data. ``` e.g. dm3.P2CDP.NATURE.CMB12 >>>  genome=dm3; P2CDP= RNAPII ChIA-Drop```
![image](https://user-images.githubusercontent.com/88769457/175481004-3bb420d5-9827-4789-b01c-ccf4dd3044dd.png)

1. display --- Display track views or not. 
1. HD-cluster --- Display views of HD-clustering.
1. LD-cluster --- Display views of LD-clustering.
1. gene -- Display gene track.
***
# Global Parameters



1. bin_num --- Bin (column) number of the matrix created by MCI-view from the input data in current genomic region.
![image](https://user-images.githubusercontent.com/88769457/175481064-6d1432c8-bf58-4b7c-bcf5-793c4b09b2b0.png)

1. fn_min --- The minimum fragment number of one complex in this genomic region required.
![image](https://user-images.githubusercontent.com/88769457/175481097-a5a2184c-3efc-4973-be7b-cd8e0d97a050.png)

1. fn_max --- The maximum fragment number of one complex in this genomic region required.
![image](https://user-images.githubusercontent.com/88769457/175481113-bb45809a-b0fc-43e8-aac6-ee7f7fd0479f.png)

1. seed --- An integer vector, containing the random number generator state for random number generation.
![image](https://user-images.githubusercontent.com/88769457/175481147-38d2168a-6a89-473e-a1b0-bab63bab0294.png)

1. HTYPE --- Type for construct matrix in binary (0 ,1) or digital (real hit value).
![image](https://user-images.githubusercontent.com/88769457/175481175-610ef2d2-769b-4457-9869-d10084ab8137.png)


***
# Region Control

1. INPUT_RGN_TEXT --- Input interested genomic coordinate.
![image](https://user-images.githubusercontent.com/88769457/175479972-0f397479-ab04-4199-8332-08bff5e57191.png)
1. INPUT_REFGNM --- Input reference genome. ```choices = list("dm3","dm6","hg19","hg38","mm9","mm10")```
![image](https://user-images.githubusercontent.com/88769457/175480893-300c1c93-2f29-471a-b683-593689d71826.png)

1. INPUT_CHROMOSOME --- Input chromosome of the region. 
![image](https://user-images.githubusercontent.com/88769457/175480857-4bff972e-b1e5-4420-b8fe-7c86c9e5a6fa.png)

1. INPUT_SLIDE -- Slide bar for region selection. 
![image](https://user-images.githubusercontent.com/88769457/175481557-b3d632cf-c265-44ee-8942-8e4a53ddc2db.png)

1. INPUT_ZOOM --- Region zoom in/out or move left/right in a certain ratio.
![image](https://user-images.githubusercontent.com/88769457/175481726-f4a86a0b-174b-40b0-a254-049fdd0f90ff.png)

1. INPUT_MOUSE --- Select region by mouse. 
![image](https://user-images.githubusercontent.com/88769457/175481844-68d110a4-d275-48a3-a199-6b576a8486c2.png)


***
# Gene track

1. longest -- Display the longest isoform of genes.
1. all -- Display all isoforms of genes.
1. merged  -- Display the merge of all isoforms.
1. gene_search --- Search a gene by name. 
![image](https://user-images.githubusercontent.com/88769457/175483465-9f02ab8a-f867-4db8-9202-b7d9222a8e2d.png)

***
# scRNA-seq data Specific Parameters

1. SCRNA_EXP_YES --- Toggle switch of filter scRNA data by RPKM.
1. SCRNA_EXP_MIN --- Minimum RPKM to filter scRNA signal.
1. SCRNA_EXP_MAX --- Maximum RPKM to filter scRNA signal.

***
# Parameters of Clustering Algorithms in HD-view

## Hierarchical cluster
> pheatmap {pheatmap},dist {stats}, hclust {stats}

1. hclustering_method ---- The agglomeration method to be used.``` choices = list("ward.D", "ward.D2", "single", "complete", "average" , "mcquitty" , "median" ,"centroid" )```
1. distance_function --- The distance measure to be used.```choices = list("euclidean", "maximum","manhattan", "canberra", "binary" , "minkowski")```





***
# Parameters of Dimensionality Reduction Algorithms in LD-view

## TSNE

> Rtsne {Rtsne}

1. TSNE_perplexity --- Perplexity parameter.
1. TSNE_theta --- Speed/accuracy trade-off.
1. TSNE_exaggeration_factor --- Exaggeration factor used to multiply the P matrix in the first part of the optimization.
1. TSNE_eta --- Learning rate.
1. TSNE_momentum --- Momentum used in the first part of the optimization.
1. TSNE_final_momentum --- Momentum used in the final part of the optimization.
1. TSNE_max_iter ---  Number of iterations.
1. TSNE_PCA --- Whether an initial PCA step should be performed.
1. TSNE_partial_pca --- Whether truncated PCA should be used to calculate principal components.

##  UMAP 

> umap {uwot}


1. UMAP_n_neigbours --- The size of local neighborhood (in terms of number of neighboring sample points) used for manifold approximation.
1. UMAP_set_op_mix_ratio --- Interpolate between (fuzzy) union and intersection as the set operation used to combine local fuzzy simplicial sets to obtain a global fuzzy simplicial sets.
1. UMAP_metric --- Type of distance metric to use to find nearest neighbors. ```choices = list( "euclidean", "cosine", "manhattan", "hamming", "correlation", "categorical")```

1. UMAP_nn_method --- Method for finding nearest neighbors. ```choices = list("fnn","annoy")```
1. UMAP_init --- Type of initialization for the coordinates. ```choices = list("spectral","random","laplacian","pca","spca","agspectral")```
1. UMAP_n_components --- The dimension of the space to embed into.


## PCA
> prcomp {stats}

1. PCA_PC_selection --- Selection of the two dimensions from PCA result.

## MDS
> dist {stats}, cmdscale {stats}
1. MDS_dist --- The distance measure to be used. ```choices = list("euclidean", "maximum", "manhattan", "canberra", "binary", "minkowski", "pearson", "spearman" , "kendall")```

## ICA
> icafast {ica}


## RUTA

> autoencode {ruta}
1. RUTA_type --- Type of autoencoder to use. ``` choices = list("basic", "sparse", "contractive", "denoising", "robust" , "variational")```
1. RUTA_activation --- Activation type to be used in the encoding layer. ```choices = list("linear","tanh", "sigmoid", "relu", "elu" , "selu")```
1. RUTA_epochs --- Number of times the data will traverse the autoencoder to update its weights.
## PHATE
>  phate {phateR}

1. PHATE_gamma --- Informational distance constant between -1 and 1. gamma=1 gives the PHATE log potential, gamma=0 gives a square root potential.
1. PHATE_t --- Power to which the diffusion operator is powered sets the level of diffusion.

***

# Parameters of Clustering Algorithms in LD-view


## gaumix
> Mclust {mclust}
1. auto_cluster_number --- Number of clusters is predicted automatically.
1. gaumix_low --- An integer vector specifying the minimum numbers of mixture components (clusters) for which the BIC is to be calculated.
1. gaumix_high --- An integer vector specifying the maximum numbers of mixture components (clusters) for which the BIC is to be calculated.
1. modelNames --- A vector of character strings indicating the models to be fitted in the EM phase of clustering.```choices = list("EII", "VII", "EEI", "EVI", "VEI", "VVI")```
## hdensity
> hdbscan {dbscan}
1. auto_cluster_number --- Number of clusters is predicted automatically.
1. minPts --- Minimum size of clusters.
## density

> dbscan {dbscan}

1. auto_cluster_number --- Number of clusters is predicted automatically.
1. minPts --- Number of minimum points required in the eps neighborhood for core points (including the point itself).
1. eps --- Size (radius) of the epsilon neighborhood.

## hkmeans
> hkmeans {factoextra}
1. set_cluster_number --- Integer giving the desired number of clusters.

## kmeans
> kmeans {stats}

1. set_cluster_number --- Integer giving the desired number of clusters.

## hpca

> PCA {FactoMineR}, HCPC {FactoMineR}
1. set_cluster_number --- Integer giving the desired number of clusters.

## fuzzy

> fanny {cluster}
1. set_cluster_number --- Integer giving the desired number of clusters.
1. metrix. ``` choices = list("euclidean", "manhattan",  "SqEuclidean")```

***
# Loci Filtering

1. bin_selection --- Select bins used for data filtering.
![image](https://user-images.githubusercontent.com/88769457/175487358-5cfa282c-e9bb-49a9-9899-5f4156c7e6cc.png)
1. data_select --- Select clusters to display/not_display.
![image](https://user-images.githubusercontent.com/88769457/175487539-8c57363d-5de7-4aff-9bd9-a02b9224bdf6.png)

1. region_selection --- Select regions used for data filtering.
![image](https://user-images.githubusercontent.com/88769457/175487638-7d277ac3-455b-4ec6-b376-d93509cc8173.png)
1. relationship_of_bins -- Relationship of these bins or regions: include or exclude. 

1. data_source --- Clustered data used for loci-filtering from LD-cluster or HD-cluster. ![image](https://user-images.githubusercontent.com/88769457/175488162-9f543449-2b4d-419b-a6a4-613aba7d42e0.png)
1. plot_selection --- Select sub-plot to display. 
![image](https://user-images.githubusercontent.com/88769457/175488332-14b8dfa2-8f92-4de7-8e52-2d44202210d8.png)

***
# MCI-2kde

select_display_layers --- Select display layers of the micro-domains. 
![image](https://user-images.githubusercontent.com/88769457/175488746-dd8bb628-fddf-4cfd-bd88-c329f5d10f39.png)

download --- Download a table of boundary coordinates of micro-domains detected. 
![image](https://user-images.githubusercontent.com/88769457/175489057-cd8f8150-9461-48cf-a416-402f8b29a814.png)

