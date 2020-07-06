
# Setup
1. Download the scripts from GitHub and load the script into an ArcGIS Pro Project
2. Load NHD Feature Classes into your ArcGIS project from the geodatabase located at `G:\chris\_AdditionalStuffToSortFromMoBIprep\chris\AquaticModelPrep_ctracey\US_flowline_network.gdb`.
3. Load your layer(s) of training features. These can be a combination of point, line, and polygon data, but there need to have a consistently named species identifier field (e.g. GNAME) between all feature classes.

# Step 1 - Grouping Observations
Note: the first time you run the tool, you are going to need to load a few of the NHD feature classes into it. You'll need the following feature classes from the above gdb:
* **NHD FLowlines** - `US_flowline_network.gdb\NHDFlowline_Network`
* **NHD catchments** - `US_flowline_network.gdb\NHD_Catchment`
* **Network Dataset built on NHD flowlines** - `US_flowline_network.gdb\FlowlinesGrouping\FlowlinesGrouping_ND`
* **Dams/Barrier Points** - The `US_flowline_network.gdb\NID_2014` layer is the National Inventory of Dams from Corps. You can replace with any barrier layer as long it is snapped to the flowline layer.

I have typically run the tool from the project history so I don't have to load these each time.

# Step 2 - Creating the CSV file