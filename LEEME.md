# Meteo en ruta

Una sola página (`index.html`), sin servidor. Ábrela en el navegador o súbela a cualquier hosting estático (GitHub Pages, Netlify…).

## Cómo funciona
1. **Ruta**: Google Routes API con `TRAFFIC_AWARE_OPTIMAL` y la hora de salida, así que la duración incluye el tráfico previsto. Cada tramo del recorrido recibe su parte del tiempo según su longitud, y así se sabe en qué punto estarás en cada minuto.
   Sin clave de Google se usa OSRM (OpenStreetMap), que no tiene en cuenta el tráfico.
2. **Puntos meteo**: unos 90 puntos repartidos por la ruta (como mucho uno cada 5 km), pedidos a Open-Meteo en una sola llamada.
3. **Previsión**: para cada fila (cada 15, 30 o 60 min) se coge el punto más cercano y se interpola la previsión horaria a la hora exacta en que pasarás por allí.
4. **Fiabilidad**: se compara el modelo elegido con ECMWF, ICON y GFS (si coinciden en lluvia sí/no y en temperatura).
5. **Avisos**: nieve, hielo y heladas, niebla, lluvia fuerte, rachas de ≥60 y ≥80 km/h, tormenta.
6. **Paradas**: automáticas (cada 2 h, 2 h 30, 3 h, 3 h 30 o 4 h) o elegidas por ti escribiendo una dirección (por ejemplo, «Estación de servicio Pina de Ebro»). Cada parada puede durar distinto tiempo. La DGT recomienda parar cada 2 h o 200 km.
7. **Deslizador** para mover la salida ±12 h y **búsqueda de la mejor hora de salida**, sin volver a calcular la ruta.

## Clave de Google (opcional)
En Google Cloud Console, activa **Routes API** y **Maps JavaScript API** y crea una clave restringida a tu dominio. Pégala en *Opciones*. Se guarda solo en tu navegador.
Hay un crédito gratuito mensual. Un viaje = 1 llamada a Routes y 1 carga de mapa.

## Previsión
Open-Meteo es gratis para uso no comercial y no necesita clave. Para uso comercial hace falta su plan de pago.
