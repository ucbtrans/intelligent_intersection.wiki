# OpenStreetMap data processing to compute guideways, crosswalks conflict and blind zones   list of algorithms

## A. Create Intersection

1. Get input data either from an XML file in the `.osm` format or downloading directly from [OSM](http://osm.org).  Function: `get_data(city_name=None, file_name=None)`, module: `api`.
    - From file: the input data get cleaned and converted into the `osmnx` format
    - Directly from OSM: the downloaded data get converted into the `osmnx` format
    - Both: paths, nodes and relations get separated into three objects and packaged into a dictionary along with the raw data. Street names added to nodes.

2. Create an intersection dictionary.  Function: `create_intersection(street_tuple, data, size=500.0, crop_radius=150.0)`, module: `intersection`.
    - Parse street names forming an intersection
    - Identify the intersection center, nodes, boundaries, crop radius
    - Package into a dictionary

3. Obtain street data for the intersection. Function: `get_street_data(x_data, city_data)`, module: `intersection`.
    - Get raw street data either from the file or downloaded from OSM
    - OSM may have errors. Apply automatic correction for known OSM problems.
    - Split paths if to make sure each segment intersects or join at the beginning or end
    - Convert two way paths into **oneway** paths
    - Set direction for each path: **to_intersection** or **from_intersection**
    - Apply manual correction for known OSM errors
    - Convert each path from a 1D element into 2D one by adding left and right boundaries
    - Remove paths, which do not belong to streets that form the intersection
    - Crop paths and their boundaries within the crop radius
    - Form a list of nodes referenced in the intersection data
    - Sort paths by ID
    - Package the cleaned paths and nodes data into the `osmnx` format

4. Obtain railway track data if any for the intersection.  Function: `get_railway_data(x_data, city_data)`, module: `intersection`.
    - Conduct steps similar to the street data above
    - Package the railway data into a list of dictionaries

5. Get **footway** data for the intersection: either crosswalks or footways along the streets, if available. Function: `get_footway_data(x_data, city_data)`, module: `intersection`.
    - Get raw footway data either from the file or downloaded from OSM
    - Convert each path from a 1D element into 2D one by adding left and right boundaries
    - Crop paths and their boundaries within the crop radius 
    - Set direction for each path: to_intersection or from_intersection
    - Sort paths by ID
    - Package the footway data into a list of dictionaries

6. Get public transit data around the intersection. Function: `get_public_transit_data(x_data, city_data)`, module: `intersection`.
    - Get a list of nodes with references to public transit within the intersection boundaries
    - Package the nodes into a list of dictionaries

7. Construct lanes from paths. Functions: `create_lane()` and `merge_lanes(lanes, nodes_dict)`, module: `lane`.
    - Create lanes from each path.  Set borders, medians, direction and parameters
    - The **default lane width** assumed at `10.1 ft` (`3.08 m`) unless the input data specifies the actual width 
    - Merge left turn, through and right turn lanes constructed from different paths into longer lanes coming to intersection and leaving the intersection. Merging lanes require merging borders/medians and parameters.
    - Construct and merge railway tracks in the similar manner
    - Identify whether bicycle lanes are dedicated or shared for each lane. Construct bicycle lanes
    - Set lane IDs
    - Package lanes in a list of dictionaries

8. Construct streets by combining merged lanes on one side of the intersection.  Function: `get_list_of_streets(intersection_data)`, module: `street`.

9. Create simulated crosswalks if the input data missing crosswalk positions. Function: `get_simulated_crosswalks(intersection_data['street_data'], crosswalks, width=1.8)`, module: `footway`.

10. Set meta data and package the intersection data into a dictionary. Function: `get_intersection_data(street_tuple, city_data, size=500.0, crop_radius=150.0)`, module `intersection`.


## B. Construct Guideways

11. Construct turning guideways (left, right, u-turn). Multiple functions, module: `guideway`.
     - Identify a list of origin lanes where a turn is allowed
     - Identify the destination lane for each origin lane
     - Check if the turn goes via a link
     - Check validity of the turn from origin to destination
     - Intersect the origin lane with all crossing traffic to determine the position of the stop line. Identify and **exclude almost parallel traffic** (**less than 30 degree angle**) when intersecting with the origin lane. The center of a vehicle positioned at the stop line assumed at the distance of 10 m from the edge of the crossing traffic. 
     - Obtain a point where the origin lane left border would intersect the destination lane left border. This creates a turning angle
     - Construct an arch touching both origin and destination borders
     - Construct a guideway left border by merging the origin left border, turning arch and destination left border
     - Repeat same for the right border and median
     - Set guideway ID and parameters and package into a dictionary

12. Construct through guideways. Function: `get_through_guideways(intersection_data['merged_lanes'])`, module: `guideway`.
     - Identify a list of origin lanes for through guideways
     - Identify a destination lane for each eligible origin lane.  The destination lane may belong to a different street, in this case the destination lane has to have a common node with the oprigin and the angle is **less than 30 degree** (otherwise, it is a turn)
     - Construct the left, right borders and the median for the guideway
     - Set guideway ID and parameters and package into a dictionary

13. Construct railway guideways in the similar manner as above (through only). Function: `get_through_guideways(intersection_data['merged_tracks'])`, module `guideway`.

14. Construct bicycle guideways. Multiple functions, module `guideway`.
     - Create right turn and through bicycle guideways in the similar manager as above
     - Identify origin and destination bicycle lanes for the left turn
     - Construct left turn bicycle guideways assuming the bicyclist conducts the left turn instantly without an arch

15. Create meta data for lanes, tracks, and guideways. Function: `set_meta_data(lanes, intersection_data, max_distance=20.0)` module: `meta`
     - Calculate number of lanes per exit or approach
     - Identify presence of traffic signals
     - Set max speed limit
     - Min/max turn angle
     - Public transit information
     - Curvature of lanes
     - Diameter of the intersection
     - Distance to the next intersection
     - Distance to a railway crossing if applicable


## C. Compute Conflict Zones

16. Get conflict zones for a single guideway.  Function: `get_conflict_zones_per_guideway(guideway_data, all_guideways, polygons_dict)`, module: `conflict`.
     - Identify guideways intersecting the specified guideway
     - Check if the intersection has been previously found
     - Convert guideways to Shapely polygons and find the intersection
     - Calculate distances to the beginning of each conflict zone along the median of the guideway
     - Sort the conflict zones by distance and package into a list of dictionaries

17. Combine all conflict zones for all guideways into a list


## D. Identify Potential Blind Zones

18. Construct a Shapely polygon from a view sector for the specified point of view and object. Function: `combine_sector_polygons(point, object)`, module: `blind`.
     - Convert the object into a list border fragments from node to node 
     - Construct view sectors from the point of view to each border fragment
     - Split each sector in two pieces by the bisectrix in case the sector is over 180 degrees
     - Construct a polygon from the two sector pieces
     - Combine such polygons for each border fragment into one defining the view sector for the entire object

19. Construct a shadow by the specified point of view and blocking object. Function: `get_shadow_polygon_list(point, block)`, module: `blind`.
     - Get a sector polygon defined by a point and a blocking object (see above), assuming that a source of light is located at the point of view
     - Remove the blocking object from the sector polygon.  As the result the sector polygon gets split in two or more pieces
     - Identify the sector pieces that area in the shadow by eliminating the pieces that are directly adjacent to the source of light (point of view)
     - Create a list of shadowed polygons

20. Construct a blind zone by the specified point, guideway, conflict zone and list of blocking guideways. Function: `get_blind_zone_data(point, current_guideway, conflict_zone, blocking_guideways, all_guideways)`, module: `blind`.
     - Get the longitude and latitude of the point position
     - Identify the conflict guideway forming the specified conflict zone
     - Get a list of shadows for each blocking guideway and the point of view (see above)
     - Intersect each shadow pieces with the conflict guideway creating a list of shadowed areas of the conflict guideway
     - Combine all shadowed areas into a blind zone
     - If the blind zone overlaps with the specified conflict zone, then remove the overlapping portion from the blind zone
     - Package the blind zone into a dictionary