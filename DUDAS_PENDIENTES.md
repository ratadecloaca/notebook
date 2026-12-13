# Dudas pendientes (versión para entregar el sábado)

Complemento de `CLAUDE.md`. Entrega: **sábado 12 de diciembre de 2026**. Hoy es jueves 10. Quedan unas 48 horas y se estiman unas 16 horas de trabajo útil, sin margen.

Entregable confirmado: **un único notebook de Jupyter**. No hay base de datos ni MongoDB.

Ojo: el `CLAUDE.md` actual describe un plan de varias semanas. Mientras no se actualice, este fichero manda sobre él. Claude Code solo ve lo que hay escrito en los ficheros, no esta conversación.

---

## 1. Decisiones ya tomadas (no volver a abrirlas)

| Tema | Decisión |
|---|---|
| Secciones censales | No buscarlas. Repartir población por superficie y declararlo como limitación. Los porcentajes por barrio son una estimación |
| Datos del ISCIII | No esperar al servidor. Hospitalización y letalidad como supuestos declarados |
| Estancia, IFR, eficacia de la vacuna | Supuestos en una tabla de parámetros. Citar un valor publicado solo si se encuentra rápido |
| Rt (método de Cori) | Fuera. Con datos semanales, usar tasa de crecimiento y tiempo de duplicación |
| Modelo | SEIR determinista por barrio, con vecindad y metro. Sin estocástico ni bootstrap |
| Calibración | Pocos parámetros (β y acoplamiento), ajustados en la segunda ola (septiembre a diciembre de 2020), con un tramo reservado para comprobar |
| Fuera | Vacuna como escenario, vacunar por zonas, regresión de factores, centralidad del metro, β por periodos |
| Hospitales | Mapa de camas y distancia al hospital más cercano por barrio. Saturación solo a nivel ciudad, con la capacidad provincial |
| Metro | Solo topología (estaciones y líneas). El efecto de cerrarlo es un parámetro supuesto, con sensibilidad |
| Python | **3.12** (no 3.14: las librerías geoespaciales pueden fallar) |

---

## 2. Qué incluye el notebook

| Bloque | Contenido | Horas |
|---|---|---|
| 0 y 1 | Introducción, historia y glosario, breves | 1 |
| 2 | Carga, cruces, tabla `barrio_zbs`, mapas de población y metro | 3 |
| 3 | P1 despegue y sincronización; P2 Moran y LISA; P3 velocidad de propagación simplificada | 4 |
| 4 | SEIR por barrio, calibrado, con tramo de validación | 4 |
| 5 | Tres escenarios: zona cero (una simulación por barrio), cierre de metro, confinamiento de los barrios más afectados | 3 |
| 6 | Conclusiones y limitaciones | 1 |

**Orden de recorte si voy tarde:** confinamiento → cierre de metro → validación formal (ajuste manual del modelo).

**No se recorta nunca:** el texto de interpretación y las limitaciones. Es lo que demuestra que entiendo lo que he hecho.

---

## 3. Comprobaciones pendientes (auditoría de datos, hoy)

Una celda por fichero que imprima dimensiones, rango de fechas, nulos y claves.

- [ ] Contar las ZBS de la capital. El "unas 40" lo dije de memoria y no está verificado.
- [ ] Ver qué ZBS intersecan el municipio y cuáles lo desbordan.
- [ ] Comprobar que todos los `codigo_geometria` del CSV COVID tienen polígono (los polígonos de ZBS son de 2019).
- [ ] Averiguar qué contiene `municipios_y_distritos_madrid_20.zip` (no aparece en `CLAUDE.md`) y si hay dos geometrías de distritos que reconciliar.
- [ ] Comprobar que `enecovid_final_11.pdf` y `enecovid_informe_final.pdf` no son el mismo documento.
- [ ] Pintar las coordenadas de los centros sanitarios para comprobar que son EPSG:25830.
- [ ] Ver cuántos hospitales de Madrid casan con el Catálogo de camas y cuántos hay que completar a mano.
- [ ] Revisar cuántos casos negativos salen al restar acumulados y dónde.
- [ ] Anotar la cifra de seroprevalencia de Madrid en ENE-COVID con su IC 95 % (leerla en el PDF).

---

## 4. Preguntas abiertas que aún no tienen respuesta

- [ ] **¿Se entrega con las salidas ya ejecutadas o solo el código?** ¿En qué formato (`.ipynb`, HTML o PDF)? Cambia cuánto pesan los mapas interactivos.
- [ ] **¿Cómo se evalúa y qué peso tiene cada parte** (estadística espacial, simulación, presentación)? Decide dónde poner el esfuerzo.
- [ ] **¿Hay una defensa oral?** Si sí, solo se incluye lo que pueda explicar sin ayuda.

---

## 5. Riesgos metodológicos que hay que declarar en el notebook

No se resuelven del todo en 48 horas. Se redactan como limitaciones.

- **Sesgo de detección:** los casos confirmados subestiman los reales, sobre todo en marzo de 2020. Por eso se calibra en la segunda ola.
- **Ciudad como sistema cerrado:** en la realidad entra y sale mucha gente del área metropolitana cada día.
- **Población por superficie:** supone densidad uniforme dentro de cada unidad. Los mapas por barrio son una estimación, no un dato.
- **Sin estructura por edad:** si hospitalización y letalidad se aplican después por edad, se supone la misma tasa de ataque en todas las edades.
- **Hospitales:** "hospital más cercano" no equivale a su área sanitaria asignada. Las camas del Catálogo son instaladas, no capacidad COVID.
- **Metro:** sin datos de viajeros. La conclusión sobre cerrarlo es condicional: "si el metro reduce el contagio un X %, entonces…".
- **Comparación de medidas:** cerrar metro frente a confinar barrios sin igualar el coste hace ganar a la medida más dura. Si hay tiempo, medir el beneficio por persona-día restringida.
- **Calibrado no es validado:** con pocos datos y parámetros libres, el modelo ajusta casi cualquier cosa. El tramo reservado es lo que da credibilidad.
- **Virus X ficticio:** es una simulación inspirada en la COVID, no una predicción.

---

## 6. Afirmaciones mías sin verificar (comprobar antes de fiarse)

- Que hay "unas 40 ZBS" en la capital.
- Que el corte de los datos COVID en abril de 2022 se debe a un cambio en la estrategia de pruebas.
- Que la seroprevalencia de ENE-COVID para Madrid queda lejos de la inmunidad de grupo.
- Que existen datos de movilidad del Ministerio de Transportes útiles para este trabajo (no se van a usar, pero no están verificados).

---

## 7. Calendario

**Jueves (hoy)**
- [ ] Entorno con Python 3.12 y `requirements.txt`.
- [ ] Auditoría de datos (sección 3).
- [ ] Primer mapa coroplético de barrios.
- [ ] Actualizar `CLAUDE.md` con el alcance de este fichero.

**Viernes**
- [ ] Versión completa y fea de principio a fin (bloques 2 a 5) antes de pulir nada.
- [ ] Guardar las simulaciones en `procesados/` y cargarlas desde ahí.
- [ ] **Congelar el viernes por la noche:** ejecutar el notebook entero de arriba abajo.

**Sábado**
- [ ] Solo pulir texto, mapas y conclusiones. No añadir análisis nuevos.
- [ ] Reejecutar el notebook una última vez y comprobar que corre sin errores.

---

## 8. Reglas de trabajo

- Leer cada resultado antes de seguir. Si no entiendo un número, no me lo creo: en la defensa preguntarán exactamente por eso.
- Cada resultado estadístico lleva su interpretación por escrito (hipótesis nula, p-valor, qué significa) y su limitación, como en clase.
- Que cada resultado clave tenga también versión estática (matplotlib o geopandas) además del mapa interactivo.
- Si algo falla más de media hora, recortar en lugar de insistir.
