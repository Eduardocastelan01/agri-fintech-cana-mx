# agri-fintech-cana-mx
Análisis de rentabilidad y modelo de scoring crediticio para productores de caña de azúcar en Veracruz y Oaxaca
# Agri-Fintech: Scoring Crediticio para Productores de Caña de Azúcar

**Autor:** José Eduardo López Castelán  
**LinkedIn:** [linkedin.com/in/joseeduardolopezcastelan](https://linkedin.com/in/joseeduardolopezcastelan)  
**Stack:** Python · pandas · matplotlib · Power BI  
**Fuentes:** SIAP-SADER · Criterios FIRA · Inteligencia de mercado directa (Tuxtepec, Oaxaca)

---

## El problema que resuelve

Los bancos y fintechs en México no tienen forma de evaluar la capacidad de pago de un productor
agrícola sin historial bancario formal. Los modelos convencionales ignoran variables críticas
del contexto rural.

**Hallazgo clave:** Un productor que vende a "coyote" por conflictos con el ingenio recibe
$300/ton en lugar de $960/ton. A ese precio, el ingreso neto es **−$20,660 pesos**.
Capacidad de crédito: cero. Esta variable no existe en ningún modelo bancario convencional.

---

## Estructura del proyecto

| Archivo | Descripción |
|---|---|
| `semana2_EDA_cana.ipynb` | Análisis exploratorio completo con datos SIAP |
| `cana_veracruz_oaxaca_2022_2024.csv` | Dataset limpio 2022–2024 |
| `PBI_02_scoring.csv` | 31 productores evaluados con score crediticio |
| `comparativo_cana_2022_2024.png` | Gráficas de producción y rendimiento |
| `rentabilidad_cana_2022_2024.png` | Valor por hectárea y PMR por estado |

---

## Metodología de scoring

El modelo evalúa 6 criterios con puntaje de 0–100:

1. **Capacidad productiva** — superficie sembrada (25 pts)
2. **Experiencia** — años produciendo (20 pts)
3. **Confiabilidad** — historial con el ingenio (18 pts)
4. **Tecnificación** — riego y variedad mejorada (12 pts)
5. **Solidez financiera** — ingreso neto anterior (15 pts)
6. **Factores de riesgo** — deuda informal y canal de venta (−30 pts)

### Categorías de riesgo

| Categoría | Score | Crédito por hectárea |
|---|---|---|
| A — Bajo riesgo | 70–100 | $8,000/ha |
| B — Riesgo moderado | 52–69 | $5,000/ha |
| C — Alto riesgo | 35–51 | $2,500/ha |
| D — No elegible | 0–34 | $0 |

---

## Caso real: Rancho familiar Tuxtepec, Oaxaca

| Indicador | Valor |
|---|---|
| Superficie cosechada | 20 ha |
| Producción estimada | 1,131 ton/zafra |
| Ingreso neto (ingenio) | $725,888 pesos |
| Ingreso neto (coyote) | −$20,660 pesos |
| Score crediticio | 65/100 — Categoría B |
| Crédito máximo estimado | $110,000 pesos |

---

## Resultados del modelo

- 31 productores evaluados
- 19% categoría B (elegible con garantías)
- 52% categoría C (alto riesgo)
- 29% categoría D (no elegible)
- Ninguno alcanzó categoría A — refleja la crisis real de precios en el sector (mínimos históricos, abril 2026)
