# MS 274 Project
Files for  MS 274 Project.

Title: 
The effects of El Niño associated conditions on shiner surfperch size distributions

How to use this Github Repository and various notebooks:

Notebook A details how data was obtained. It specifies downloads for the MUR-SST and OC-CCI Chl-a data products. It also previews the data, showing variable names that will be vital to data processing.

Notebook B includes the initial data processing required for Figure 2. This includes making functions to read in the three variables, defining the location, making empty lists to hold data, and dividing data by month and year. In addition to producing Figure 2, this notebook includes summary statistics for SST and Chl-a.

Notebook C contains the remainder of the data processing and the making of Figure 3. This notebook starts with the previous code from Notebook B, and then creates monthly means for SST, Chl-a, and total length. In addition, this notebook details code to perform the linear regression between mean monthly total length and mean monthly SST, as well as mean monthly total length and mean monthly chl-a. At the end of the notebook, Figure 3 is created which shows violin plots of surfperch size distributions, as well as the linear regressions. A table of the summary statistics is also created.

Additional information:
Landsat data and QGIS were used to make Figure 1, which shows the study site location in relation to Monterey Bay, as well as the chlorophyll-a grid cell that was calculated in Notebook B. Code for this project was obtained from MS 274 examples, and from various package guides such as the Matplotlib guide and the NumPy user guide.
