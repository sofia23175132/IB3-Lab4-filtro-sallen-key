# Laboratorio 4 — Filtro activo pasa-bajos Sallen-Key

Instrumentación Biomédica III · Escuela Profesional de Ingeniería Biomédica · Universidad Nacional Mayor de San Marcos

Archivos de soporte del Informe de Laboratorio N.º 4 (grupo G01): esquemáticos de LTspice, datos exportados, procesamiento en Excel, figuras y capturas de las simulaciones.

## Integrantes

| Apellidos y nombres | Código |
|---|---|
| Cava León, Elmer Alexis | 23190438 |
| Díaz Melendez, Sofia Marleny | 23190439 |
| Enriquez Villalobos, Cristhian Anghelo | 23190440 |
| Huarcaya Vasquez, Alice Gabriela | 23190121 |

Docente: Dra. María Elisia Armas Alvarado

## Circuito

Filtro pasa-bajos Sallen-Key de segundo orden y ganancia unitaria, simulado en LTspice con el modelo UniversalOpAmp2 alimentado con ±12 V.

| Parámetro | Valor |
|---|---|
| R1 = R2 | 8,2 kΩ |
| C1 / C2 | 220 nF / 100 nF |
| f0 teórica | 130,86 Hz |
| Q | 0,742 |
| fc teórica | 136,93 Hz |

![Diagrama de bloques](figuras/Lab4_G01_diagrama_bloques.png)

## Resultados

| Magnitud | Valor |
|---|---|
| fc medida (interpolación del barrido transitorio) | 135,31 Hz (−1,19 %) |
| fc según el análisis AC (cruce de −3 dB) | 136,77 Hz |
| Pendiente entre 500 Hz y 1 kHz | −40,08 dB/década |
| Diferencia máxima transitorio – AC | 0,012 dB |

![Curva de respuesta](figuras/Lab4_G01_curva_respuesta.png)

## Contenido

| Carpeta / archivo | Descripción |
|---|---|
| `esquematicos/Lab4_G01.asc` | Esquemático para el análisis transitorio (`.tran` + `.meas`); cambiar `.param f` para cada frecuencia |
| `esquematicos/Lab4_G01_AC.asc` | Mismo circuito con V1 en `AC 1` y la directiva `.ac dec 100 1 10k` |
| `datos/Lab4_G01_AC.txt` | Datos del análisis AC exportados de LTspice (magnitud en dB y fase en grados) |
| `datos/Lab4_G01_tabla3.csv` | Tabla 3: barrido transitorio y comparación con la curva AC |
| `procesamiento/Lab4_G01_EtapaC.xlsx` | Cálculo de f0, Q, fc, Tablas 3 a 5 y gráfica (con fórmulas) |
| `figuras/` | Diagrama de bloques y curva de respuesta |
| `capturas/etapaB_transitorio/` | Capturas de LTspice con el SPICE Output Log para cada frecuencia del barrido |
| `capturas/etapaC_AC/` | Captura del análisis AC y de la exportación de datos |

## Software

- LTspice 26.0.1 y 24.0.12 (Analog Devices), modelo UniversalOpAmp2.
- Microsoft Excel para el procesamiento de datos.
