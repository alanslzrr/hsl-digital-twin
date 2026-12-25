<div align="center">

# Flota HSL

**Seguimiento, simulación y predicción de llegada en Helsinki**

[![Grafana 13.2.2](docs/badges/grafana.svg)](https://grafana.com/)
[![Node-RED 5.0.7](docs/badges/nodered.svg)](https://nodered.org/)
[![InfluxDB 2.7.12](docs/badges/influxdb.svg)](https://docs.influxdata.com/influxdb/v2/)
[![Mosquitto 2.1.2](docs/badges/eclipsemosquitto.svg)](https://mosquitto.org/)

[English](README.md) · **Español**

[Presentación del proyecto](https://alansalazar.com/es/projects/hsl-digital-twin/1) · [Memoria en PDF](docs/memoria.pdf) · [Puesta en marcha](docs/puesta-en-marcha.md) · [Resultados](docs/resultados.md)

</div>

**Ver qué hace una línea de tranvía, anticipar sus llegadas y probar decisiones antes de aplicarlas.**

Flota HSL surge de la necesidad de entender en un solo lugar el funcionamiento de una línea de tranvía y de saber qué cambiaría una decisión sin probarla en vehículos reales. Su principal propuesta de valor es conectar las tres vistas que eso requiere: la posición en directo, la llegada prevista y un simulador para ensayar órdenes.

El sistema recibe las posiciones de la línea 4 de Helsinki, comprueba sus datos y sigue cada tranvía sobre el mapa. El histórico permite consultar retrasos en Grafana, combinar meteorología y puntualidad para el plan de invierno y comparar una predicción de llegada con una estimación basada en distancia y velocidad.

## El mapa en funcionamiento

![Flota real y simulada en Worldmap](docs/demo/flota-simulacion.gif)

Grabación del laboratorio del 30 de septiembre de 2026. Los marcadores reales reciben HSL y los amarillos pertenecen al simulador. La grabación conserva unos treinta segundos del laboratorio y se repite automáticamente.

## Del mensaje al panel

HSL publica posiciones y eventos por MQTT. Node-RED valida y normaliza los mensajes, distribuye el estado mediante Mosquitto y actualiza Worldmap e InfluxDB. Grafana consulta el histórico. Open-Meteo aporta el contexto meteorológico y un servicio Python ejecuta el modelo LightGBM y evalúa sus predicciones al recibir las llegadas.

![Arquitectura de adquisición, distribución y consulta](docs/diagrams/arquitectura.svg)

| Seguimiento | Plan de invierno | Predicción de llegada |
| --- | --- | --- |
| Posiciones, velocidad y estado de cada vehículo | Decisión según nieve prevista y evolución del retraso | Comparación del modelo con una línea base cinemática |
| Validación, mensajes retenidos y almacenamiento temporal | Comprobación de ventanas completas y datos vigentes | Evaluación por horizonte, viaje, parada y estado de marcha |
| [Contrato MQTT](docs/contrato-mqtt.md) | [Diagrama de la decisión](docs/diagrams/plan-invierno.svg) | [Diagrama de evaluación](docs/diagrams/evaluacion-eta.svg) |

## Una flota donde probar decisiones

El simulador reconstruye la ruta observada, reproduce marcha y paradas y compara nieve, cortes y refuerzos. La regla de retención consulta la regularidad antes de actuar y solo envía órdenes a vehículos simulados. Las posiciones sintéticas quedan separadas de HSL, del plan de invierno y del ETA.

![Simulación y control de la flota](docs/diagrams/simulacion.svg)

La observación en vivo reunió cuatro parejas durante treinta minutos. Los ensayos pareados muestran que retener más tiempo puede empeorar la regularidad; no identifican un óptimo económico sin datos de pasajeros. La [simulación completa](docs/simulacion.md) reúne S1–S5, figuras, parámetros y resultados.

## Resultados de la comparación

La ventana del 29 de septiembre reúne **20 786 predicciones**. El MAE expresa el error absoluto medio en segundos; un valor menor indica una estimación más cercana a la llegada observada. La línea base divide la distancia a la parada entre la velocidad, con un mínimo de 1 m/s.

| Casos evaluados | Casos | Línea base | Modelo |
| --- | ---: | ---: | ---: |
| Conjunto de la ventana | 20 786 (100 %) | 29,39 s | **15,89 s** |
| Vehículos parados, a menos de 1 m/s | 2 165 (10,4 %) | 164,86 s | **24,17 s** |
| Vehículos en marcha | 18 621 (89,6 %) | **13,64 s** | 14,93 s |
| En marcha, a menos de 30 s de llegar | 9 777 (47,0 %) | **3,98 s** | 11,62 s |
| En marcha, de 30 a 60 s | 5 391 (25,9 %) | 14,38 s | **11,58 s** |
| En marcha, a más de 60 s | 3 453 (16,6 %) | 39,81 s | **29,54 s** |

La ventaja global del modelo procede de los vehículos parados, donde la línea base divide la distancia entre la velocidad mínima y da estimaciones muy altas si el tranvía aún está lejos de la parada. En marcha, cerca del 90 % de los casos, la línea base tiene menor error medio: el modelo pierde a menos de 30 segundos de la llegada y gana en horizontes mayores. Las filas de vehículos parados y en marcha son medias ponderadas por número de casos de los seis grupos de [`eta-vivo-2h.json`](results/eta-vivo-2h.json).

El modelo evaluado, `piloto-1`, se entrenó con datos de unos 14 minutos de un solo día y 8 vehículos: 6 250 filas del 29 de septiembre, entre las 12:52 y las 13:06 UTC, con un corte temporal de 5 000 filas de entrenamiento y 1 250 de prueba ([`eta-resultado.json`](results/eta-resultado.json)). El primer emparejamiento podía admitir llegadas posteriores al corte, por lo que el error sobre esas filas de prueba es orientativo; la evaluación en vivo no se ve afectada. La ventana en vivo es del mismo día, por lo que el resultado no se extiende a otros días, líneas o condiciones meteorológicas. La [evaluación completa](docs/resultados.md) separa los seis grupos y explica las versiones utilizadas.

![Panel de comparación con las dos series de error y el desglose por grupos](docs/screenshots/grafana-eta-2h-corregida.jpg)

## Explorar el proyecto

| Recurso | Contenido |
| --- | --- |
| [Memoria técnica](docs/memoria.md) · [PDF](docs/memoria.pdf) | Objetivos, metodología, implementación y resultados con figuras |
| [Puesta en marcha](docs/puesta-en-marcha.md) | Servicios, credenciales, importación del flujo y ejecución del ETA |
| [Flujo de Node-RED](flows/hsl.json) | Adquisición, validación, mapa y reglas meteorológicas |
| [Servicio ETA](src/eta_ml.py) | Preparación de datos, entrenamiento, inferencia y evaluación |
| [Configuración del entorno](compose.yaml) | Contenedores, red y volúmenes persistentes |
| [Pruebas de funciones](tests/funciones.test.cjs) · [Integración simulada](tests/simulacion.test.cjs) · [Motor](tests/test_simulacion.py) | 61 casos aislados sin escribir en el laboratorio |
| [Resultados guardados](results/) | Métricas agregadas y registros de comprobación |

## Ejecutarlo en local

La [guía de puesta en marcha](docs/puesta-en-marcha.md) explica la configuración del entorno y las conexiones entre servicios. Los logos de la cabecera indican las versiones comprobadas en el laboratorio. La configuración de Docker conserva las etiquetas de imagen definidas en `compose.yaml`.

El repositorio incluye el código, las paradas, los flujos, los paneles y los resultados resumidos. Los históricos individuales y los pesos del modelo se conservan fuera de Git. Para emitir nuevas predicciones hay que recopilar datos y entrenar un modelo. El sistema actúa sobre vehículos simulados, nunca sobre transporte real ni recursos físicos.

Las pruebas de funciones se ejecutan sin iniciar los contenedores.

```sh
node --test tests/*.test.cjs
python3 -m unittest discover -s tests -p "test_*.py"
python3 scripts/verificar_publicacion.py
```

## Generar la memoria

```sh
bash docs/pdf/build.sh
```

La compilación utiliza Pandoc, LaTeX, `latexmk`, `rsvg-convert` y Python 3. Toma las figuras de `docs/` y genera `docs/memoria.pdf`.

## Licencia y datos

El código se publica con licencia [MIT](LICENSE). Las paradas y la ruta proceden de HSL a través de Digitransit (© Digitransit 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) y la meteorología, de [Open-Meteo](https://open-meteo.com/). La licencia MIT no cubre esos datos ni el logotipo de la universidad incluido en la memoria.
