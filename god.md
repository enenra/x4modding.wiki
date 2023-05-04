This xml determines object, station, and product (factory ware module) spawns at the start of the game. 

***


**Base XML structure**

/god/object/object[@id='object_id']

/god/stations/station[@id='station_id']

/god/stations/products[@id='product_id']

***

**Important elements/attributes with example values**

**Object**
* id="unique_name"

**Station**
* id="unique_name"
* owner="faction or player"
* race="faction"
* Situational
  * type="headquarters, factory (used for factories _and_ defence stations), piratebase, tradingstation, shipyard (used for shipyards or wharfs)"

**Product**
* id="unique_name"
* owner="faction or player"
* race="faction"
* type="factory"

***

**/location/**
* class="galaxy>cluster>sector>zone" _(listed from general to specific)_
* macro="e.g. galaxy_name (i.e. xu_ep2_universe_macro), cluster_#, cluster_#_sector#, or zone#_cluster#_sector#"
* corerange - ***
* allowhazardous - "" if true, allows placement in a hazardous region 
* economy (used under /product/location)
  * min/max="0.1-1" ***
  * maxbound = "" ***
* security (used under /product/location)
  * min/max="0.1-1" ***
  * maxbound = "" ***

**/position/**
* used if one wants to specify specific coordinates
* x="", y="", z=""

**/quotas/quota**
* galaxy="total # to spawn"
* sector/zone="out of the total to spawn, how many to spawn per sector/zone"

**/object/object**
* macro="wormhole_v1_macro"

**/station/station** 

Attribute
* macro="xenon_small_station_01_macro" - in main god.xml, used for some specific Xenon and Khaak spawns

Child Elements
* select
  * faction="faction"
  * tags="e.g. [piratebase], [tradestation], [defence], [equipmentdock], [wharf]"
* loadout
  * level - ***
    * exact ="0-1"
  * variation - ***
    * exact = "#"

**/product/module**
* select
  * ware="quantumtubes" race="faction"

**Examples**
***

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

***


    <object id="pathtoprofit_anomaly_01">
      <quotas>
        <quota galaxy="1" />
      </quotas>
      <location class="zone" macro="zone001_cluster_05_sector001_macro" />
      <position x="-48574.027" y="-1351.621" z="-6598.546" />
      <object macro="wormhole_v1_macro" />
    </object>

- This adds a wormhole to Path to Profit. Note the difference between location class and macro from the prior example. This entry narrows down the location of the spawn to a zone within the sector. While not necessary, this takes it even further by define a specific position within the zone. 

