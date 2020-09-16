# Data Structure

![](https://i.gyazo.com/bcb489b7ef40edd119a717cb034e5e29.png)

In order for the code to run you must have a 'data' folder in the directory above the project. This folder should contain a folder for every class (CN, AD, sMCI, pMCI) and a csv file containing the clinical data.

## CSV File
The CSV file contains all the clinical information that is fed in to the neural network model. This includes: cognitive assessment scores, demographic information and genetic APOe4 gene data. All the values are normalised to be between 0 and 1. Here is a screenshot of how your data should look:

![](https://i.gyazo.com/decb1b5e19995a5b3a1f4369661ec80b.png)
The label column is redundant and doesn't need to be filled in as the code obtains the labels from the folder name.

Each data sample that is fed into the model is a 3D array of floating point numbers containing the intensities of the MRI voxels and a 1D array of numbers representing the clinical features. 