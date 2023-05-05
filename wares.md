# Notes

Element| Attribute| comment
--- | --- | ---
/ware | id | 
/ware | name |
/ware | description |
/ware | factoryname |
/ware | group | 
/ware | transport |
/ware | volume | amount of space a 1 unit of that ware occupies in storage
/ware | tags |
/ware/price | min/average/max | minimum, average, and maximum selling prices
/ware/production | time | how long each production cycle takes
/ware/production | amount | how many units of the product are produced in one cycle
/ware/production | method | default unless using a specific faction version of a production module (e.g. teladi)
/ware/production/primary/ware | ware and amount | required ware for production and amount of that ware needed, e.g. energycells 
/ware/production/effects/effect| type, product | if type=work, and product = 0.34, then workforce bonus production for every cycle is 34%