# Virus X: Madrid, zona cero

Trabajo de Big Data. **Entrega: sábado 12 de diciembre de 2026.** Entregable: un único notebook, `virus_x_madrid.ipynb`. Datos limpios en CSV (`limpios/tablas/`), sin base de datos. **Se entregan `datos/` (originales), `limpios/` (tablas limpias) y el notebook.** El apartado 2.1 "Limpieza" del notebook lee `datos/` y escribe `limpios/`; desde 2.2 solo se usa `limpios/`. No crear scripts aparte. `datos/` contiene solo lo que usa la limpieza (más los PDF de ENE-COVID y del padrón); `FUENTES.tsv` lo describe.
`DUDAS_PENDIENTES.md` recoge las decisiones y **manda sobre este fichero** si se contradicen.

## Qué es
Se analiza la COVID-19 en el municipio de Madrid con datos reales y, con ese conocimiento, se simula un brote ficticio (Virus X). Ambientación de **ficción zombi solo en la narración** (recuadros "PARTE DE SITUACIÓN"); el análisis es sobrio y se separa siempre lo real de lo simulado.
La autora plantea, interpreta y defiende los resultados: el código tiene que ser algo que pueda explicar.

**Pregunta general:** ¿cómo se propagaría un brote nuevo por Madrid y qué decisiones espaciales lo frenarían mejor?

## Alcance
| Bloque | Contenido | Estado |
|---|---|---|
| 0 y 1 | Portada, configuración, historia y glosario | ✅ |
| 2 | Solo preparación: 2.1 limpieza (lee `datos/`, escribe `limpios/`) y 2.2 carga. Nada de análisis aquí | ✅ |
| 3 | P1 densidad y mayores (Spearman) ✅; P2 despegue y detección (curva 2020 + ENE-COVID; falta método del inicio); P3 Moran y LISA; P4 tiempo de duplicación | En curso |
| 4 | 4.1 ZBS→barrio ya movido aquí. SEIR **determinista** por barrio (solo vecindad; el metro se quitó a petición de la autora). Ajustar β y acoplamiento en la segunda ola, con un tramo reservado para validar | Pendiente |
| 5 | 5.1 hospitales (mapa de distancia a los 48 hospitales del registro de centros, de cualquier tipo; sin camas ni nombres) ya movido aquí; saturación con la ocupación provincial. E1 zona cero (una simulación por barrio); E2 confinar los barrios más afectados | Pendiente |
| 6 | Conclusiones y limitaciones | Limitaciones en borrador |

**Fuera:** Rt de Cori, modelo estocástico, bootstrap, vacuna como escenario, regresión de factores, metro (cualquier uso), clasificar hospitales por tipo, β por periodos, ISCIII, secciones censales.
**Orden de recorte:** confinamiento → validación formal. Nunca se recortan la interpretación ni las limitaciones.

## Entorno
Conda `virusx`, Python 3.12 (`/opt/miniconda3/envs/virusx`), kernel "Python (virusx)". Versiones en `requirements.txt`.
Ejecutar entero: `/opt/miniconda3/envs/virusx/bin/jupyter nbconvert --to notebook --execute --inplace virus_x_madrid.ipynb`

## Carpetas
`datos/` originales, no se modifican (URL y fecha en `datos/FUENTES.tsv`) · `limpios/` CSV limpios en `tablas/`, geometrías en `mapas.gpkg` y simulaciones · `figuras/` PNG · `documentacion/` guía de librerías (solo funciones usadas, cada una con su ejemplo de la documentación oficial; se genera desde `/private/tmp/claude-501/s/966668091880/guia/build.py`, que puede no existir) y `origen_columnas.md`.

## Resultados de la auditoría (10/12/2026)
- **Barrios:** el mapa y el padrón usan códigos distintos con el mismo aspecto (`201` es del distrito 20 en el mapa y del 2 en el padrón). Clave común `cod_barrio` = distrito × 100 + último dígito de `COD_BAR`. Casan 131 de 131.
- **ZBS:** 134 en la capital (no 40). Solo Valderribas se sale de forma apreciable (6 %). Todas tienen polígono.
- **COVID:** códigos sin ceros iniciales en las series semanales; el 28/07/2020 viene sin códigos (se recuperan por nombre). ZBS y distritos coinciden (diferencia máxima 0,09 %). Fechas semanales con saltos de 6, 8 y 14 días: dividir siempre por los días transcurridos.
- **Distritos:** `municipios_y_distritos_madrid_20.zip` trae otra geometría de los 21 distritos, casi idéntica (solape mínimo del 95 %). Se usa la del Ayuntamiento.
- **Reparto barrio-ZBS por superficie:** error mediano de población del 10 %, pero superior al 80 % en zonas grandes de la periferia. Por eso el bloque 3 va por ZBS.
- **Hospitales:** solo el registro de centros, todos los tipos que empiezan por "Hospital" (en la COVID se usaron todos): 48. No incluye el Gómez Ulla (Defensa). Mediana 1,2 km; 289.000 personas a más de 3 km.
- **Seroprevalencia:** provincia de Madrid, ronda 3, test rápido: 11,7 % (IC 95 % 10,3–13,3). Detección en la primera ola ≈ 10 %.
- **Estancia media (ley de Little, provincia, septiembre a diciembre de 2020):** 9,8 días.
- **Segunda ola:** empieza a crecer en agosto y el pico es el 22/09/2020. Una ventana que empiece en septiembre deja fuera casi toda la subida.

- **Metro:** eliminado del trabajo (13/12/2026), y también el catálogo de camas. En esto `DUDAS_PENDIENTES.md` está desactualizado: manda lo de aquí.
- **Acumulados que bajan:** se corrigen con el mínimo de los valores posteriores (conserva el total). Celda vacía = menos de 6 casos probablemente, no cero.

## Tablas limpias
La autora quiere los CSV **solo con columnas que se usen**: no añadir columnas sin un uso concreto. El notebook lee con `tabla("nombre")` o `tabla("nombre", con_mapa=True)` (apartado 2.2). Las columnas que se guardan están en `COLUMNAS` (2.1.8). **El bloque 2 debe ser corto: la autora lo ha pedido muchas veces. No añadir comprobaciones, tablas resumen ni texto extra ahí.** Ejecutar el notebook sobrescribe los CSV de `limpios/tablas/`. Los códigos (`cod_zbs` incluido) son enteros. Origen y cálculo de cada columna: `documentacion/origen_columnas.md`. `casos_*` es una sola serie: diaria hasta el 01/07/2020 y semanal después; comparar con `nuevos_dia`.

## Reglas
- **Cada decisión del código debe poder verse en una salida del propio notebook.** Si algo no se ve, no se escribe. Textos cortos: la autora los quiere simples, de nivel estudiante.
- Responder en español, claro y sin sobreingeniería. No inventar datos, cifras ni URLs.
- Cruzar por código, nunca por nombre. EPSG:25830 para medir y EPSG:4326 solo para mapas web.
- Cada resultado: pregunta → método → gráfico → interpretación (H₀ y p-valor si procede) → limitación.
- Cada resultado clave tiene versión estática. Simulaciones guardadas en `limpios/`.
- Nivel de referencia: notebooks de clase 3-I y 3-II (en `~/Downloads`).

Es estudiante de 4º curso, audita el trabajo y elimina los dejes de IA que aparezcan en el documento
Cerciórate de seguir en la línea de estilo del estudiante, sin dejar espacios innecesarios y con el vocabulario técnico adecuado que utiliza en el notebook. 

Si existen metadatos que den autoría a claude/claude code eliminarlos por completo (del conjunto de datos y del notebook)