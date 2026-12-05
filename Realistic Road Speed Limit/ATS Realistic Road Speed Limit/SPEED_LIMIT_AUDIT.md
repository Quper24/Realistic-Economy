# Speed-limit data audit — ATS 1.62

Reviewed and revised: 18 November 2026.

The mod includes `def/traffic_data.sii`, based on the official ATS 1.62.2.2 `def.scs` file. It retains the vanilla traffic count and spawn/removal distances, applies the selected safety/patience/drag settings, and includes legacy `speed_lane_coef_range` and `speed_lane_coef_gap` values for AI speed variation. The ATS 1.62.2.2 test launch mounted the mod without traffic-data warnings; the actual speeding behavior still requires in-game observation.

## How to read these files

SCS documents `def/country/<country>/speed_limits.sii` as AI traffic speed-limit data. `limit[]` is the default AI limit; `urban_limit[]` is used for urban roads; `max_limit[]` is the ceiling that posted signs cannot raise. This mod does not change the map's road signs or the player's speed-limit display.

The update preserves ordinary default speeds where they remain below the verified statutory ceiling, clamps over-high defaults, and adds/updates per-lane `max_limit[]` caps. For the United States, the caps use the latest IIHS statewide maximum table available at audit time, including listed exceptions and truck-specific limits. For Canada, each included province/territory uses representative posted or statutory ceilings and urban defaults. For Mexico, the shared federal road limits are applied consistently to all included state profiles: 110 km/h cars, 95 buses, 80 freight trucks, 50 km/h urban defaults.

## Scope and limitations

This is an AI-traffic realism pass, not a road-by-road sign database. State/provincial tables give legal maximums; actual limits may be lower on a particular road. Municipal roads, construction zones, night-only rules, special segments, and local signage need map-specific work. Mexico's federal figures do not substitute for state/municipal road rules. SCS's data model has only `local_road`, `divided_road`, and `freeway`, so some real-world road categories cannot map one-to-one.

Large trucks in British Columbia and Ontario have also been capped at 105 km/h to represent the required speed limiter; this is a vehicle limiter requirement, separate from the posted road limit. Quebec's 100 km/h unposted autoroute limit is already below that limiter.

## Sources

- SCS country speed-limit and `max_limit` documentation: https://modding.scssoft.com/wiki/Games/ETS2/Modding_guides/1.25
- SCS game-data directory reference: https://modding.scssoft.com/wiki/Documentation/Engine/Game_data
- United States maximum posted limits (IIHS, November 2026): https://www.iihs.org/research-areas/speed/speed-limit-laws?lv=true
- Mexico federal highway speed limits, Article 134: https://mexico.justia.com/recursos/transito/reglamento-de-transito-en-carreteras-y-puentes-de-jurisdiccion-federal/titulo-cuarto/capitulo-ii/seccion-sexta/
- British Columbia default limits and heavy-truck speed limiters: https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/96318_05 and https://news.gov.bc.ca/releases/2024MOTI0044-000468
- Ontario highway limit changes and truck speed limiters: https://www.ontario.ca/page/raising-speed-limits-ontario-highways and https://www.ontario.ca/page/commercial-vehicle-safety-requirements
- Quebec default limits: https://www.quebec.ca/en/transports/traffic-road-safety/traffic-rules-tips-for-all-vehicles/speed-limit
- New Brunswick overview: https://www.gnb.ca/en/admin/about-nb/transportation.html
- Newfoundland and Labrador road users' guide: https://www.gov.nl.ca/motorregistration/files/drivers-driversandvehicles-driverlicensing-road-users-guide.pdf
- Nova Scotia driver's handbook: https://www.novascotia.ca/sns/rmv/handbook/DH-Chapter2.pdf
- Prince Edward Island rules of the road: https://www.princeedwardisland.ca/en/information/transportation-and-infrastructure/rules-of-the-road
- Yukon speed guidance: https://yukon.ca/en/driving-and-transportation/vehicle-and-road-safety/learn-why-you-should-not-speed-or-drive-aggressively

The map-specific `nascar` and `rc_nu` profiles were left unchanged because the project files do not identify them as a state, province, or territory, and they do not map reliably to the legal sources above.
