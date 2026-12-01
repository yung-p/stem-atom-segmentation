# Quantitative interpretation of STEM images using deep learning (2023–2024)

For my MSc project, I worked in the Conesa-Boj Lab at TU Delft. The group develops two-dimensional materials that are just one or a few layers of atoms thick (!). They fabricate these materials in a way that lets them control their electronic properties. To characterize the samples, we used a scanning transmission electron microscope (STEM) that can resolve individual atoms (!!!).

The atoms of 2D materials are usually arranged in a characteristic lattice. But in many cases the lattice contains defects, such as edges, tears or single missing atoms (see the raw STEM image below). These defects give rise to unexpected and often the most interesting properties, which makes the regions that contain them the most interesting to study.

Because STEM imaging is so delicate, the images often suffer from noise and other degradation, which prevents the use of classical image processing algorithms. Deep learning models, specifically convolutional neural networks (CNNs), can be trained to locate atoms automatically through the noise. For this project, I set out to train a CNN that segments the pixels belonging to atoms. The big caveat: no annotated data exists to train these models!

![Segmenting atomic columns in STEM images](figures/01_segmentation_result_v2.png)

*Segmenting atomic columns in STEM images. **Top left:** raw STEM image of an edge in monolayer MoS₂, with lattice, edge and contamination/vacuum regions. **Top right:** the raw image with segmented atoms overlaid in yellow. **Bottom left:** segmentation output of the trained CNN (U-Net); the intensity is the probability that a pixel belongs to an atom. **Bottom right:** the standard deviation of this output, reflecting the uncertainty in the model's predictions.*

## Training the models

I adapted a training pipeline from Ghosh et al. (2022) to obtain experimental image–mask pairs. The first round of training used simulated image–mask pairs, and the first round of predictions was made on an experimental training set (see the figure below). These predictions already segment atoms nicely in the inner lattice. Around the edge, the region we are interested in, there are still many wrongly segmented regions, because contamination can have the same intensity as atoms in the experimental images.

A trick to separate wrong atomic coordinates from correct ones: take an image crop around each detected coordinate, including part of its neighbourhood. Applying dimensionality reduction and clustering to these crops then filters out the wrongly located coordinates.

![Pipeline for segmenting atomic columns with high confidence](figures/02_pipeline_v2.png)

*Pipeline for segmenting atomic columns with high confidence. **1.** Generate clean simulated images with electron-optics simulations, create the matching segmentation masks, and add noise to emulate experimental conditions. **2.** Train a CNN (U-Net) on these simulated image–mask pairs. **3.** Apply the trained model to the experimental training set for a first round of predictions. **4.** Locate atomic coordinates in the segmentation maps and filter out wrongly located ones outside the region of interest (the lattice edge). **5.** Use the remaining coordinates to build a realistic training set of experimental image–mask pairs. **6.** Train an ensemble of models on this experimental data to estimate model uncertainty. **7.** Evaluate on a test set!*

![Separating lattice coordinates from wrong coordinates](figures/03_coordinate_filtering_v2.png)

*Separating lattice coordinates from wrong coordinates. **1.** Extract image patches from the segmentation output around every detected coordinate. **2.** Apply dimensionality reduction and clustering: the PCA-reduced space shows three distinct clusters, and the GMM centroids show that the patches fall into three image types. **3.** Assign each coordinate to its cluster to separate true lattice coordinates from wrongly classified ones.*

## Retraining the models

The filtering step gives us experimental image–mask pairs! In the next round, we train an ensemble of models, each with a different weight initialisation. Each model predicts on the test image, which gives a mean segmentation and a standard deviation, a measure of model uncertainty. The models turn out to be most uncertain in the irrelevant vacuum and contamination regions, so this uncertainty can filter out further misclassifications. What remains are clean, correctly located atomic columns in the region of interest!

📄 [Full thesis (PDF)](../../releases/latest)
