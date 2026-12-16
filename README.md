# Proyecto aplicado: reconstrucción tomográfica

**¿Cómo reconstruir una imagen a partir de mediciones tomadas desde distintas direcciones?** En este trabajo de Métodos Computacionales exploramos ese problema inverso mediante álgebra lineal, optimización y programación en Python.

Partimos de una imagen sintética pequeña, simulamos las mediciones de los rayos y construimos el modelo `Ax = b`: la matriz `A` describe la adquisición, `b` contiene las mediciones y `x` representa la imagen que queremos recuperar. Después estudiamos cuándo la reconstrucción es única y qué ocurre al agregar ruido.

## Qué exploramos

- **Información y unicidad:** rango, espacio nulo y cantidad de direcciones de medición.
- **Reconstrucción por mínimos cuadrados:** diferencia entre ajustar las mediciones y recuperar la imagen original.
- **Optimización:** comparación de descenso por gradiente, Newton y la solución de referencia de NumPy.
- **Ruido y regularización:** equilibrio entre reducir irregularidades y conservar bordes y detalles.
- **Un problema de mayor escala:** reconstrucción de una imagen de **128 × 128 píxeles**, con **90 ángulos**, 16.470 mediciones y matrices dispersas.

## Una muestra del trabajo

![Comparación de reconstrucciones tomográficas con distintos valores de regularización](figuras/ejercicio_10_figura_04.png)

*Al aumentar la regularización, la reconstrucción se suaviza: disminuyen las irregularidades, pero una penalización excesiva también puede borrar detalles. Comparación del ejercicio 10.*

[Explorar el ejercicio 10](ejercicio_10.ipynb) · [Ver la consigna](TP_Metodos_Computacionales.pdf)

Este repositorio contiene un notebook de Jupyter por ejercicio. Los notebooks están preparados para ejecutarse de principio a fin de manera independiente.

## Requisitos

Se recomienda utilizar Python 3.11 y crear un entorno virtual. Las dependencias utilizadas están enumeradas en `requirements.txt` y pueden instalarse con:

```powershell
python -m pip install -r requirements.txt
```

Después de instalar las dependencias, se debe seleccionar como kernel de cada notebook el intérprete del entorno virtual. En Windows, si el entorno se creó en la raíz del proyecto, su ruta es:

```text
.venv\Scripts\python.exe
```

## Bibliotecas

Los cálculos numéricos y las visualizaciones utilizan principalmente `numpy`, `scipy` y `matplotlib`.

También se utiliza `pandas` en los ejercicios 5, 6, 9 y 10 únicamente para organizar y presentar los resultados en forma de tablas. `pandas` no interviene en los cálculos numéricos ni en los métodos de reconstrucción. Las tablas estilizadas requieren además `jinja2`.

## Archivos auxiliares

El ejercicio 10 necesita los siguientes archivos, que deben conservarse en la misma carpeta que el notebook:

- `cargar_datos_tomografia.py`
- `datos_tomografia_final_128.npz`

La carpeta `figuras/` contiene las visualizaciones exportadas de los notebooks. Los nombres siguen el formato `ejercicio_XX_figura_YY.png`.

El archivo `uso_ia.txt` documenta el uso de herramientas de IA generativa durante el desarrollo y la revisión del proyecto.
