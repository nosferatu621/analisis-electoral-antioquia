# analisis-electoral-antioquia

# Capacidad Estatal Subnacional y Comportamiento Electoral en Antioquia: Un Análisis Multinivel (2023)

## Planteamiento del Problema
En los estudios sobre democratización subnacional en América Latina, suele asumirse de forma lineal que una mayor capacidad institucional se traduce en mayor legitimidad y adhesión al sistema de partidos. Este proyecto pone a prueba dicha premisa mediante el cruce empírico de **2,332,325 registros electorales mesa a mesa** (2,878,448 votos totales en Gobernación) de la Registraduría Nacional con la **Medición del Desempeño Municipal (MDM)** y la tipología de capacidades estructurales del Departamento Nacional de Planeación (TerriData – DNP) para los **125 municipios de Antioquia**.

---

## Arquitectura Metodológica y Pipeline de Datos
1. **Ingeniería y Homologación de Datos (`Python / Pandas`):**
   * Procesamiento e integración de +2.3 millones de registros electorales desagregados por corporación, puesto y mesa.
   * Resolución de asimetrías institucionales entre bases estatales: normalización lexicográfica (`unicodedata`) y construcción de una tabla puente para homologar los códigos internos de la Registraduría con la codificación oficial **DIVIPOLA (DANE)** en el 100% de los municipios (incluyendo cabeceras con toponimia divergente como *Yondó-Casabe* o *Puerto Nare-La Magdalena*).
2. **Almacenamiento Relacional y Consultas Analíticas (`SQL / SQLite`):**
   * Modelado relacional de las tablas `gobernacion_2023` y `alcaldias_2023` integradas con las 9 subregiones oficiales de Antioquia y métricas de capacidad institucional.
   * Cálculo mediante subconsultas y agregaciones (`GROUP BY`) de concentración electoral, tasas de voto no partidista y márgenes de competitividad.
3. **Análisis Estadístico (`SciPy / Seaborn`):**
   * Evaluación de la distribución del voto en blanco y nulo según el *Grupo de Dotaciones Iniciales* del DNP y estimación de correlación lineal (Pearson) frente al índice MDM.

---

## Hallazgos Empíricos y Discusión Politológica

### 1. La doble naturaleza del voto en blanco: *Voice* urbano vs. desafección periférica
El voto en blanco en Gobernación presenta una distribución bimodal que desafía las explicaciones dicotómicas tradicionales (urbano/moderno vs. rural/clientelar):
* **Gradiente institucional:** En los municipios de mayor capacidad estatal y desarrollo urbano, el voto en blanco alcanza su techo (**10.33%** en Medellín [`Ciudades`, MDM 82.32] y **9.49%** promedio en los 38 municipios `G1 - Nivel Alto`), casi duplicando las tasas de los municipios de capacidades intermedias (`5.55%` en `G3` y `6.11%` en `G4`). En contextos de alta urbanización, el voto en blanco opera como un mecanismo de **protesta institucionalizada (*voice*)** frente a la crisis de representación partidista, mientras que en municipios con menor capacidad estatal el acceso mediado a bienes públicos incrementa el costo de oportunidad de abstenerse de elegir un candidato concreto.
* **La anomalía del Bajo Cauca:** A nivel subregional, el **Valle de Aburrá** (MDM 72.74) lidera el voto en blanco (**11.81%**), pero es seguido inmediatamente por el **Bajo Cauca** (**10.98%**), subregión con el menor desempeño institucional del departamento (MDM 46.86). Esto evidencia que el voto en blanco no responde a una única causalidad: en territorios con gobernanza híbrida y conflictividad armada, puede funcionar como un refugio de neutralidad o rechazo sistémico.

### 2. Concentración territorial del poder y fractura centro-periferia
* **Asimetría subregional:** Apenas tres subregiones —**Valle de Aburrá (56.58%)**, **Oriente (12.98%)** y **Urabá (8.47%)**— concentran el **78.03%** del caudal electoral departamental, frente al **1.85%** del Magdalena Medio o el **2.89%** del Nordeste.
* **Desafección hacia la arena departamental:** Municipios como **Apartadó (18.99%)**, **Segovia (14.22%)**, **Caldas (14.15%)** y **Bello (13.49%)** registran picos de voto en blanco en Gobernación que reflejan tensiones entre las agendas locales/subregionales y las candidaturas percibidas como centralistas.

### 3. Hipercompetitividad local y riesgo de conflictividad poselectoral
* A diferencia de la elección departamental, la disputa por las **Alcaldías** muestra márgenes mínimos de victoria en municipios clave, destacando **La Estrella (0.08%)**, **San Juan de Urabá (0.08%)**, **Sonsón (0.25%)** y **Carepa (0.32%)**. La combinación de márgenes inferiores al 1% en contextos de alta fragilidad institucional constituye un indicador temprano para el monitoreo de conflictividad poselectoral.

---

## Limitaciones Metodológicas y Agenda Futura
* **Control por falacia ecológica:** Dado que el análisis actual opera a nivel agregado municipal, las inferencias sobre motivación individual del votante deben leerse con cautela. La siguiente fase del repositorio explotará la granularidad de **puesto y mesa de votación** ya procesada para modelar la segregación espacial intraurbana del voto en el Valle de Aburrá.
* **Tablero Interactivo:** Los datasets depurados (`dataset_final_gobernacion_antioquia.csv` y `dataset_final_alcaldias_antioquia.csv`) están estructurados para su integración directa en Power BI / Looker Studio.

![Correlación MDM y Voto en Blanco](correlacion_mdm_voto_blanco.png)
![Voto en Blanco por Subregión](grafico_voto_blanco_subregiones.png)
