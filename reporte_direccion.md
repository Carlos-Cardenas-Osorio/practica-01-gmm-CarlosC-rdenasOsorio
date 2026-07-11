# Reporte a dirección

## Práctica 01 — Tarificación GMM CNSF 2024

**Nombre del estudiante:** Carlos Cárdenas Osorio\
**Fecha:** 11/07/2026\
**Segmento analizado:** Gasto Médicos Mayores\
**Entidades incluidas:** Todas las entidades federativas

------------------------------------------------------------------------

## 1. Recomendación final

**Decisión final:** `mantengo con condiciones`

**Prima base elegida:** \$103,017.4216MXN\
**Referencia 99%:** \$414,372.1317MXN\
**Probabilidad de insuficiencia:** 13.6436%\
**VaR99 / E[S]:** 7.99\
**RS = prima elegida / VaR99:** 0.2486

**Recomendación ejecutiva en una oración: A pesar de que la prima cubre solo un 25% del riesgo extremo, se recomienda aprobar la tarifa propuesta debido a la posición competitiva y controlar ese riesgo a través de reaseguro XL.**

> 
>
> ------------------------------------------------------------------------

**Condición principal para aprobar la recomendación: Debido a que los costos extremos son 8 veces más costosos que el promedio, es necesario formalizar un contrato Stop Loss y realizar evaluaciones para el incremento de la prima aprovechando la brecha competitiva del mercado sin sacrificar rentabilidad en el producto.**

> 
>
> ------------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Suficiencia técnica

| Indicador | Resultado | Lectura ejecutiva |
|-------------------|----------------------------------:|-------------------|
| E[S] | \$51,879.87MXN | Prima pura - Pérdida esperada |
| Prima base elegida | \$103,017.4216 MXN | Prima recomendada |
| P(S \> prima base) | 13.6436% | Insuficiencia 1 de cada 7 períodos |
| VaR95 | \$190,919.4 MXN | Máxima pérdida probable al 95% |
| VaR99 | \$ 414,372.13MXN | Máxima pérdida probable al 99% |
| TVaR99 | \$ 823,175MXN | Severidad promedio |
| PML | \$574,196.9 MXN | Referencia RCS |
| VaR99 / E[S] | 7.99 | Los costos extremos son 8 veces más costosos que el promedio |
| RS = prima / VaR99 | 0.2486 | La prima elegida cubre un 24.86% del monto requerido en evento un extremo. |

**Lectura técnica breve: La prima elegida fondea la pérdida esperada, manteniendo una probabilidad de insuficiencia de 1 de cada 7 años. Sin embargo, las métricas de riesgo exponen que ante eventos extremos la prima base no logra ser suficiente para cubrir dichas pérdidas. Los eventos de cola son casi 8 veces más costosos que el promedio, y la tarifa actual solo logra cubrir un 24.86% del monto requerido ante este escenario extremo. Por lo anterior, se justifica técnicamente la necesidad de un contrato de reaseguro XL para gestionar dicha volatilidad severa.**

> 
>
> ------------------------------------------------------------------------

------------------------------------------------------------------------

## 3. Prima base y referencia 99%

**Prima base elegida:** \$103,017.4216 MXN\
**Criterio de elección:** `reaseguro`\
**Recargo de seguridad implícito:** 98.57%

**Justificación de la prima base:  La prima pura no logra costear las pérdidas, mientras que la prima base elegida cubre la volatilidad inherente a los eventos más costosos, generando un recargo del 98.57%. A pesar de ello, la tarifa se mantiene por debajo del mercado; esta brecha competitiva otorga el margen necesario para realizar ajustes tarifarios que financien el costo del reaseguro XL sin sacrificar la rentabilidad del producto.**

> 
>
> ------------------------------------------------------------------------

**Referencia 99%:** \$414,372.1317MXN

**Uso correcto de la referencia 99%:**

> La referencia 99% no se interpreta como precio comercial automático. Se usa para dimensionar cola, capital económico, reaseguro XL o condiciones de producto.

**Justificación de la referencia 99%: Se utiliza como referencia para cuantificar el impacto financiero de eventos extremos y capital regulatorio. Dado que la prima elegida solo cubre un 24.86% del monto requerido ante un escenario de estrés, la referencia muestra la necesidad de contratar un reaseguro XL para cubrir las pérdidas extremas.**

> 
>
> ------------------------------------------------------------------------

------------------------------------------------------------------------

## 4. Benchmark y posición de mercado

**Benchmark usado:** CNSF 2024 por edad × sexo\
**Supuesto de gastos o G usado:** 30%\
**Escala usada para comparar:** Capa B — `prima_base_benchmark` y `prima_99_benchmark`

| Indicador | Resultado | Lectura ejecutiva |
|-----------------------------------|----------------------------------:|--|
| Benchmark medio | \$175,752.5 MXN | Costo promedio del mercado de referencia agregado |
| Brecha base | 39% | Diferencia porcentual comercial entre la tarifa de riesgo y la prima del mercado. |
| Brecha 99% | 459.09% | El riesgo de cola es más de 4.5 veces mayor que el mercado - necesidad de reaseguro XL. |
| g_port, si aplica | -0.4583 | La tarifa es aproximadamente 36.7% más barata que el mercado - ventaja comercial. |
| Celdas con selección adversa | 10 | Existen 10 perfiles donde la prima es más cara que el mercado - posibles malos riesgos. |

**Lectura frente al mercado: La prima elegida se encuentra por debajo del mercado de referencia, abriendo la posibilidad de realizar incrementos graduales a la prima si es necesario para el reaseguro XL. Se deben monitoriar los 10 perfiles de selección adversa para evitar atraer riesgos indeseables.**

> 
>
> ------------------------------------------------------------------------

**Advertencia metodológica:**

> La comparación contra benchmark se realiza con la Capa B. No se usan las primas de reconciliación agregada de la Capa A para comparar mercado.

------------------------------------------------------------------------

## 5. Gestión de cola

**Estrategia seleccionada:** `reaseguro`

| Elemento | Resultado | Implicación |
|----|---:|----|
| Capital económico | \$311,354.7101 MXN | Capa de cola será financiada mediante reaseguro XL |
| Attachment XL, si aplica | \$50,080.03 MXN | Punto de retención máxima por siniestro; monto absorbido por el reasegurador |
| Loading XL, si aplica | 10% | Recargo comercial base cobrado por el reasegurador sobre la porción de riesgo cedida. |
| Costo de reaseguro, si aplica | \$26,437.450 MXN | Costo por transferir la cola. Equivale a un 25% de la prima propuesta |
| Capital residual, si aplica | \$26,399.325 MXN | Nuevo capital  post-reaseguro. Representa una liberación de más del 91% del capital original. |

**Justificación de la estrategia de cola: La distribución paralogística presenta un capital económico insostenible si la aseguradora asume todo el riesgo. Al estructurar un contrato de reaseguro Exceso de Pérdida (XL) con un attachment de \$50,080.03 MXN, la aseguradora asume un costo manejable de \$26,437.45 MXN. Esta estrategia minimiza la probabilidad de insuficiencia, reduce el capital residual a \$26,399.32 MXN y brinda la opción más viable en la relación costo-capital.**

> 
>
> ------------------------------------------------------------------------

**Limitación de reaseguro: La principal limitación se presenta en el impacto en la rentabilidad, ya que el costo del contrato consume aproximadamente un 25% de la prima base elegida. Adicionalmente, debido a que el TVaR es el doble que el VaR en la distribución paralogística, si un evento catastrófico supera el límite máximo del tratado de reaseguro, el exceso del siniestro retornará a la aseguradora, exponiendo el capital residual.**

> 
>
> ------------------------------------------------------------------------

------------------------------------------------------------------------

## **6. Riesgo comerc**ial y selección adversa

**Celdas edad × sexo con mayor riesgo de selección adversa:**

1.  0-17 Infantil (Masculino y femenino)

    ------------------------------------------------------------------------

2.  18-35 Adulto joven (Masculino y femenino)

    ------------------------------------------------------------------------

3.   36-50 Adulto (Masculino y femenino)

4.  51-64 Adulto mayor (Masculino y femenino)

5.  65+ Senior (Masculino y femenino)

    ------------------------------------------------------------------------

**Mecanismo de selección adversa identificado: Los 10 perfiles muestran posibles desalineaciones entre riesgo técnico, precio o segmentación tarifaria. La prima elegida en estas celdas puede predisponer a los clientes sanos a buscar otras opciones en el mercado, mientras que las personas con mayor propensión a enfermarse contratarán el producto debido a la certeza de que necesitarán utilizarlo recurrentemente.**

> 
>
> ------------------------------------------------------------------------

**Riesgo comercial principal: La acumulación de riesgos en estas 10 celdas dispararía la siniestralidad real por encima de la pérdida esperada, mermando la rentabilidad global del portafolio.**

> 
>
> ------------------------------------------------------------------------

**Acción recomendada: Implementar políticas de suscripción más estrictas (exámenes médicos) exclusivamente para estas 10 celdas.**

> 
>
> ------------------------------------------------------------------------

------------------------------------------------------------------------

## 7. Insight diferencial

**Tipo de insight:** `cola extrema /  reaseguro`

> 
>
> ------------------------------------------------------------------------

**Implicación para la decisión: La distribución paralogística presenta un riesgo de cola, donde la severidad media catastrófica (TVaR de \$823,175 MXN) es aproximadamente el doble del umbral de suficiencia extrema (VaR de \$414,372.13 MXN). Por lo tanto, resulta inviable a la aseguradora retener el riesgo mediante reservas, capital económico o recargos tarifarios. La implementación del reaseguro XL ayuda a liberar más del 91% del capital retenido por la empresa.**

> 
>
> ------------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Cierre para comité

La recomendación final es mantener con condiciones porque la prima base cubre la pérdida esperada con un recargo del 98.57%, la referencia 99% sugiere la utilización de modificaciones de póliza debido a la inviabilidad de retención del capital económico, el benchmark muestra que la prima recomendada se encuentra en ventaja competitiva y debajo del mercado, y la cola extrema debe gestionarse mediante reaseguro XL para protegerse de la volatilidad y garantizar solvencia.

**Mensaje final a dirección: El producto propuesto presenta ventaja competitiva ante el mercado. La gestión de riesgo de cola con reaseguro XL y medidas de control para las celdas con selección adversa garantizan solvencia, crecimiento, rentabilidad y liberación de capital regulatorio.**

> 
>
> ------------------------------------------------------------------------
