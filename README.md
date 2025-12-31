# Iowa Soybean Data

1. NOVA Location 
```
/work/mech-ai-scratch/geospatial-data/iowa-soybean-association
```
2. Download Scripts
```
https://github.com/baskargroup/geospatial-data-download-gee
```

3. Download Instructions
```
At the top of each notebook there are a detailed set of instructions please follow them.

1. Create a Google Earth Non-Commercial Account
2. Create a new Project in Google Earth Account. Make sure the project is authorized properly. Note down the Project-ID (very important)
3. Please use Colab Pro
4. Make sure you have enough space in Google Drive because Earth Engine will write to Google Drive.
5. Colab Pro session dies after 24 hours. You need to restart the download process every 24 hours. The code picks up from where it left so download will resume from the last checkpoint properly. You just need to restart the download process by repeating the instructions.

```

4. Notes
```
a. Due to download size, multiple zipped files are in the NOVA location for Sentinel - 1 and Sentinel - 2
b. Six Sentinel - 1 files have been kept in a directory in the above NOVA location called S1-Files-Isolated
c. Check the naming convention after unzipping the files. There may be slight differences. Adjust accordingly.
d. All the patches are perfectly rectangular. Pad them to your desired dimension.
```
