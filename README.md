# H5P.Leaflet

An H5P library wrapper for **Leaflet 1.9.4**, the leading open-source JavaScript library for mobile-friendly interactive maps.

## Purpose

This library is a utility/dependency library (`runnable: 0`) designed to be preloaded by other H5P libraries that need to implement interactive maps, markers, and geographic visualizations. Packaging Leaflet as an independent H5P library avoids duplicate asset loading and ensures version consistency across different H5P content types.

## Library Details

- **H5P Machine Name**: `H5P.Leaflet`
- **Leaflet Version**: 1.9.4
- **Runnable**: No (`runnable: 0`)

## Usage

To use Leaflet in your H5P library, list `H5P.Leaflet` as a preloaded dependency in your library's `library.json` file:

```json
{
  "title": "Your Interactive Map Content Type",
  "machineName": "H5P.YourInteractiveMap",
  "majorVersion": 1,
  "minorVersion": 0,
  "patchVersion": 0,
  "runnable": 1,
  "preloadedDependencies": [
    {
      "machineName": "H5P.Leaflet",
      "majorVersion": 1,
      "minorVersion": 9
    }
  ]
}
```

Once declared as a dependency, Leaflet (`L`) will be available in the global scope when your library executes:

```javascript
// Inside your H5P library's JS file:
const map = L.map('map-container').setView([51.505, -0.09], 13);

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>'
}).addTo(map);
```

## Included Assets

- **JavaScript**: `leaflet/leaflet.js` (v1.9.4)
- **CSS**: `leaflet/leaflet.css` (v1.9.4)
- **Images**: Leaflet standard marker icons and images located in the `leaflet/images/` directory.

## License

- This H5P library wrapper is licensed under the same terms as the parent project.
- **Leaflet** itself is licensed under the [BSD 2-Clause License](https://github.com/Leaflet/Leaflet/blob/main/LICENSE).
