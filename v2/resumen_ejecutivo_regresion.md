# Resumen Ejecutivo: Descentralización y Desarrollo Regional en el Perú

## Análisis Econométrico de Efectos Fijos con Datos de Panel (2015–2023)

---

## Índice

1. [Objetivo del estudio](#1-objetivo-del-estudio)
2. [Marco teórico y ecuación de interés](#2-marco-teórico-y-ecuación-de-interés)
3. [Descripción de variables](#3-descripción-de-variables)
   - 3.1 Variables dependientes
   - 3.2 Variable de interés
   - 3.3 Variables de control
   - 3.4 Variables absorbidas por efectos fijos
4. [Estrategia de identificación y diseño econométrico](#4-estrategia-de-identificación-y-diseño-econométrico)
   - 4.1 ¿Por qué efectos fijos de dos vías?
   - 4.2 ¿Por qué errores clusterizados?
   - 4.3 ¿Por qué un modelo con rezago?
5. [Resultados por modelo](#5-resultados-por-modelo)
   - 5.1 Ingreso per cápita
   - 5.2 Gasto per cápita
   - 5.3 Índice de Gini
   - 5.4 Índice de Theil
   - 5.5 Índice de Atkinson
6. [Tabla resumen consolidada](#6-tabla-resumen-consolidada)
7. [Diagnósticos de los modelos](#7-diagnósticos-de-los-modelos)
8. [Conclusiones generales](#8-conclusiones-generales)
9. [Limitaciones y recomendaciones](#9-limitaciones-y-recomendaciones)

---

## 1. Objetivo del estudio

El presente análisis busca evaluar empíricamente si el proceso de descentralización fiscal en el Perú — medido a través del Índice de Descentralización (ID) departamental — ha tenido un efecto estadísticamente significativo sobre indicadores de bienestar económico (ingreso y gasto per cápita) y de equidad distributiva (desigualdad medida por Gini, Theil y Atkinson) a nivel regional durante el periodo 2015–2023.

La pregunta central es: **¿La mayor descentralización fiscal en una región se asocia con mejoras en el bienestar económico o con reducciones en la desigualdad intrarregional?**

---

## 2. Marco teórico y ecuación de interés

La literatura sobre descentralización fiscal plantea dos hipótesis contrapuestas. Por un lado, la **hipótesis de Oates (1972)** sugiere que la descentralización permite a los gobiernos subnacionales adaptar la provisión de bienes públicos a las preferencias locales, mejorando la eficiencia asignativa y, en consecuencia, el bienestar. Por otro lado, la **hipótesis de captura** (Bardhan y Mookherjee, 2000) advierte que en contextos institucionales débiles, la descentralización puede ser capturada por élites locales, perpetuando la desigualdad.

La ecuación estimada es:

$$Y_{it} = \alpha + \beta_1 \cdot \text{Descentralización}_{it \text{ (ó } it-1)} + \beta_2 \cdot \text{Controles}_{it} + \mu_i + \delta_t + \epsilon_{it}$$

Donde:

- **$Y_{it}$** es la variable dependiente del departamento $i$ en el año $t$.
- **$\beta_1$** es el coeficiente de interés: mide el efecto marginal de un punto adicional en el Índice de Descentralización sobre $Y$.
- **$\mu_i$** son efectos fijos por departamento (entidad), que absorben toda heterogeneidad no observada constante en el tiempo.
- **$\delta_t$** son efectos fijos por año (tiempo), que absorben shocks macroeconómicos comunes a todas las regiones en cada año.
- **$\epsilon_{it}$** es el término de error idiosincrático.

Se estiman dos especificaciones para cada variable dependiente:

- **Modelo A (contemporáneo):** Usa $ID_{it}$, es decir, la descentralización del mismo periodo.
- **Modelo B (rezagado):** Usa $ID_{it-1}$, es decir, la descentralización del periodo anterior.

---

## 3. Descripción de variables

### 3.1 Variables dependientes ($Y_{it}$)

| Variable | Descripción | Fuente | Unidad |
|----------|------------|--------|--------|
| **Ingreso_PerCap** | Ingreso per cápita mensual promedio del hogar a nivel departamental. Refleja la capacidad económica de la población. | ENAHO – INEI | Soles corrientes |
| **Gasto_PerCap** | Gasto per cápita mensual promedio del hogar. Es considerado un indicador más estable del bienestar que el ingreso, pues captura consumo permanente. | ENAHO – INEI | Soles corrientes |
| **Gini** | Índice de Gini departamental del ingreso. Mide desigualdad en una escala de 0 (igualdad perfecta) a 1 (desigualdad máxima). Es sensible a cambios en el centro de la distribución. | ENAHO – Cálculos propios | Índice [0, 1] |
| **Theil** | Índice de Theil (entropía generalizada, α=1). Mide desigualdad y es descomponible aditivamente entre e intra grupos. Más sensible a cambios en la cola superior de la distribución. | ENAHO – Cálculos propios | Índice [0, +∞) |
| **Atkinson** | Índice de Atkinson. Incorpora un parámetro de aversión a la desigualdad (ε). Tiene interpretación normativa: mide la proporción del ingreso que la sociedad estaría dispuesta a sacrificar para lograr una distribución igualitaria. | ENAHO – Cálculos propios | Índice [0, 1] |

### 3.2 Variable de interés (Descentralización)

| Variable | Descripción | Fuente |
|----------|------------|--------|
| **ID_Descentralizacion** | Índice de Descentralización fiscal a nivel departamental (2015–2023). Mide el grado en que los recursos y decisiones fiscales están transferidos al nivel subnacional. Un mayor valor indica mayor descentralización. | Construcción propia a partir de datos del MEF |
| **ID_Descentralizacion_L1** | Rezago de un periodo del ID. Si el ID de Amazonas en 2015 fue 31.39, el L1 para 2016 será 31.39. Captura el efecto retardado de la descentralización. | Calculado a partir del ID |

La motivación del rezago es doble. Primero, existe un argumento **teórico**: los recursos transferidos en el año $t$ no se traducen en mejoras de bienestar inmediatas; la inversión pública tarda en ejecutarse, las obras en completarse y los efectos en materializarse. Segundo, hay un argumento **econométrico**: el uso del rezago mitiga parcialmente la posible **causalidad inversa** (endogeneidad), ya que el ID del periodo pasado difícilmente puede ser causado por el ingreso del periodo presente.

### 3.3 Variables de control (time-varying)

| Variable | Descripción | Fuente | Justificación |
|----------|------------|--------|---------------|
| **Prop_Inversion_Devengado** | Proporción del presupuesto total devengado que corresponde a inversión pública. Proxy de la calidad de la gestión del gasto. | MEF – Consulta Amigable | Controla el hecho de que no solo importa cuánto se descentraliza, sino cómo se gasta. Una región puede tener alto ID pero ejecutar mal su inversión. |
| **tasa_analfabetismo** | Porcentaje de la población de 15 años y más que no sabe leer ni escribir. Proxy del capital humano regional. | ENAHO – INEI | El capital humano es un determinante fundamental del ingreso y la productividad. Regiones con mayor analfabetismo tienen menor capacidad de absorber los beneficios de la descentralización. |
| **tasa_morbilidad_ninos** | Tasa de morbilidad en niños menores de 5 años (incidencia de enfermedades). Proxy del estado de salud pública regional. | ENAHO – INEI | La salud infantil refleja la calidad de los servicios públicos básicos y las condiciones sanitarias, que afectan la productividad futura y el bienestar presente. |
| **Pct_Ganador_Prom** | Porcentaje promedio obtenido por el ganador de las elecciones regionales (promedio de las provincias). Proxy de la concentración política o legitimidad electoral. | ONPE – JNE | Captura el entorno institucional político. Un mayor porcentaje del ganador podría indicar menor fragmentación política (y posiblemente mayor gobernabilidad) o menor competencia (y posiblemente mayor captura). |

### 3.4 Variables absorbidas por efectos fijos de entidad ($\mu_i$)

Estas variables son **constantes en el tiempo** para cada departamento, por lo que en un modelo de efectos fijos por entidad son colineales con el efecto fijo $\mu_i$ y no se puede estimar su coeficiente individual. Sin embargo, su existencia es precisamente la **justificación teórica** de usar efectos fijos: hay características permanentes que difieren entre departamentos y que afectan los resultados.

| Variable | Descripción | Fuente |
|----------|------------|--------|
| **Rango_Altitudinal** | Diferencia entre la altitud máxima y mínima del departamento (en msnm). Proxy de la complejidad geográfica y la diversidad ecológica. | INEI – IGN |
| **Distancia_Lima_km** | Distancia geodésica (Haversine) desde la capital regional hasta Lima. Proxy del aislamiento geográfico y del acceso al poder central. | IGN – Google Maps |

Que estas variables estén "absorbidas" no significa que no importan; al contrario, el efecto fijo $\mu_i$ las captura junto con todas las demás características inmutables del departamento: su historia institucional, cultura, dotación de recursos naturales, etc.

---

## 4. Estrategia de identificación y diseño econométrico

### 4.1 ¿Por qué efectos fijos de dos vías?

El panel de datos tiene dimensión $N = 24$ departamentos (se excluye Callao por ausencia de datos de desigualdad) y $T = 9$ años (2015–2023), o $T = 8$ para el modelo con rezago (2016–2023).

El **efecto fijo de entidad** ($\mu_i$) controla toda la heterogeneidad no observada que es constante en el tiempo para cada departamento. Esto es crucial porque los departamentos peruanos difieren enormemente en geografía, historia, cultura e instituciones, y estas diferencias están correlacionadas tanto con el nivel de descentralización como con los indicadores de bienestar. Sin $\mu_i$, el estimador sufriría de sesgo por variable omitida.

El **efecto fijo de tiempo** ($\delta_t$) controla todos los shocks agregados que afectan por igual a todos los departamentos en un año dado: la crisis del COVID-19 en 2020, la inflación nacional, los ciclos de precios de commodities, los cambios en la política fiscal del gobierno central, entre otros. Sin $\delta_t$, tendencias temporales comunes podrían confundir el efecto de la descentralización.

Formalmente, la identificación de $\beta_1$ proviene de la **variación within**: comparamos cómo cambia $Y$ dentro de un mismo departamento a lo largo del tiempo, cuando su nivel de descentralización cambia, controlando por shocks comunes. Esto equivale a preguntar: *cuando un departamento incrementa su ID respecto a su propia media histórica, ¿mejora su bienestar respecto a su propia media?*

### 4.2 ¿Por qué errores clusterizados por departamento?

En un panel con observaciones repetidas por entidad, los errores $\epsilon_{it}$ tienden a estar **autocorrelacionados** dentro de cada departamento: si Cusco tuvo un shock positivo en 2018, es probable que ese shock persista parcialmente en 2019. Además, los errores pueden ser **heteroscedásticos** entre departamentos (la varianza del ingreso de Lima es distinta a la de Huancavelica).

Los **errores estándar clusterizados a nivel de departamento** (Arellano, 1987) corrigen ambos problemas simultáneamente. Son más conservadores que los errores robustos simples (HC1), lo que significa que los intervalos de confianza son más anchos y las pruebas de significancia más estrictas. En un panel con $N = 24$ clusters, esta corrección es la práctica estándar en la econometría regional.

### 4.3 ¿Por qué un modelo con rezago?

El uso de $ID_{it-1}$ en el Modelo B responde a tres motivaciones:

1. **Temporalidad del efecto:** La descentralización fiscal opera a través de cadenas causales largas (transferencia → presupuesto → ejecución → obra → impacto). Esperar que el ID de hoy afecte el ingreso de hoy es poco realista; es más plausible que el ID de ayer afecte el bienestar de hoy.

2. **Mitigación de endogeneidad:** Si regiones más ricas reciben más recursos descentralizados (causalidad inversa), $\beta_1$ estaría sesgado en el Modelo A. El rezago rompe parcialmente esta simultaneidad: el ID del año pasado es predeterminado respecto al ingreso de este año.

3. **Análisis de sensibilidad:** La comparación entre Modelo A y Modelo B permite evaluar la robustez de los resultados. Si el signo y la significancia cambian drásticamente entre especificaciones, esto sugiere fragilidad en la relación estimada.

---

## 5. Resultados por modelo

### 5.1 Ingreso per cápita

**Modelo A (contemporáneo):** El coeficiente del ID es 0.137 (p = 0.858). Un punto adicional en el Índice de Descentralización se asocia con un aumento de apenas S/ 0.14 en el ingreso per cápita mensual, pero este efecto es estadísticamente indistinguible de cero. El R² within es 0.099, indicando que los controles y el ID explican solo el 10% de la variación within del ingreso.

**Modelo B (rezagado):** El coeficiente cambia de signo a −0.756 (p = 0.381), pero sigue sin ser significativo. Esto sugiere que ni en el corto ni en el mediano plazo la descentralización fiscal tiene un efecto detectable sobre el ingreso per cápita regional.

**Controles relevantes:** La tasa de analfabetismo tiene un efecto negativo altamente significativo en ambas especificaciones (−9.44 en A y −11.20 en B, ambos con p < 0.02). Esto implica que una reducción de un punto porcentual en el analfabetismo se asocia con un incremento de entre S/ 9 y S/ 11 en el ingreso per cápita. La morbilidad infantil, contraintuitivamente, muestra un coeficiente positivo y significativo (1.73 y 1.88), lo cual podría reflejar que las regiones con mayor actividad económica y urbanización reportan más enfermedades (por mejor acceso a diagnóstico), o bien un problema de causalidad inversa.

**Interpretación:** La descentralización fiscal, por sí sola, no parece ser un motor directo del ingreso regional. La inversión en capital humano (reducción del analfabetismo) emerge como un predictor mucho más potente.

### 5.2 Gasto per cápita

**Modelo A (contemporáneo):** Coeficiente de 0.212 (p = 0.663). No significativo.

**Modelo B (rezagado):** Coeficiente de −0.282 (p = 0.527). Tampoco significativo.

**Controles relevantes:** Nuevamente, el analfabetismo (−3.64 en A con p = 0.072; −4.61 en B con p = 0.009) y la morbilidad infantil (0.87 y 0.74, ambos significativos) son los predictores más consistentes.

**Interpretación:** Los resultados replican el patrón del ingreso. El gasto per cápita — considerado un indicador más estable del bienestar que el ingreso — tampoco responde de manera significativa a la descentralización. Esto refuerza la conclusión de que el ID no captura un mecanismo directo de transmisión hacia el consumo de los hogares. Es posible que los recursos descentralizados se destinen a inversión pública que no se refleja inmediatamente en el gasto de consumo privado.

### 5.3 Índice de Gini

**Modelo A (contemporáneo):** Coeficiente de −0.00001 (p = 0.963). Esencialmente cero.

**Modelo B (rezagado):** Coeficiente de −0.0004 (p = 0.204). Aunque sigue sin ser significativo al 10%, la magnitud y el p-valor mejoran considerablemente respecto al Modelo A. El signo negativo es consistente con la hipótesis de que la descentralización pasada podría reducir ligeramente la desigualdad.

**Controles:** Ningún control resulta significativo en ninguna de las dos especificaciones para Gini, lo que sugiere que la variación within del Gini departamental es difícil de explicar con las variables incluidas.

**Interpretación:** El R² within extremadamente bajo (0.8% en A, 4.5% en B) indica que las variables incluidas explican muy poco de cómo cambia la desigualdad Gini dentro de cada departamento a lo largo del tiempo. El Gini departamental parece ser más una característica estructural que una variable que responde a cambios de política fiscal en el corto plazo. El resultado rezagado, si bien no significativo, sugiere una dirección que merecería exploración con muestras más largas.

### 5.4 Índice de Theil

**Modelo A (contemporáneo):** Coeficiente de −0.0007 (p = 0.739). No significativo. Además, el R² within es **negativo** (−0.001), lo que técnicamente indica que el modelo ajusta peor que una simple desagregación by efectos fijos sin covariables.

**Modelo B (rezagado):** Coeficiente de −0.0012 (p = 0.519). No significativo, pero el R² within mejora a 0.005 (positivo, aunque minúsculo). Los R² between y overall son **fuertemente negativos** (−1.17 y −1.09), lo que confirma que las diferencias entre departamentos en Theil no están bien capturadas por el modelo.

**Interpretación:** El índice de Theil, al ser más sensible a cambios en la cola superior de la distribución, es inherentemente más volátil y difícil de predecir. Los resultados negativos del R² between sugieren que el modelo con estas covariables no puede explicar por qué algunos departamentos tienen Theil sistemáticamente más alto que otros. La descentralización no parece tener incidencia sobre la desigualdad medida por Theil en ningún horizonte temporal.

### 5.5 Índice de Atkinson

**Modelo A (contemporáneo):** Coeficiente de −0.0001 (p = 0.894). Esencialmente nulo.

**Modelo B (rezagado):** Coeficiente de −0.0007 (p = 0.465). No significativo. El F-test robusto del modelo global (p = 0.551) indica que el conjunto de regresores no tiene poder explicativo conjunto sobre la variación within del Atkinson.

**Interpretación:** El índice de Atkinson, con su componente normativo de aversión a la desigualdad, tampoco responde a la descentralización. Los R² between negativos (−0.07 en A, −0.39 en B) refuerzan que la desigualdad intrarregional medida por Atkinson es un fenómeno estructural poco sensible a las variables de política fiscal consideradas.

---

## 6. Tabla resumen consolidada

| Variable dependiente | Modelo | Coef. ID | SE cluster | p-valor | Sig. | R² within | N |
|---------------------|--------|----------|-----------|---------|------|-----------|---|
| Ingreso per cápita | A (contemporáneo) | 0.1366 | 0.7641 | 0.858 | | 0.099 | 216 |
| Ingreso per cápita | B (rezagado t-1) | −0.7559 | 0.8601 | 0.381 | | 0.123 | 192 |
| Gasto per cápita | A (contemporáneo) | 0.2119 | 0.4854 | 0.663 | | 0.059 | 216 |
| Gasto per cápita | B (rezagado t-1) | −0.2819 | 0.4447 | 0.527 | | 0.080 | 192 |
| Gini | A (contemporáneo) | −0.0000 | 0.0003 | 0.963 | | 0.008 | 216 |
| Gini | B (rezagado t-1) | −0.0004 | 0.0003 | 0.204 | | 0.045 | 192 |
| Theil | A (contemporáneo) | −0.0007 | 0.0022 | 0.739 | | −0.001 | 216 |
| Theil | B (rezagado t-1) | −0.0012 | 0.0018 | 0.519 | | 0.005 | 192 |
| Atkinson | A (contemporáneo) | −0.0001 | 0.0011 | 0.894 | | 0.005 | 216 |
| Atkinson | B (rezagado t-1) | −0.0007 | 0.0009 | 0.465 | | 0.020 | 192 |

*Nota: \*\*\* p<0.01, \*\* p<0.05, \* p<0.10. Controles: Prop_Inversion_Devengado, tasa_analfabetismo, tasa_morbilidad_ninos, Pct_Ganador_Prom. Efectos fijos de entidad (departamento) y de tiempo (año). Errores clusterizados por departamento. Se excluye Callao por ausencia de datos de desigualdad.*

---

## 7. Diagnósticos de los modelos

**Test F de poolability:** Todos los modelos rechazan la hipótesis nula de que los efectos fijos son iguales a cero (p = 0.000 en todos los casos), lo que confirma que el uso de efectos fijos es necesario y que existen diferencias significativas entre departamentos que no pueden ignorarse.

**R² within vs. between vs. overall:** En los modelos de ingreso y gasto, el R² within es razonablemente positivo (6–12%), indicando que los controles time-varying explican algo de la variación temporal. Para los índices de desigualdad, el R² within es cercano a cero o negativo, y los R² between son fuertemente negativos en Theil y Atkinson, lo cual señala que la especificación no es adecuada para explicar diferencias transversales en desigualdad.

**F-statistic robusto:** Los modelos de ingreso y gasto presentan F-estadísticos robustos significativos (p < 0.003), confirmando que al menos algún regresor tiene poder explicativo. En contraste, los modelos de Gini, Theil y Atkinson tienen F-estadísticos robustos no significativos (p > 0.24 en Modelo A), lo que indica que el conjunto de regresores no aporta información significativa para explicar la desigualdad intrarregional.

---

## 8. Conclusiones generales

**Hallazgo central:** El Índice de Descentralización fiscal no presenta un efecto estadísticamente significativo sobre ninguna de las cinco variables de resultado analizadas, ni en su versión contemporánea ni rezagada. Este es un resultado de **no-efecto** robusto a distintas especificaciones y variables dependientes.

**Sobre el bienestar económico (ingreso y gasto):** Aunque los modelos globales son significativos (F-test robusto p < 0.003), el poder explicativo proviene casi exclusivamente de los controles — particularmente la tasa de analfabetismo (efecto negativo y consistente) y la morbilidad infantil — no del ID. Esto sugiere que las mejoras en ingreso y gasto regional responden más a la acumulación de capital humano que a la estructura de descentralización fiscal.

**Sobre la desigualdad (Gini, Theil, Atkinson):** Los tres índices de desigualdad muestran una notable resistencia a ser explicados por las variables incluidas. Los R² within cercanos a cero y los F-tests robustos no significativos indican que la desigualdad intrarregional en el Perú es un fenómeno fundamentalmente estructural que no responde a variaciones en la descentralización fiscal en horizontes de corto plazo (1–2 años). La dirección negativa de los coeficientes en los modelos rezagados (especialmente Gini) es tímidamente consistente con un efecto igualador de la descentralización, pero no alcanza niveles convencionales de significancia.

**Sobre los controles:** Los resultados más informativos del análisis son, paradójicamente, los de las variables de control. La tasa de analfabetismo emerge como el predictor más poderoso y consistente del ingreso y gasto per cápita, con coeficientes grandes, negativos y altamente significativos. Esto tiene una lectura de política pública directa: invertir en educación básica tiene un retorno estimado de S/ 9–11 de ingreso per cápita por cada punto de reducción en el analfabetismo, controlando por todo lo demás.

---

## 9. Limitaciones y recomendaciones

**Limitación temporal:** El panel cubre solo 9 años (2015–2023) con 24 unidades transversales. Con $T$ corto, el poder estadístico es limitado y los efectos fijos de tiempo absorben mucha variación. Es posible que con series más largas (2007–2023 si se dispusiera de ID para años anteriores), efectos graduales de la descentralización sean detectables.

**Nivel de agregación:** El análisis opera a nivel departamental. La descentralización en el Perú opera también — y quizá principalmente — a nivel provincial y distrital. Es posible que efectos significativos existan a niveles más desagregados, donde la heterogeneidad es mayor.

**Endogeneidad residual:** Aunque el rezago mitiga parcialmente la causalidad inversa, no la elimina. Instrumentos más robustos (como la distribución geográfica predeterminada de las transferencias, o reformas exógenas en la fórmula de asignación) permitirían una identificación más limpia.

**Construcción del ID:** El Índice de Descentralización es una variable construida cuya composición importa. Si combina dimensiones que se mueven en direcciones opuestas (autonomía de ingresos vs. dependencia de transferencias), su efecto neto podría ser nulo por cancelación, no por ausencia real de impacto.

**Recomendaciones para futura investigación:**

- Explorar el efecto con **rezagos mayores** (2 o 3 periodos), dado que la inversión pública puede tardar años en madurar.
- Descomponer el ID en sus **componentes** (autonomía de ingreso, autonomía de gasto, peso de las transferencias) para evaluar qué dimensión de la descentralización tiene más potencial.
- Incorporar **variables de calidad institucional** adicionales (corrupción, capacidad burocrática, nivel educativo de los funcionarios).
- Repetir el análisis a **nivel provincial**, donde la variabilidad es considerablemente mayor y los efectos podrían ser más detectables.
- Considerar modelos **dinámicos** (Arellano-Bond) que permitan incluir la variable dependiente rezagada como regresor.

---

*Documento elaborado a partir de los resultados de 10 regresiones de efectos fijos de dos vías (PanelOLS) con errores clusterizados por departamento, usando datos del MEF, ENAHO, ONPE e IGN. Periodo de estimación: 2015–2023. Software: Python (linearmodels).*
