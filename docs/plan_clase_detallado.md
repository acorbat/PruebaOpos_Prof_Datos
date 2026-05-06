# Plan detallado de la clase (20 minutos)

## Tema de la clase

Inferencia estadistica y comparacion de modelos para datos experimentales en Fisica.

## Objetivos de aprendizaje

Al final de la exposicion, se espera que las y los estudiantes puedan:

1. Interpretar un conjunto de mediciones como realizaciones de un modelo probabilistico.
2. Explicar por que la verosimilitud es el objeto central de la inferencia frecuentista.
3. Entender el pasaje desde maxima verosimilitud hacia el enfoque bayesiano.
4. Evaluar un modelo usando evidencia estadistica (AIC/BIC, contraste F) y capacidad predictiva, no solo error de ajuste.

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
- Por que se eligio: introduce el marco correcto para decidir entre modelos, mas alla de minimizar error.

5. Contraste F para modelos anidados

- Que explicar: el test F como herramienta frecuentista para comparar modelos anidados bajo ruido gaussiano. Complemento hipotetico del AIC/BIC: criterios de seleccion vs test de hipotesis.
- Como explicarlo: introducir un segundo experimento guia, espectroscopia de emision, donde se mide intensidad $I_j$ en posiciones espectrales $\nu_j$ con ruido gaussiano. Modelo M1 (una linea de emision, $p_1=3$ parametros) anidado en M2 (dos lineas, $p_2=5$ parametros). Statistica:
$$F = \frac{(\mathrm{RSS}_1 - \mathrm{RSS}_2)/(p_2-p_1)}{\mathrm{RSS}_2/(n-p_2)} \sim F_{p_2-p_1,\,n-p_2} \text{ bajo } H_0.$$
  Rechazar $H_0$ si $F > F_{\alpha}$: la segunda linea es estadisticamente significativa.
- Por que se eligio: el contraste F es un resultado canonico de estadistica inferencial con aplicacion directa en fisica experimental (espectroscopia, ajuste de picos, modelos con estructura anidada). Ademas, el segundo experimento muestra que la eleccion de la herramienta depende del modelo de ruido: Poisson para conteos discretos, gaussiano para intensidades altas.
- Conexion con la clase: AIC/BIC y contraste F responden preguntas relacionadas con logica distinta. Presentar ambos cierra el bloque de comparacion de modelos de forma rigorosa.

## Estructura temporal (22 minutos)

1. Min 0-3: del dato experimental al modelo probabilistico.
2. Min 3-8: verosimilitud y maxima verosimilitud.
3. Min 8-13: inferencia bayesiana y rol del prior.
4. Min 13-18: comparacion de modelos (AIC/BIC) y contraste F para modelos anidados (nuevo experimento: espectroscopia).
5. Min 18-20: validacion y sobreajuste.
6. Min 20-22: cierre con sintesis metodologica y puente a entrevista.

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
