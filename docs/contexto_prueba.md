# Contexto del proyecto y de la prueba

## Objetivo general

Este proyecto organiza el material para una prueba de oposicion de un concurso docente de profesor interino simple de Fisica Aplicada y Datos.

La meta es contar con:

1. Un guion pedagogico claro para una clase corta.
2. Un soporte visual de diapositivas en LaTeX compilable de forma reproducible.
3. Una base versionada con Git para iterar y ensayar la exposicion.

## Instructivo de la prueba

Segun el jurado:

"La prueba de oposicion consistira en una exposicion oral en la que debera dictarse una clase de 20 minutos, dirigida a estudiantes avanzados de grado de la carrera de Fisica, sobre tratamiento estadistico y modelado de datos experimentales. A continuacion se realizara una entrevista personal de 15 minutos de duracion."

## Criterio de diseno para esta preparacion

1. Priorizar claridad conceptual por encima de cobertura extensa.
2. Tratar la estadistica como parte del modelado fisico, no como post-procesamiento.
3. Mostrar herramientas de inferencia acordes a estudiantes avanzados de la carrera.
4. Mantener un hilo narrativo unico para sostener el tiempo disponible.
5. Dejar lista una estructura apta para practica cronometrada.

## Enfoque academico adoptado

La version actual del material evita centrar la clase en un ajuste lineal elemental. En su lugar, toma como nucleo conceptual la inferencia estadistica para datos experimentales:

1. Verosimilitud y estimacion por maxima verosimilitud.
2. Relacion entre supuestos sobre el ruido y funcion objetivo.
3. Enfoque bayesiano como marco natural para incorporar conocimiento previo y cuantificar incertidumbre en parametros.
4. Comparacion y validacion de modelos como criterio epistemico, no solo numerico.

Este encuadre resulta mas adecuado para estudiantes avanzados porque muestra madurez metodologica, articula estadistica con fisica experimental y deja a minimos cuadrados en el lugar correcto: un caso particular de un problema inferencial mas general.

## Uso de Pixi para compilar la clase

Este repositorio usa Pixi para asegurar un entorno reproducible.

### Primer uso

```bash
pixi install
```

### Compilar diapositivas

```bash
pixi run build-slides
```

Salida esperada:

- `slides/build/clase_oposicion.pdf`

### Compilacion con archivos intermedios (depuracion)

```bash
pixi run build-slides-keep
```

### Limpiar salida

```bash
pixi run clean-slides
```

## Clase preparada

**Titulo:** Inferencia estadistica en datos experimentales  
**Docente:** Agustin Corbat  
**Institucion:** Departamento de Fisica, FCEN-UBA

### Ejemplo guia

El hilo conductor de la clase es el conteo de eventos de decaimiento radiactivo en intervalos de tiempo fijos. El modelo estadistico natural es $k_i \sim \mathrm{Poisson}(\lambda)$, donde $\lambda$ es la tasa media a inferir. Este ejemplo se usa para articular verosimilitud, prior bayesiano y comparacion de modelos dentro de un unico escenario fisico concreto.

### Estructura de la clase (11 diapositivas)

| Slide | Contenido |
|-------|-----------|
| 1 | Portada |
| 2 | Hoja de ruta |
| 3 | Objetivos de aprendizaje |
| 4 | Del dato al modelo probabilistico |
| 5 | Ejemplo guia: conteo de decaimientos (Poisson) |
| 6 | Verosimilitud y maxima verosimilitud |
| 7 | El salto bayesiano |
| 8 | Comparacion de modelos |
| 9 | Validacion y sobreajuste |
| 10 | Cierre |
| 11 | Gracias |

### Decisiones de diseno tomadas

- Se descarto el ajuste lineal elemental como eje central de la clase.
- Minimos cuadrados se presenta como caso particular del enfoque gaussiano de MLE.
- Regularizacion, MCMC y modelos jerarquicos quedan como extensiones para la entrevista.

## Estado del repositorio

- Rama principal: `main` (commit inicial de estructura y version anterior con ajuste lineal).
- Rama activa de trabajo: `rethink-class-approach` (rediseno completo hacia inferencia estadistica avanzada, portada con nombre del docente, ejemplo Poisson integrado, notas de ensayo y plan actualizados).
- Todos los artefactos de compilacion estan en `.gitignore`; el PDF se genera con `pixi run build-slides`.

## Estructura minima de entregables

1. `docs/plan_clase_detallado.md`: contenido y estrategia didactica minuto a minuto.
2. `docs/notas_ensayo_oral.md`: guion de exposicion por diapositiva con tiempos, enfasis y transiciones.
3. `slides/clase_oposicion.tex`: diapositivas en un unico archivo, separadas por comentarios LaTeX.
