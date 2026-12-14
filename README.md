# cronologia-google

Gestiona tu cronología de Google de una forma más visual y provechosa.

La herramienta **no almacena** los datos del archivo `.json`: solo los despliega en tiempo real para su visualización y la gestión de los datos existentes.

## Privacidad

- Tu historial de ubicaciones es información muy sensible.
- Los datos se leen del archivo que tú eliges y se muestran en el momento; no se guardan.
- Evita subir tu `.json` a repositorios públicos, issues o servicios que no controles.

## Cómo obtener tu archivo de la Cronología

Desde 2024 Google guarda la Cronología en tu dispositivo, no en la nube.

**iPhone:** Google Maps → tu foto → Ajustes → Ubicación y privacidad → "Exportar datos de la Cronología".

**Android:** Ajustes del teléfono → Ubicación → Servicios de ubicación → Cronología → Exportar.

El resultado es un `Timeline.json`. Los exportes antiguos (`Records.json`, `Location History.json`) tienen otro formato.

## Proyectos relacionados

- [kurupted/google-maps-timeline-viewer](https://github.com/kurupted/google-maps-timeline-viewer)
- [Freika/dawarich](https://github.com/Freika/dawarich)
- [purarue/google_takeout_parser](https://github.com/purarue/google_takeout_parser)
- [alexattia/Maps-Location-History](https://github.com/alexattia/Maps-Location-History)
