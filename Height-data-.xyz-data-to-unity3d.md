###   Explains the workflow on how to get height data of NRW from public .xyz data to unity3d

Download the coordinatespecific heightmap data of NRW
For height data information look:
https://www.bkg.bund.de/DE/Ueber-das-BKG/Geodaesie/Integrierter-Raumbezug/Hoehe-Deutschland/hoehe-deutsch.html

Go to https://www.tim-online.nrw.de/tim-online2/ 
Determine the desired coordinate by using the "Messfunktion" in the left bar.
Got to https://www.opengeodata.nrw.de/produkte/geobasis/hm/dgm1_xyz/dgm1_xyz/
Download the datapackage that matches the desired coordinates.

The desired coordinates are from East 384999 West 383000 North 5720999 South 5719000 
reference coordinate system Position EPSG 25832, Height: EPSG 7837 

Import the heightmap in QGIS

Download QGIS
In QGIS go to Layer>Add Layer>Add Delimeted Text Layer
In filename choose the .xyz data
In Layername choose the name
In File Format >custom delimters>Space
In RecordAndFields Options> Detectfieldtypes
In GeometryDefinition>Pointcoordinates, Xfield field1 ...
In GeometryDefinition>GeometrCRS> EPSG:25832-ETRS89 (Look for according coordinate system in .xyz file)

Interpolate xyz in QGIS to a TIN (Triangulated Irregular Network) mesh

https://www.qgistutorials.com/en/docs/interpolating_point_data.html
In QGIS go to ProcessingToolbox>TINinterpolation
In inputlayer choose vector input layer which is the previous imported layer
Use filed3 which should be the heightmap for interpolation
In vector layer add the vector layer, in Type use points
In interpolationmethod use Clough-Toucher https://www.xmswiki.com/wiki/GMS:Clough-Tocher 
(cubic polynomial defined by twelve parameters) 
In Extent use calculate from layer and choose according layer
In outputrastersize>pixelsize use 0.1, thats the resolultion with which the interpolation is conducted
Save files if required
Hit Run

Save canvas as Tiff with QGIS

If multiple layers are imported, doubleclick TIN  Layer>Symbology>Set Min =0 and Max=100 to normalize 
QGIS>Layers>Right Click on layer>Export>SaveAs
In new window: Outputmode>RenderedImage
Format GeoTiff
Extend  current layer>Calculate from Layer>Choose according layer
Create Options> No compression

Convert heightmap to raw with Gimp to open in Unity

Open tiff in Gimp
!!! Export as jpeg and reopen jpeg , otherwise some not compatible settings
are exported and the file wil result in uncoherent tiles in unity3d
In Gimp>Image>Mode>Greyscale
Image>ScaleImage>ImageSize set width and height and xres and yres to power of two plus 1 (e.g 2049x2049, 4097x4097)
In Gimp>File>ExportAs Export as .data Standard RGB
!! Change the filename of the saved image from .data to .raw 

In Unity create a new terrain
Import the .raw data in the settings of the terrain

Another step is open the heightmap generated in QGIS with blender and export it from there to Unity
More information https://johnflower.org/tutorial/make-mountains-blender-heightmaps