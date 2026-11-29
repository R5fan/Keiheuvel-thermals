# Keiheuvel thermals

Thermal hotspots and a thermal-likelihood heatmap around Keiheuvel airfield (EBKH, Balen, Belgium), built from glider flights (IGC files from WeGlide). Started with 10 flights (Aug – Oct 2026); more will be added.

**Map:** https://r5fan.github.io/Keiheuvel-thermals/ — tap **GPS** to show your position and track (allow location in the browser).

## Files
- `files/Keiheuvel_thermal_hotspots.cup` — hotspots as waypoints (XCSoar / OpenSoar / LX)

## Method
A climb is circling of at least 60 s with at least 80 m gain, counted only after release (winch or aerotow) or after the engine stopped. Climbs within 2.5 km are grouped into a hotspot when enough different flights, pilots and days used them; the threshold grows with the number of flights. The heatmap shows, per 1 km square, how often a glider passing within 1.5 km found a climb compared with the area average, for the whole day or a time window (before 12:30, 12:30–15:00, after 15:00, Belgian local time).

**Ground source** view: wind is measured from the drift of each glider's circles, and each thermal is traced back down using climb rate plus glider sink, to field elevation (flat Kempen terrain assumed, within 100 km).

Airspace: Belgian weekend airspace from SoaringWeb (lower limits up to FL95). Airfields: OpenAIP.

With few flights this is an early pattern, not a guarantee. Use for planning only.
