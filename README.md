# T.I.D.E.BOT 2.0

**The Marine Intelligence and Environmental Monitoring Platform**

T.I.D.E.BOT means **Trash Inspection and Debris Extraction Bot**. This GitHub Pages-ready build upgrades the supplied website while retaining its original research and prototype documentation.

## What's included

- Existing interactive lab, prototype illustration, research content, documentation, and team pages.
- Mission Control with simulated directional controls, speed setting, mission clock, and simulated battery estimate.
- A Pachoca reference map with clearly identified illustrative route and observation markers.
- Environmental observation form with browser-local storage and CSV export.
- Experimental trial register, collection-efficiency and collection-rate calculations, charting, and CSV export.
- Component explorer covering the documented electronics, propulsion, flotation, structure, and collection parts.
- A read-only Web Bluetooth telemetry connection scaffold. It requires the BLE service and readable/notifiable characteristic UUIDs from the actual firmware.
- Responsive layouts and reduced-motion support.

## Important data and hardware boundaries

- The mission simulator is not connected to the physical vehicle. Its controls only operate the on-screen demonstration.
- The BLE scaffold is read-only. It does not send propulsion or motor commands.
- The map's center is an approximate barangay reference coordinate for Pachoca, not a live GPS fix, surveyed shoreline boundary, or verified mission route.
- Map route and observation pins are illustrative sample overlays.
- Environmental records are entered by the research team. No weather, wind, wave, or water-quality sensor feed is claimed.
- The performance workspace starts empty. Records entered by the user are marked as measured; optional demonstration records are explicitly tagged `SAMPLE` and excluded from measured-trial summary calculations.
- All records are stored in the current browser's `localStorage`. They do not automatically sync between devices. Export CSV backups regularly.
- The original research text and component details have not been supplemented with invented findings, references, test results, or unverified electrical specifications.

## Run locally

1. Download or clone this folder.
2. Open `index.html` in a modern browser.
3. An internet connection is needed for the Leaflet map library, OpenStreetMap map tiles, and the original page's externally hosted resources. The rest of the local interface remains available if the map cannot load.

For a local web server, from this folder run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy with GitHub Pages

1. Create or open the GitHub repository for the project.
2. Upload the contents of this folder so `index.html` is at the repository root.
3. Commit and push the files to the branch you want to publish (commonly `main`).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the branch and `/ (root)` folder, then save.
7. Wait for GitHub Pages to publish and open the URL shown in the Pages settings.

GitHub Pages serves the site over HTTPS, which is required by browsers that support Web Bluetooth. Web Bluetooth support varies by browser and device. The map and other CDN-based assets also require an internet connection.

## BLE telemetry setup notes

The page deliberately does not guess the Arduino firmware's BLE identifiers or packet format. Before connecting, obtain the actual service UUID and a readable or notifiable characteristic UUID from the firmware documentation. The interface validates the UUID format and then asks the browser to select a BLE device. It only reads characteristic values and displays the received text. It does not transmit commands. A successful BLE connection is not proof that sensors are calibrated or that the prototype is safe to operate.

## Performance calculations

- **Collection efficiency (%)** = collected waste mass ÷ available waste mass × 100.
- **Waste collection rate (g/min)** = collected waste mass ÷ operating duration.
- **Obstacle detection rate (%)** = detected obstacles ÷ (detected + missed obstacles) × 100, where the denominator is greater than zero.

Use consistent units and a documented sampling protocol across all trials. Qualitative stability observations are not converted into numeric scores.

## External resources

- Leaflet 1.9.4 for the interactive map.
- OpenStreetMap contributors for map tiles.

The project itself is static HTML, CSS, and JavaScript. No backend server or account is required.
