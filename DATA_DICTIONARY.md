# Synthetic CO2e dataset — data dictionary

All records, identifiers, carriers, customers, locations and measurements are generated for this portfolio demonstration. No employer records or measured data are included.

**Grain:** one row per synthetic HAWB. `SHIPMENT_GID` intentionally repeats. Shipment-level attributes (carrier, mode, origin/destination, pickup date and route distance) are consistent within a shipment. HAWB-level chargeable weight and derived CO2e vary by HAWB. HAWB is unique per row.

| Column | Description |
|---|---|
| SHIPMENT_GID | Synthetic shipment grouping ID |
| ORDER_RELEASE_GID | Synthetic order-release ID |
| ORDER_RELEASE_LINE_GID | Synthetic order-release-line ID |
| SERVPROV_GID | Fictional carrier |
| SOLD_TO / SOLD_TO_NAME | Fictional customer code/name |
| MCS | Synthetic classification code |
| INCO_TERM_GID | Incoterm category |
| BUSINESS_ENGAGEMENT_CUSTOMER | Fictional engagement segment |
| TRANSPORT_MODE | AIR / OCEAN / ROAD / RAIL |
| SOURCE_LOCATION_GID / DEST_LOCATION_GID | Synthetic location identifiers |
| SHIP_FROM_COUNTRY / SHIP_TO_COUNTRY | Synthetic origin/destination country |
| SHIP_FROM_LOC_TYPE / SHIP_TO_LOC_TYPE | Location type |
| CHARGEABLE_WEIGHT | HAWB chargeable weight in kg |
| SHIP_FROM_REGION / SHIP_TO_REGION | North America / Europe / Asia Pacific |
| PICK_UP_DATE | Synthetic pickup date in 2025 |
| HAWB | Unique synthetic HAWB identifier |
| Distance Total (km) | Shipment route distance in kilometres, shared by HAWBs in a shipment |
| CO2e WTW  Total(t) | HAWB-level synthetic CO2e in metric tonnes |
| Ø CO2e WTW (g/tonne-km) | Synthetic intensity in grams CO2e per tonne-kilometre |

## Dimensional formula assumption
`CO2e (t) = (weight_kg / 1000) × distance_km × intensity_g_per_tonne_km / 1,000,000`

This assumes the intensity field means g CO2e / tonne-km. It is an illustrative dimensional formula, not a verified source-system methodology. Validate any real source definition before applying it.

## Grain warning
Repeated `SHIPMENT_GID` is expected. Do not deduplicate on shipment ID. Aggregate HAWB-grain emissions to shipment grain when needed. Distance is repeated across HAWBs in a shipment, so do not sum it across HAWB rows as if each HAWB represented a separate physical route.
