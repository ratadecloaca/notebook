# De dónde sale cada columna de las tablas limpias

Las tablas están en `limpios/tablas/` y las crea el apartado 2.1 (Limpieza) del notebook a partir de los ficheros de `datos/`. Este documento explica, columna por columna, de qué fichero original sale cada dato y si se ha copiado o calculado.

## Resumen

Las 8 tablas suman **31 columnas**:

| Tipo | Qué significa | Columnas |
|---|---|---|
| **Copiada** | El dato está tal cual en el fichero original; solo cambia el nombre de la columna | 9 |
| **Copiada y limpiada** | El dato está en el original, pero se ha corregido su formato o sus errores | 11 |
| **Calculada** | No existe en ningún fichero original: se obtiene con una operación | 11 |

Todas las columnas calculadas salen de datos oficiales. No se ha añadido ningún dato inventado. Lo único supuesto es el reparto de población dentro de cada barrio (ver `barrio_zbs`).

## Ficheros originales

Todos están en `datos/`. La URL y la fecha de descarga de cada uno están en `datos/FUENTES.tsv`.

| Fichero | Qué es | Organismo |
|---|---|---|
| `distritos_ayto.zip` | Mapa de los 21 distritos | Ayuntamiento de Madrid |
| `barrios_ayto.zip` | Mapa de los 131 barrios | Ayuntamiento de Madrid |
| `padron_2020_01.csv` | Padrón de enero de 2020, por sección censal y edad | Ayuntamiento de Madrid |
| `zonas_basicas_salud.zip` | Mapa de las Zonas Básicas de Salud (ZBS) | Comunidad de Madrid |
| `covid19_tia_zonas_basicas_salud.csv` y `..._s.csv` | Casos COVID por ZBS: diaria y semanal | Comunidad de Madrid |
| `covid19_tia_muni_y_distritos.csv` y `..._s.csv` | Casos COVID por distrito: diaria y semanal | Comunidad de Madrid |
| `centros_servicios_establecimientos_sanitarios.xlsx` | Registro de centros sanitarios, con tipo y coordenadas | Ayuntamiento de Madrid |
| `capacidad_asistencial_historico.csv` | Ocupación diaria de camas por provincia | Ministerio de Sanidad |

---

## `distritos.csv` — 21 filas, una por distrito
Fichero original: `distritos_ayto.zip`.

| Columna | Tipo | Columna original | Qué se ha hecho |
|---|---|---|---|
| `cod_distrito` | Copiada y limpiada | `COD_DIS` | Venía como texto (`"17"`); se pasa a número (`17`) |
| `distrito` | Copiada | `NOMBRE` | Nada |

## `barrios.csv` — 131 filas, una por barrio
Ficheros originales: `barrios_ayto.zip` y `padron_2020_01.csv`, más los hospitales.

| Columna | Tipo | Columna original | Qué se ha hecho |
|---|---|---|---|
| `cod_barrio` | **Calculada** | `CODDIS` y `COD_BAR` (mapa) | `cod_distrito × 100 + última cifra de COD_BAR`. Ejemplo: distrito 2, barrio 1 → `201` |
| `barrio` | Copiada | `NOMBRE` (mapa) | Nada |
| `cod_distrito` | Copiada y limpiada | `CODDIS` (mapa) | De texto a número |
| `poblacion` | **Calculada** | `EspanolesHombres`, `EspanolesMujeres`, `ExtranjerosHombres`, `ExtranjerosMujeres` (padrón) | Se suman las cuatro columnas (vacío = 0) y después todas las filas del barrio (`COD_DIST_BARRIO`) |
| `densidad` | **Calculada** | `poblacion` y el polígono del barrio | `poblacion / superficie en km2`. La superficie se mide sobre el polígono en metros (EPSG:25830) |
| `pct_65` | **Calculada** | `COD_EDAD_INT` y las cuatro columnas del padrón | `100 × habitantes de 65 años o más / poblacion` |
| `dist_hosp_km` | **Calculada** | Polígono del barrio y tabla `hospitales` | Distancia en línea recta, en km, desde el centro del barrio hasta el hospital más cercano |

**Por qué hay que calcular `cod_barrio`.** El mapa y el padrón usan códigos de barrio con el mismo aspecto pero distinto significado. En el mapa, `201` es un barrio del distrito 20; en el padrón, del distrito 2. El código calculado sigue el formato del padrón, y así casan los 131 barrios.

## `zbs.csv` — 134 filas, una por Zona Básica de Salud
Fichero original: `zonas_basicas_salud.zip`. Trae todas las ZBS de la Comunidad; se quedan las que tienen más de la mitad de su superficie dentro del municipio.

| Columna | Tipo | Columna original | Qué se ha hecho |
|---|---|---|---|
| `cod_zbs` | Copiada y limpiada | `codigo_geo` | Se quitan espacios y se pasa a número (`"001"` → `1`) |
| `zbs` | Copiada | `zona_basic` | Nada |
| `poblacion` | Copiada | `pob_pad19` | Nada. Ojo: es el padrón de **2019**; la de `barrios` es de 2020 |

## `barrio_zbs.csv` — 228 filas, una por cada trozo de barrio dentro de una ZBS
No existe en ningún fichero original: **las tres columnas son calculadas**. Se obtienen superponiendo el mapa de barrios y el de ZBS (`gpd.overlay`).

| Columna | Tipo | De dónde sale |
|---|---|---|
| `cod_barrio` | **Calculada** | Barrio al que pertenece el trozo |
| `cod_zbs` | **Calculada** | ZBS a la que pertenece el trozo |
| `peso_zbs` | **Calculada** | Parte de la población de la ZBS que vive en ese trozo |

Cálculo de `peso_zbs`, paso a paso:
1. Población del trozo = `poblacion del barrio × (superficie del trozo / superficie del barrio)`.
2. `peso_zbs` = población del trozo / suma de la población de todos los trozos de esa ZBS.
3. Los pesos de cada ZBS suman 1. Sirve para repartir los casos de una ZBS entre sus barrios: `casos del barrio = Σ casos de la ZBS × peso_zbs`.

Se descartan los trozos de menos de 30.000 m²: las dos capas no coinciden del todo en los bordes y el corte deja trozos muy pequeños que no son terreno real compartido.

**Supuesto:** la población se reparte de forma uniforme dentro de cada barrio. Es lo único de las tablas que no sale directamente de un dato oficial.

## `casos_zbs.csv` — 27.195 filas, una por ZBS y fecha
Ficheros originales: `covid19_tia_zonas_basicas_salud.csv` (diaria, del 26/02/2020 al 01/07/2020) y `covid19_tia_zonas_basicas_salud_s.csv` (semanal, del 26/05/2020 al 29/03/2022).

| Columna | Tipo | Columna original | Qué se ha hecho |
|---|---|---|---|
| `cod_zbs` | Copiada y limpiada | `codigo_geometria` | Se pasa a número, porque la serie semanal perdió los ceros iniciales (`"1"` en lugar de `"001"`): así los dos son `1`. El 28/07/2020 vino sin código y se recupera por el nombre (`zona_basica_salud`) |
| `fecha` | Copiada y limpiada | `fecha_informe` | Se quita la hora y se deja solo el día |
| `acumulados` | Copiada y limpiada | `casos_confirmados_totales` | Si un valor es mayor que alguno posterior, se baja a ese valor posterior (ver abajo) |
| `nuevos_dia` | **Calculada** | `acumulados` y `fecha` | `(acumulados − acumulados del dato anterior) / días entre las dos fechas` |

**Las dos series se unen en una:** diaria hasta el 01/07/2020 y semanal después. Por eso `nuevos_dia` se divide por los días transcurridos: puede ser 1 día (serie diaria) o 6, 7, 8 o 14 días (serie semanal). En la parte semanal, `nuevos_dia` es la **media diaria** de esa semana, no los casos de un día concreto.

**Corrección de `acumulados`.** Un total acumulado no puede bajar. Si baja, es porque el registro se corrigió después, y la cifra buena es la posterior. Ejemplo: 100, 95, 98 → 95, 95, 98. Así no salen casos nuevos negativos y el total final de cada zona no cambia. Afecta al 5 % de las celdas de la serie diaria y al 0,2 % de la semanal.

**Filas que faltan.** Al principio de la serie hay fechas sin dato publicado para algunas zonas. El primer valor publicado nunca baja de 6, así que probablemente significan "menos de 6 casos", no cero. Esas filas se han quitado. Por la misma razón, la primera fila de cada zona no tiene `nuevos_dia`: no hay dato anterior con el que comparar.

**Columnas del original que no se usan:** `casos_confirmados_ultimos_14dias`, `tasa_incidencia_acumulada_ultimos_14dias` y `tasa_incidencia_acumulada_total`. Se pueden obtener de los acumulados y la población, así que se calculan cuando hagan falta.

## `casos_distritos.csv` — 4.321 filas, una por distrito y fecha
Ficheros originales: `covid19_tia_muni_y_distritos.csv` (diaria) y `covid19_tia_muni_y_distritos_s.csv` (semanal). Traen todos los municipios de la Comunidad; se quedan los 21 distritos de la capital.

| Columna | Tipo | Columna original | Qué se ha hecho |
|---|---|---|---|
| `cod_distrito` | Copiada y limpiada | `codigo_geometria` | Se pasa a número (`"079603"` y `"79603"` son `79603`) y se quedan las dos últimas cifras (`3`), igual que en `distritos` |
| `fecha` | Copiada y limpiada | `fecha_informe` | Solo el día |
| `acumulados` | Copiada y limpiada | `casos_confirmados_totales` | La misma corrección que en `casos_zbs` |
| `nuevos_dia` | **Calculada** | `acumulados` y `fecha` | La misma fórmula que en `casos_zbs` |

El total de la ciudad coincide con el de `casos_zbs`: la diferencia máxima es del 0,09 %.

## `hospitales.csv` — 48 filas, una por hospital
Fichero original: `centros_servicios_establecimientos_sanitarios.xlsx`. Se quedan los centros de Madrid cuyo `centro_tipo` empieza por "Hospital" (generales, especializados, de media y larga estancia y de salud mental): durante la COVID se usaron todos para ingresar pacientes.

| Columna | Tipo | Columna original | Qué se ha hecho |
|---|---|---|---|
| `id_hospital` | Copiada | `centro_nro_registro` | Nada |
| `cod_barrio` | **Calculada** | `localizacion_coordenada_x` y `_y` | Barrio en cuyo polígono cae el hospital |

El registro no trae el nombre ni las camas de cada hospital. Solo cuenta los hospitales que están inscritos en él.

## `ocupacion.csv` — 3.231 filas, una por día y tipo de cama
Fichero original: `capacidad_asistencial_historico.csv`, solo `Cod_Provincia` = 28. Es la **provincia** de Madrid, no la ciudad: no hay datos por hospital. Va del 01/08/2020 al 13/07/2023.

| Columna | Tipo | Columna original | Qué se ha hecho |
|---|---|---|---|
| `fecha` | Copiada y limpiada | `Fecha` | De texto `dd/mm/aaaa` a fecha |
| `unidad` | Copiada y limpiada | `Unidad` | Nombres cortos: `planta`, `uci_con_respirador`, `uci_sin_respirador` |
| `camas` | Copiada | `TOTAL_CAMAS` | Nada |
| `ocupadas_covid` | Copiada | `OCUPADAS_COVID19` | Nada |
| `ocupadas_otras` | Copiada | `OCUPADAS_NO_COVID19` | Nada |
| `ingresos_covid` | Copiada | `INGRESOS_COVID19` | Nada |

**Columnas del original que no se usan:** `ALTAS_24h_COVID19`, `CAMAS POR ENFERMOS COVID19*` y las de comunidad y provincia, que ya quedan fijadas por el filtro.

---

## Cuidado al describir estas columnas

- **`acumulados`** es el total de casos desde el **inicio** de la epidemia hasta esa fecha, no desde el día anterior.
- **`nuevos_dia`** es la **media de casos nuevos por día** desde el dato anterior. Solo en la serie diaria coincide con los casos de ese día.
- **`pct_65`** es un **porcentaje** (de cada 100 vecinos, cuántos tienen 65 años o más), no un percentil.
- **`peso_zbs`** es la parte de la población de la **ZBS** que vive en ese barrio, no la parte del barrio.
- **Si editas una tabla en Excel**, revisa después los números muy pequeños: en `barrio_zbs.csv`, 18 pesos como `0,00002` se guardaron como `1,97E+09`.

## Geometrías
Los polígonos de distritos, barrios y ZBS, y los puntos de los hospitales, están en `limpios/mapas.gpkg`. Solo guardan la clave (`cod_barrio`, `cod_zbs`…) y la forma. Se unen con los CSV por esa clave cuando hace falta un mapa.
