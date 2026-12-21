# Dron y foto aérea · Guía de práctica · ARA 3594

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica una rutina leve de práctica de fotogramas aéreos: sesiones, fotogramas, repaso y meta de 4 semanas.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica una rutina leve de práctica de fotogramas aéreos: sesiones, fotogramas, repaso y meta de 4 semanas. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Las sesiones cortas repetidas vencen a las heroicas que se saltan.
- En el repaso se entrena de verdad el ojo.
- Cuenta fotogramas hechos y repasados, no horas estimadas.
- Termina cada sesión eligiendo el primer fotograma de mañana.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:35940> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Sesiones de práctica por semana** = `3.0`
- **Minutos por sesión** = `24.0`
- **Fotogramas por sesión** = `24.0`
- **Parte de repaso (%)** = `25.0`

Salidas:

- **Horas de práctica por semana**: `1.2`
- **Fotogramas por semana**: `72.0`
- **Minutos de repaso por semana**: `18.0`
- **Meta de sesiones en 4 semanas**: `12.0`

```console
$ ./bin/ara3594 demo
Drone & Aerial Photo Practice Coach
{"agent": "ara3594", "name": "Drone & Aerial Photo Practice Coach", "inputs": [3.0, 24.0, 24.0, 25.0], "result": [1.2, 72.0, 18.0, 12.0]}
$ ./bin/ara3594 calculate 3.0 24.0 24.0 25.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3594","port":35940}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no fotómetro: la matemática de exposición es exacta para el modelo (EV, pasos, pares equivalentes), pero la escena real, la medición y el gusto deciden el fotograma. Almacenamiento e impresión son estimaciones: verifica copias e impresiones de prueba. Tus fotos nunca salen de esta máquina.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
