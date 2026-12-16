# Maintaining your website

Upload your photos to assets/images/ with these names: profile.jpg, modelling.jpg, experiments.jpg, fieldwork.jpg. Upload your CV as assets/CV.pdf. The placeholders disappear automatically when the files exist.

Edit data/updates.json to add news. Replace the empty array with entries like the example below (fictional template, not published):

```json
[{"date":"2026-12-16","category":"Laboratory","title":"Your update title","description":"A short public description.","image":"assets/images/update.jpg","imageAlt":"Description of photograph"}]
```

Image and imageAlt are optional. Separate multiple entries with commas. Dates use YYYY-MM-DD. Updates sort newest first. Only include information approved for public release.

Edit index.html for biography, publications and research descriptions. Edit style.css for colors and layout. Preview through GitHub Pages after merging to main, or serve locally with python -m http.server 8000 and open http://localhost:8000.