# CroIntelli — Crop Intelligence prototype

## Run it
Unzip the folder and open `index.html` in a modern web browser.

## Deploy on Vercel
1. Upload `index.html`, `style.css`, `script.js` and `README.md` to a GitHub repository.
2. In Vercel, select **Add New → Project** and import the repository.
3. Use the repository root as the project directory. No framework or build command is needed for this static site.
4. Deploy, then test the public website on a phone and computer.

## Working in this prototype
- Responsive farmer dashboard.
- Farm input form: district, crop, moisture, soil temperature, rainfall and planting date.
- Soil photograph preview only.
- Demonstration report using simple, transparent example rules.
- Example weather display.
- ESP32 and sensor integration status cards.
- Five-stage CroIntelli architecture.

## Important limitations
This is a front-end demonstration, not a complete AI system:
- Weather values are illustrative, not live forecasts.
- No physical ESP32 or sensor is connected.
- Soil photographs are previewed only; there is no soil image classification.
- The report uses simple example rules, not trained or validated machine learning.
- No satellite data service or database is connected.
- Do not use sample outputs as agronomic advice. Validate future models with representative Rwandan field data, laboratory soil measurements and qualified agricultural expertise.

## Future development
1. Connect an ESP32 through a secure backend API.
2. Add a database for farmer profiles, fields and sensor readings.
3. Integrate a reliable weather data source.
4. Add satellite data for field monitoring.
5. Train and validate soil and crop models using reference datasets.
6. Review recommendations with local agronomists and extension officers.
