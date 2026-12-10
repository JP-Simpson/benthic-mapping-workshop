# Benthic habitat mapping workshop

These notebooks can be used to run a sample benthic habitat mapping workflow in Python, using Google Colab. This workflow demonstrates just some of the wide variety of different techniques available for benthic habitat mapping using remote sensing data.

## Using Google Colab

Google Colab provides a free Virtual Machine (VM) on which you can run an .ipynb notebook. You could also run this notebook locally, but using Colab ensures that results are not impacted by differences in the machine being used.

A free Colab runtime has about 12 GB of RAM, so each part saves its results to disk and the next part starts from those files. At the end of Parts 1 and 2, and after the Vava'u composite, a **free memory** cell clears the large arrays from RAM. Because of the way Python manages memory, this will sometimes not seem to reduce usage much, but it is being reduced in the background.

## IMPORTANT - Google Colab will time out after ~70-90 minutes. 
If you leave your session idle for too long, you will lose progress.

**If the runtime restarts** (or you come back after a break): run the **Setup** cells below, then jump to the start of the part you were on. Each part reads what it needs from `data/`. Files in `data/` survive *Runtime → Restart session*, but **not** *Disconnect and delete runtime* or an idle timeout. In that case the start of each part downloads a reference copy.


## First notebook: Tonga

Visit the link below, and follow the instructions. You will have to log in to Google, and approve the notebook as trusted. Make sure you read the supporting information, and understand as best you can what the code is doing.

[Notebook 1 - Benthic habitat mapping in Tonga](https://colab.research.google.com/github/JP-Simpson/benthic-mapping-workshop/blob/main/remotesensing/1_tonga_benthic_classification.ipynb)

Once you are complete, try changing the AOI in Part 3 to an area you are interested in. Try to keep the area under about 100 km^2 to ensure it will still in the relatively limited Google Colab environment. This will provide a classification based on the Tongatapu training data, so it is highly unlikely to be accurate, but it may give an initial idea of habitat distribution at your site. The more similar to Tongatapu your site is, in terms of habitats and water optical properties, the better it will work.


## Second notebook: Custom implementation

If you have time, try implementing the workflow at a different location. 

### Training data

First, you need to generate training data. If you are familiar with GIS, use QGIS (or similar) to create a **.geojson** file containing **either points or polygons**. The .geojson file must have a field called **class**. The name of this field is case sensitive. The **class** attribute contains the classes you wish to classify. Try to create at least ~10 polygons or ~60 points per class.

If you are not familiar with GIS software, you can use a web GIS platform to create training data. I would suggest [geojson.io](http://geojson.io).

1. Navigate to [geojson.io](http://geojson.io). This is a free online geojson editor.
2. Add a satellite basemap. Click **Change Basemap** in the top right, then click **+ Add Layer**.
3. Add Google satellite imagery. Type a **Layer Name** (such as "Google"), then into the **Tile URL Template** copy and paste the following: https://mt1.google.com/vt/lyrs=s&x={x}&y={y}&z={z}
4. Turn the new layer on, then zoom to your area of interest.
5. After clicking the map, press the `4` key to start drawing a polygon.
6. Click on the map to draw your polygon. Double click to finish.
7. In the **Feature Editor** that appears, enter a class value for your polygon: **Name** write `class`, and under **Value** write your benthic cover (such as `seagrass`).
8. Repeat until you have digitised your training data.
9. When you're done, click **Export** in the top right. Give your .geojson file a recogniseable name. You can now upload this file to Google Colab to run the next notebook.

### Running the notebook

Visit the link below to access the custom implementation notebook. Click the files panel on the left, and drag your .geojson training file into it to upload. Right click on the uploaded file, and select "Copy path". Then, you can paste the path of your .geojson training data into the **third cell** of the notebook, under the variable name `FIELD_DATA`. Update the other relevant settings - at least `SITE`, `AOI`, `START` and `END`. Use at most a few months of data.

[Notebook 2 - Custom implementation](https://colab.research.google.com/github/JP-Simpson/benthic-mapping-workshop/blob/main/remotesensing/2_custom_benthic_classification.ipynb)