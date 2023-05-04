This xml determines object, station, and product (factory ware module) spawns at the start of the game. 

Important terms
Location (from largest to smallest): galaxy/cluster/sector/zone

Base XML structure

/god/object/object[@id='object_id']

/god/stations/station[@id='station_id']

/god/stations/products[@id='product_id']

Examples

    <object id="tharkascascade_anomaly_01">
      <quotas>
        <quota galaxy="1" />
      </quotas>
      <location class="sector" macro="cluster_32_sector001_macro">
        <corerange min="1.2" max="1.6" />
        <region allowhazardous="true"/>
      </location>
      <object macro="wormhole_v1_macro" />
    </object>
- This entry adds one wormhole to Tharka's Cascade XV. 
- corerange ***
- allowhazardous is required in this case as this sector has a sector-wide hazard. 


    <object id="pathtoprofit_anomaly_01">
      <quotas>
        <quota galaxy="1" />
      </quotas>
      <location class="zone" macro="zone001_cluster_05_sector001_macro" />
      <position x="-48574.027" y="-1351.621" z="-6598.546" />
      <object macro="wormhole_v1_macro" />
    </object>

- This adds a wormhole to Path to Profit. Note the difference between location class and macro from the prior example. This entry narrows down the location of the spawn to a zone within the sector. While not necessary, this takes it even further by define a specific position within the zone. 

