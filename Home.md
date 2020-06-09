<img src="https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/layertilesmapcanvas.png" width="80" height="80"/>


# Layer Tiles Mapcanvas Plugin  

***Layer Tiles Mapcanvas*** Create a layer with grid of tiles from extent and zoom of map canvas.  
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/change_zoom.gif "Change zoom")


## Steps: ##  

* **Added a XYZ tile server**  
Add XYZ connection in QGIS project".  
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/added_xyz_tiles.png "Added XYZ")  


* **Run the plugin**  
Select the XYZ layer.  
Run the plugin.  
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/layer_tiles.png "XYZ Layer")

* **Layer tile**  
Show the zoom of current map canvas and total of tiles.  
Update option for calculate the new grids.  
Download the images of each grid.  
***See the license of server for download***
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/layer_widget.png "Layer widget")  
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/dir_download.png "Download widget")

* **Identify the grid**
Types of tile address:
  - Z, X and Y for tile  
  - Q(quadkey) use by BING  
  - Url: can see the picture of tile.  
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/identify.png "Identify")  

* **Downloads**  
Each tiles) or mosaic tiles by virtual layers  
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/tif_download.png "Tile")  
![alt-text-1](https://raw.githubusercontent.com/lmotta/layertilesmapcanvas/master/doc/vrt_download.png "VRT")  

## Considerations: ##  
* This plugin was created for testing the tileraster script, that can create the tile from the Geotif image  (https://raw.githubusercontent.com/lmotta/tilesraster).

* The use of download need be respect the license of server.  
