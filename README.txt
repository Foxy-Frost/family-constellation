FAMILY CONSTELLATION — initial web prototype

1. Unzip. Upload index.html, style.css, config.js and map.js to the root of a GitHub repository. In Settings > Pages select Deploy from a branch, main, / (root). Open the resulting HTTPS URL and verify it works before embedding.
2. In DAKboard custom screen editor add a Website/iframe block, paste the URL, and expand it to full screen. Exact menu wording may vary. Keep the existing screen as a backup.
3. For a local test, run python -m http.server 8000 in this folder and open http://localhost:8000.

Public hosting exposes the names and city centers in config.js. Replace names with aliases or use private hosting if desired. Never add live location coordinates or Life360 credentials to this public site. Phase 2 is not implemented; it needs a private authenticated backend and consent of participants.

Map geometry: US Atlas / Census, via jsDelivr. D3 Albers USA projection includes Alaska and Hawaii insets. Radar: Iowa Environmental Mesonet NEXRAD WMS; six requested time frames, five minutes apart. Temperatures: Open-Meteo. Alerts: NWS active alerts by city center. All need internet access. The radar endpoint, historical TIME behavior, CORS, actual coverage and DAKboard embedding have not been tested in a live browser. Radar colors are native source colors, not calibrated intensity bins; the legend is illustrative. Alaska/Hawaii radar may be incomplete. This is not an emergency warning system. Use official alerts independently.

Edit config.js to change city centers, label offsets, pixel size or refresh interval. Temperatures and alerts refresh every five minutes. Missing data is indicated rather than fabricated. No actual Life360 connection is included.
