# Plan detallado de la clase (20 minutos)

## Tema de la clase

Inferencia estadistica y comparacion de modelos para datos experimentales en Fisica.

## Objetivos de aprendizaje

Al final de la exposicion, se espera que las y los estudiantes puedan:

1. Interpretar un conjunto de mediciones como realizaciones de un modelo probabilistico.
2. Explicar por que la verosimilitud es el objeto central de la inferencia frecuentista.
3. Entender el pasaje desde maxima verosimilitud hacia el enfoque bayesiano.
4. Evaluar un modelo usando evidencia estadistica y capacidad predictiva, no solo error de ajuste.

## Ejemplo guia de la clase

Para sostener toda la exposicion se usa un unico ejemplo experimental: conteo de eventos de decaimiento en intervalos de tiempo fijos.

1. Dato observado: conteos $k_i$ por intervalo.
2. Modelo estadistico natural: $k_i \sim \mathrm{Poisson}(\lambda)$.
3. Parametro de interes: tasa media de conteo $\lambda$.
4. Uso didactico: mostrar como cambian estimacion e incertidumbre al comparar lectura frecuentista y bayesiana.

## Temas elegidos y razon de seleccion

1. Del dato al modelo probabilistico

- Que explicar: una medicion no es un numero exacto sino una realizacion de una variable aleatoria condicionada por un modelo fisico y un modelo de ruido.
- Como explicarlo: abrir con un ejemplo experimental y reformularlo enseguida en terminos de observaciones $D=\{x_i\}$ y parametros $\theta$.
- Por que se eligio: instala un punto de vista mas sofisticado y apropiado para estudiantes avanzados.

2. Inferencia frecuentista: verosimilitud y MLE

- Que explicar: funcion de verosimilitud, estimador de maxima verosimilitud y dependencia del metodo respecto de la distribucion asumida para el ruido.
- Como explicarlo: mostrar $L(\theta)=\prod_i f(x_i\mid \theta)$ y usar el ejemplo de conteos para exhibir que el MLE de $\lambda$ surge de la verosimilitud Poisson, mientras que en el caso gaussiano aparece minimos cuadrados.
- Por que se eligio: permite mostrar rigor sin quedar atrapado en un unico algoritmo de ajuste.

3. El salto bayesiano

- Que explicar: teorema de Bayes, prior, posterior e interpretacion de la incertidumbre en parametros.
- Como explicarlo: contrastar explicitamente la lectura frecuentista y bayesiana de $\lambda$ en el ejemplo de conteos, destacando que el prior debe respetar restricciones fisicas (como positividad).
- Por que se eligio: muestra actualidad metodologica y una forma natural de cuantificar incertidumbre.

4. Seleccion y validacion de modelos

- Que explicar: diferencia entre ajuste y generalizacion, sobreajuste, residuales, y criterios de comparacion como validacion predictiva, AIC o BIC.
- Como explicarlo: mostrar que un modelo mas complejo no es automaticamente mejor y que la complejidad debe justificarse fisicamente.
- Por que se eligio: cierra la clase con una idea fuerte sobre rigor cientifico y modelado responsable.

## Estructura temporal (20 minutos)

1. Min 0-3: del dato experimental al modelo probabilistico.
2. Min 3-8: verosimilitud y maxima verosimilitud.
3. Min 8-13: inferencia bayesiana y rol del prior.
4. Min 13-17: seleccion de modelos, residuales y validacion predictiva.
5. Min 17-20: cierre con sintesis metodologica y puente a entrevista.

## Que debe explicarse y como (guion operativo)

1. Enunciar el problema fisico antes de introducir cualquier formalismo estadistico.
2. Introducir la verosimilitud como respuesta a una pregunta concreta: que valores de parametro hacen mas plausibles los datos observados.
3. Usar minimos cuadrados solo como consecuencia del caso gaussiano, no como punto de partida.
4. Presentar Bayes como ampliacion conceptual, no como reemplazo dogmatico del enfoque frecuentista.
5. Mantener un ejemplo unico (conteos Poisson) para evitar saltos de contexto y reforzar comparabilidad entre enfoques.
6. Cerrar con mensaje: ajustar no es inferir, e inferir no es validar automaticamente.

## Razon global de la propuesta

La clase esta optimizada para tiempo corto pero con nivel avanzado: evita repasar herramientas elementales ya conocidas y concentra el tiempo en el marco conceptual que articula datos, ruido, parametros y seleccion de modelos. La propuesta muestra criterio estadistico, conexion con practica experimental y capacidad de sintesis.

## Preparacion para la entrevista de 15 minutos

Posibles ejes de preguntas y respuesta sugerida:

1. Eleccion de contenidos:

- Respuesta: se priorizo un nucleo conceptual mas general que minimos cuadrados, adecuado para estudiantes avanzados y transferible a distintos tipos de datos experimentales.

2. Profundidad matematica:

- Respuesta: se calibro para grado avanzado, priorizando estructura inferencial y lectura fisica de los supuestos estadisticos.

3. Evaluacion de aprendizaje:

- Respuesta: preguntas de chequeo conceptual durante la exposicion y un cierre donde se distingue explicitamente ajuste, inferencia y validacion.

4. Extensiones:

- Respuesta: abrir hacia MCMC, inferencia jerarquica, regularizacion en problemas mal condicionados y tecnicas robustas frente a outliers.
