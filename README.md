# Trazada · seguimiento en directo

Página pública con la que la familia sigue en un mapa la ruta en moto de alguien que usa Trazada.

- Se abre con el enlace que envía la app: `https://k-pax182.github.io/trazada-seguimiento/?t=CÓDIGO`
- Muestra la posición, el recorrido hecho, la ruta prevista, la velocidad, los km que quedan, la hora de llegada y la batería del móvil.
- Sólo puede leer el seguimiento cuyo código secreto va en el enlace (función `live_get` de la base de datos). Cuando el seguimiento termina o caduca, deja de mostrar la posición.
- En castellano o en catalán, según el idioma del móvil de quien la abre.

Mapas: OpenFreeMap · © OpenMapTiles · datos © colaboradores de OpenStreetMap. Librerías: MapLibre GL y supabase-js (desde jsDelivr).
