# Optimización de paneles solares en azoteas en la zona oriente de la CDMX

Proyecto académico de cálculo multivariable (Iztapalapa / Iztacalco, CDMX · 19.357° N, −99.067° O · diciembre de 2026). Modela cómo varía la densidad de potencia eléctrica sobre una azotea de 10 m × 10 m según la posición, la temperatura y la claridad atmosférica.

**Demo en línea:** https://agustncast-arch.github.io/Optimizaci-n_de_paneles_solares_en_azoteas_en_la_zona_oriente_de_la_CDMX/
**Presentación:** https://agustncast-arch.github.io/Optimizaci-n_de_paneles_solares_en_azoteas_en_la_zona_oriente_de_la_CDMX/presentacion.html

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Optimizacion_Paneles_Solares.docx` | Parte 1: documento de investigación (modelo, datos, metodología, resultados y referencias APA). |
| `index.html` | Parte 2: simulador interactivo **SolarLab** (sliders, superficie 3D, mapa 2D con gradiente, exportación CSV/PNG). |
| `presentacion.html` | Parte 3: presentación tipo pitch de 10 diapositivas. Funciona sin internet. |
| `LICENSE` | Licencia MIT. |

## Modelo matemático

```
R(x, y, T, α) = α · Imax · [1 − β(T − Tref)] · [1 − a(x − x₀)² + b(y − y₀)²]
```

| Parámetro | Valor de referencia |
|---|---|
| Imax | 1000 W/m² |
| α (índice de claridad) | 0.75 |
| β | 0.004 °C⁻¹ |
| Tref | 25 °C |
| a, b | 0.002 y 0.001 m⁻² |
| (x₀, y₀) | (5 m, 5 m) |

El único punto crítico interior es un **punto de silla** en el centro (det H < 0), por lo que los extremos están en la frontera de la azotea.

## Cómo usar el simulador

1. Abre `index.html` en un navegador (necesita internet para cargar Plotly y MathJax).
2. Mueve los sliders: **α**, **T**, **Lx** y **Ly**, o elige un escenario climático.
3. Revisa la superficie 3D, el mapa 2D con el campo gradiente y los cortes transversales.
4. Exporta los resultados con **Exportar CSV** (matriz de R con metadatos) o **Exportar PNG** (gráfica actual).

Para reproducir los resultados del documento usa **α = 0.75, T = 45 °C, Lx = 10 m, Ly = 10 m**:

| Resultado | Valor |
|---|---|
| K (potencia central) | 690.0 W/m² |
| Máximo en frontera | ≈ 707.3 W/m² |
| Mínimo en frontera | ≈ 655.5 W/m² |
| Potencia total | ≈ 68.43 kW |

Los escenarios del simulador son perfiles **ilustrativos**, no mediciones ni una consulta en vivo a NASA POWER.

## Reproducir el cálculo numérico en Python

Requiere `numpy` y `scipy`.

```python
import numpy as np
from scipy import integrate, optimize

Imax, alpha, beta, Tref, a, b, x0, y0 = 1000, 0.75, 0.004, 25, 0.002, 0.001, 5, 5
T = 45
x = np.linspace(0, 10, 201); y = np.linspace(0, 10, 201)
X, Y = np.meshgrid(x, y, indexing="ij")
K = alpha * Imax * (1 - beta * (T - Tref))
R = K * (1 - a * (X - x0)**2 + b * (Y - y0)**2)

P = integrate.simpson(integrate.simpson(R, x=y, axis=1), x=x)   # W
sol = optimize.root(lambda v: [-2*a*(v[0]-x0)*K, 2*b*(v[1]-y0)*K], [4, 4])
print(f"K = {K:.1f} W/m², P = {P/1000:.3f} kW, punto crítico = {sol.x}")
```

## Datos abiertos

Series diarias de **NASA POWER** (ALLSKY_SFC_SW_DWN, ALLSKY_KT y T2M), comunidad `RE`, licencia **CC BY 4.0**: https://power.larc.nasa.gov/
Limpieza: códigos −999 a NaN, interpolación de huecos de hasta 3 días, filtro IQR (×1.5) solo en temperatura y descarte de radiación físicamente imposible. El código completo está en la sección 4 del documento.

## Limitaciones

- No modela sombras de edificios vecinos ni acumulación de polvo.
- Los datos de radiación tienen resolución de 1° × 1°.
- La temperatura T2M subestima la temperatura real de la celda.
- Los coeficientes espaciales a y b son ilustrativos y requieren calibración con mediciones de campo.

## Licencia

Código y documentación bajo licencia [MIT](LICENSE). Los datos de NASA POWER se distribuyen bajo CC BY 4.0 y requieren atribución.

## Contacto

agustncas@gmail.com
