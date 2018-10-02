# Top Level Algorithm Steps

1. Get input data either from an XML file in the JOSM format or downloading from OSM.  Function: get_data(), module: api.
*    - From file: the input data get cleaned and converted into the osmnx format
*    - From OSM: the downloaded data get converted into the osmnx format
*    - Both: paths, nodes and relations get separated into three lists and packaged into a dictionary along with the raw data. 
2. 
 