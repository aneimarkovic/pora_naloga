# MapLibreNative
### Zakaj MapLibre native
Ker je zemljevid osrednji element naše aplikacije, bi bila uporaba komercialnih ponudnikov nesmiselna. Z rastjo števila uporabnikov bi nastali nezaželjeni (in nepotrebni) stroški infrastrukture. Zraven tega bi uporaba večjih ponudnikov lahko vodila v odvisnost od ekosistema posameznega ponudnika, zaradi česar bi kasnejša menjava platforme bila otežena.
### PREDNOSTI:
- Hitrost: težke operacije so implementirane v c++ (jedro)
- Zastonj
- multiplatformnost (Android, IOS, Windows, Linux, macOS)
- Preprostost za uporabo
- Deluje brez povezave 
### SLABOSTI: 
- Slabša dokumentacija (manj primerov uporabe)
- Nekateri navajajo kot slabost prevelika podobnost MapBox (Osebno mnenje)
### LICENCA:
**BSD 2-Clause License**
#### Kaj lahko delamo z kodo: 
- Uporabljaš
- Spreminjaš
- Prodajaš
- Zapreš kodo
#### Pogoji:
- Navesti obvestilo o avtorskih pravicah (pri deljenju moras vključiti v dokumentacijo)
#### KOT JE (AS IS)
- Nimamo jamstva da bo delalo kot treba za naš primer.

![license simplified](images/license_simplified.png)
### ŠTEVILO UPORABNIKOV:
Uporablja se v aplikacijah na [povezavi](https://madewithmaplibre.com/showcase) navedeno 78 "večjih" bolj znanih projektov oz. uporabnikov:
- Instagram Discovery (Deljenje lokacije znotraj Instagrama)
- Facebook (Lokacije poslovnih subjektov)
- Microsoft (Bing Maps)
- Amazon 
- Dhl 
- Lyft
- AccuWeather
### PROSTORSKA IN ČASOVNA ZAHTEVNOST: 
#### Prostorska: 
5-10MB za samo knjiznico, kasneje je odvisno od, zemljevida in števila elementov na zemljevidu.  
#### Časovna:
O(n) za prikaz, kjer je n stevilo elementov. Elementi se prikazujejo z pomočjo OpenGL ali Vulkan.
### VZDRŽEVANJE: 
Vzdrževanje projekta je aktivno zadnji komit je bil izveden 9.12.2025:
![last commit](images/last_commit.png)\
Na projektu, sodelujejo tako samostojni razvijalci, kot razvijalci iz podjetij (AWS, Microsoft...), ki so prav tako sponzorji in omogočajo t.i. nagrade (Bounties):
![sponsors](images/sponsors.png)\
Pri maplibre navajajo, da naj bi število članov oz. razvijalcev preseglo 1000, kar se lahko porazdeli med različne platforme in tehnologije.
![number of members](images/number_of_devs.png)
### PRIMERI UPORABE
**Priprava podatkov:**\
Podatki so najprej bili kot geojson razdeljeni po občinah (212 datotek, skupna velikost 13GB) z orodjem tippecanoe "zgradimo" .mbtiles datoteko (specificiramo sistem (EPSG4258), maxZoom, minZoom), ki predstavlja podatke na zemljevidu v posameznem tilu. Da ne naložimo 1.2GB podatkov v ram si lahko pripravimo "server", ki nam izvaja querye na podlagi tega, kje na zemljevidu se nahajamo. \
**Testiranje podatkov:** \
Z orodjem QGIS lahko odpremo in preverimo datoteko .mbtiles
![Zoome out](images/QGIS_zoomed_out.png)
![Zoomed in](images/QGIS_zoomed_in.png)
Vkljucimo v projekt
```gradle 
dependencies {
        ...
        implementation 'org.maplibre.gl:android-sdk:11.11.0'
        ...
    }
```
Spremenljivka, ki hrani podatke o naši mapi
```kotlin
 private lateinit var mapLibreMap: MapLibreMap
```
Inicializacija spremenljivke v callback-u (Ko se mapa nalozi)
```kotlin
    override fun onMapReady(map: MapLibreMap) {
        mapLibreMap = map;
    }
```
Specifikacija izgleda mape (style) v json formatu
``` json
        val styleJson = """
            {
              "version": 8,
              "sources": {
                "osm-tiles": {
                  "type": "raster",
                  "tiles": [
                    "https://tile.openstreetmap.org/{z}/{x}/{y}.png" //Rasterski zemljevid Pridobimo iz openstreetmap api
                  ],
                  "tileSize": 256,
                  "attribution": "© OpenStreetMap contributors"
                },
                
                //Lokalne parcele (Polygon-s)
                "lokalne-parcele": {
                  "type": "vector",
                  "tiles": [ "http://localhost:8080/{z}/{x}/{y}.pbf" ],
                  "minzoom": 12, 
                  "maxzoom": 18
                }
              },
              "layers": [
                {
                  "id": "osm-sloj",
                  "type": "raster",
                  "source": "osm-tiles",
                  "minzoom": 0,
                  "maxzoom": 19
                },
                
                //Transparenten sloj, ki nam poenostavi zaznavanje klika na parcelo
                {
                   "id": "parcele-fill-klik",  
                   "type": "fill",            
                   "source": "lokalne-parcele",
                   "source-layer": "parcele", 
                   "paint": {
                     "fill-color": "#000000", 
                     "fill-opacity": 0.0       
                   }
                },
              
              //Sloj parcel
                {
                  "id": "parcele-crte",
                  "type": "line",
                  "source": "lokalne-parcele",
                  "source-layer": "parcele", 
                  "paint": {
                    "line-color": "#2e2114",
                    "line-width": 1
                  }
                }
              ]
            }
            """
```
``` kotlin

        //Nastavljanje stila mapi in nastavljanje default camera position
        mapLibreMap.setStyle(Style.Builder().fromJson(styleJson)) {
            //Preset position
            mapLibreMap.cameraPosition = CameraPosition.Builder()
                .target(LatLng(46.56, 15.64))
                .zoom(14.0)
                .build()
        }

        //Min zoom out
        mapLibreMap.setMinZoomPreference(6.5)
        //Max zoom in
        mapLibreMap.setMaxZoomPreference(17.0)
        //Disable rotation
        mapLibreMap.uiSettings.isRotateGesturesEnabled = false
```
![map on start](images/map_on_start.png)
![Map on start zoomed out](images/zoom_out.png)\
Dodajanje novega layerja in vira podatkov (kontejner za geometrijo), ki bo zapolnil parcelo.
``` kotlin
        val selectionSourceIndex = "selected-plot-source"
        val selectionLayerIndex = "selected-plot-fill"

        mapLibreMap.getStyle { style ->
            //Stilu dodamo vir (kontejner za tocke)
            val selectionSource = GeoJsonSource(selectionSourceIndex)
            style.addSource(selectionSource)

            //Ustvariko fillLayer, da bomo lahko obarvali polygon (nastavimo barvo in opacity)
            val fillLayer = FillLayer(selectionLayerIndex, selectionSourceIndex)
            fillLayer.setProperties(
                PropertyFactory.fillColor("#33B5E5".toColorInt()),
                PropertyFactory.fillOpacity(0.5f)
            )

            //sloj dodamo pod sloj z indeksom "parcele-crte", ce ta ze obstaja, ce ne pa samo dodamo
            if(style.getLayer("parcele-crte") != null){
                style.addLayerBelow(fillLayer, "parcele-crte")
            } else{
                style.addLayer(fillLayer)
            }
        }
```
Primer klika in postavljanja Marker-ja na zemljevid:
``` kotlin
        mapLibreMap.addOnMapClickListener { latLng -> 
            val markerOptions = MarkerOptions()
                .position(latLng)
                .title("Marker title")
                .snippet("Text text text")
            mapLibreMap.addMarker(markerOptions)
        true}
```
![Example of a marker](images/marker_example.png)\
Primer pridobivanja podatkov o parceli in barvanje njene prostornine
``` kotlin
        mapLibreMap.addOnMapClickListener { latLng ->
            //Dobimo tocko klika
            val point = mapLibreMap.projection.toScreenLocation(latLng)
            val touchSize = 5f
            //Dolocimo pravokotnik dotika
            val touchRect = RectF(point.x - touchSize, point.y + touchSize, point.x + touchSize, point.y - touchSize)

            //Pridobimo feature-je V tem obmocju
            val features = mapLibreMap.queryRenderedFeatures(touchRect, "parcele-fill-klik")
            mapLibreMap.getStyle { style ->
                val source = style.getSourceAs<GeoJsonSource>("selected-plot-source")
                if(features.isNotEmpty()) {
                    //Vzamemo prvega in njegovo geometrijo
                    val feature = features[0]
                    val geometry = feature.geometry()
                    //Properties to json podatki iz baze, ki pripadajo feature-ju
                    val properties = feature.properties()
                    if(properties!!.has("label")) {
                        binding.labelInfo.text = properties.get("label").toString()
                    }
                    if(properties.has("nationalCadastralReference")) {
                        binding.cadastralReferenceInfo.text = properties.get("nationalCadastralReference").toString()
                    }
                    if(properties.has("validFrom")) {
                        val dateString = properties.get("validFrom").asString.dropLast(1)
                        val dateTime: LocalDateTime = LocalDateTime.parse(dateString)
                        val formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy")
                        val date: String = dateTime.format(formatter)
                        binding.validFromInfo.text = date
                    }
                    if(properties.has("areaValue")) {
                        binding.areaSizeInfo.text = "${properties.get("areaValue").toString()} m2"
                    }
                    //"Pobarvamo polygon parcele"
                    if (geometry is org.maplibre.geojson.Polygon || geometry is MultiPolygon) {
                        source?.setGeoJson(Feature.fromGeometry(geometry))
                    }
                } else {
                    source?.setGeoJson(FeatureCollection.fromFeatures(arrayOf()))
                }
            }
            true
        }
```
![Parcel on click](images/parcel_on_click.png)