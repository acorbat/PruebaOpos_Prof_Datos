# Notas de ensayo oral por diapositiva

Estas notas estan pensadas para una exposicion de 20 minutos dirigida a estudiantes avanzados de grado de Fisica. El objetivo no es leerlas, sino usarlas como guia de ritmo, enfasis y transicion.

## Slide 1 - Portada

**Tiempo sugerido:** 1 minuto

**Que decir**

Presentar el tema como un problema inferencial central en la practica experimental: no basta con medir, hay que decidir que estructura probabilistica y que modelo fisico hacen inteligibles los datos.

**Enfasis**

Marcar desde el inicio que la clase une tres planos:

1. Datos observados.
2. Parametros y modelos.
3. Criterios de validacion.

**Transicion**

"Voy a organizar la clase en cuatro pasos: verosimilitud, enfoque bayesiano, comparacion de modelos y validacion." 

## Slide 2 - Hoja de ruta

**Tiempo sugerido:** 1 minuto

**Que decir**

Explicar brevemente el recorrido para que la audiencia sepa que la clase tiene una estructura deliberada. Mostrar que la seleccion de temas responde a un criterio conceptual, no a una lista exhaustiva.

**Enfasis**

Aclarar que no se busca exhaustividad, sino un hilo robusto: del dato al modelo, y del modelo a la validacion.

**Transicion**

"El primer punto es cambiar la pregunta: no que recta ajusta mejor, sino que modelo probabilistico hace plausibles nuestros datos." 

## Slide 3 - Objetivos de aprendizaje

**Tiempo sugerido:** 1 minuto

**Que decir**

Enunciar objetivos en lenguaje operativo: formular el problema probabilisticamente, estimar parametros y justificar decisiones de modelado.

**Enfasis**

Subrayar que la meta no es solo estimar parametros, sino defender metodologicamente por que ese procedimiento es razonable.

**Transicion**

"Para fijar ideas, partamos de una pregunta general: como conectamos un conjunto de mediciones con un parametro fisico desconocido." 

## Slide 4 - Del dato al modelo probabilistico

**Tiempo sugerido:** 2 minutos

**Que decir**

Plantear que el objeto primario no es el dato aislado, sino el mecanismo probabilistico que genera los datos una vez fijados ciertos parametros. Introducir notacion $D=\{x_i\}$ y $f(x\mid \theta)$ sin sobreactuar formalismo.

**Puntos clave a mencionar**

1. Los datos no se interpretan sin supuestos sobre el ruido.
2. El parametro fisico aparece mediado por un modelo estadistico.
3. La pregunta no es que curva entra mejor, sino que modelo explica mejor.

**Enfasis**

No presentar formulas como un ritual algebraico. Primero fijar que problema responde cada objeto matematico.

**Transicion**

"Una vez fijado ese punto de vista, el ejemplo lo vuelve concreto: los conteos de decaimiento que registramos." 

## Slide 5 - Ejemplo guia: conteo de decaimientos

**Tiempo sugerido:** 1.5 minutos

**Que decir**

Presenta el contexto experimental: en intervalos fijos de tiempo se registran conteos $k_i$ de eventos de decaimiento. El modelo natural es Poisson con tasa $\lambda$. Indicar que este ejemplo se usara como hilo conductor para los proximos tres bloques.

**Enfasis**

Subrayar que el modelo estadistico surge del experimento, no se impone por conveniencia algebraica.

**Frase corta sugerida**

"No elegimos Poisson por elegancia: lo elegimos porque los conteos son discretos y el proceso es estacionario."

**Transicion**

"Con ese ejemplo en mente, aparece naturalmente el objeto central de la inferencia frecuentista: la verosimilitud."

## Slide 6 - Verosimilitud y maxima verosimilitud

**Tiempo sugerido:** 3 minutos

**Que decir**

Presentar la funcion de verosimilitud y explicar que el estimador de maxima verosimilitud elige el parametro que hace mas plausibles los datos observados. Mostrar que el metodo no es unico: depende de la distribucion asumida para el ruido.

1. Ruido gaussiano conduce a minimos cuadrados.
2. Ruido poissoniano conduce a una funcion objetivo distinta.
3. El algoritmo correcto depende del experimento.

**Enfasis**

Distinguir claramente entre una receta numerica y un principio inferencial general.

**Tip de ritmo**

Usar solo una frase para cada caso de ruido (gaussiano y poissoniano) para no consumir tiempo algebraico.

**Advertencia didactica**

Evitar derivaciones extensas. Lo importante es que el jurado vea el cambio de nivel conceptual.

**Transicion**

"Hasta aqui tratamos al parametro como fijo. El enfoque bayesiano cambia justamente esa lectura." 

## Slide 7 - El salto bayesiano

**Tiempo sugerido:** 3 minutos

**Que decir**

Introducir el teorema de Bayes y explicar que el prior permite incorporar conocimiento fisico previo, mientras que la posterior resume lo que sabemos despues de observar los datos.

**Frase corta sugerida**

"Bayes no reemplaza la fisica: la obliga a explicitar supuestos previos."

**Enfasis**

Subrayar que este marco cuantifica incertidumbre sobre parametros de manera natural y es especialmente util cuando hay restricciones fisicas previas o pocos datos.

**Que evitar**

No abrir una discusion larga sobre filosofias de probabilidad. La comparacion debe ser funcional para el problema experimental.

**Transicion**

"Pero inferir parametros no alcanza: todavia hay que decidir si el modelo elegido merece confianza." 

## Slide 8 - Comparacion de modelos

**Tiempo sugerido:** 4 minutos

**Que decir**

Explicar que dos modelos pueden ajustar razonablemente bien los datos observados y, aun asi, diferir en complejidad o poder predictivo. Introducir AIC/BIC o evidencia predictiva como criterios para no premiar automaticamente al modelo mas flexible.

**Enfasis**

Insistir en que el problema no es solo estimar parametros, sino decidir que estructura del modelo esta justificada por los datos y por la fisica.

**Frase util**

"En fisica experimental, un modelo mas complejo solo es mejor si explica mas sin convertir el ruido en estructura." 

**Transicion**

"Los criterios globales como AIC o BIC nos orientan, pero cuando los modelos son anidados tenemos una herramienta frecuentista especifica: el contraste F." 

## Slide 9 - Contraste F: modelos anidados

**Tiempo sugerido:** 2.5 minutos

**Contexto del experimento extendido**

Se usa el mismo experimento guia: conteo de decaimientos $k_i$ en intervalos de tiempo fijos. La pregunta nueva es si la tasa es estable durante toda la medicion o presenta una deriva temporal. Para conteos altos ($k_i \gg 1$) la aproximacion gaussiana es valida, lo que habilita el test F.

**Que decir**

Presenta los dos modelos anidados sobre el mismo experimento:

- M1: tasa constante $\lambda$ (1 parametro).
- M2: tasa con deriva lineal $\lambda(t) = a + bt$ (2 parametros). M1 es M2 con $b = 0$.

El contraste F pregunta si la reduccion de RSS al agregar la deriva es mayor de lo esperado por azar bajo $H_0$.

**Frase util**

"La tasa tiene una deriva real solo si la reduccion en error supera lo atribuible a la variabilidad muestral."

**Conexion con la clase**

Subrayar que el regimen de conteos altos conecta el modelo Poisson del ejemplo guia con la aproximacion gaussiana requerida por el test F. La transicion entre regimenes es en si misma un mensaje sobre limites de validez de modelos estadisticos.

**Enfasis**

Distinguir claramente: AIC/BIC son criterios de seleccion; el contraste F es un test de hipotesis. Responden preguntas relacionadas pero con logica diferente.

**Que evitar**

No detallar la distribucion $F$ mas alla de nombrarla. El mensaje es el principio, no la tabla de cuantiles.

**Transicion**

"Con eso, llegamos al ultimo paso: validar que el modelo no solo ajuste, sino que generalice fuera de la muestra." 

## Slide 10 - Validacion y sobreajuste

**Tiempo sugerido:** 3 minutos

**Que decir**

Presentar residuales, validacion predictiva y sobreajuste como parte de una misma idea: un modelo debe sobrevivir fuera del conjunto de datos con el que fue calibrado.

**Enfasis**

Diferenciar claramente:

1. Buen ajuste in-sample.
2. Buen comportamiento predictivo.
3. Interpretacion fisicamente razonable.

**Cierre conceptual de la slide**

Un modelo validado no es el que memoriza mejor, sino el que mantiene poder explicativo y predictivo sin sobreajustar.

**Tip de cierre**

Cerrar esta slide con una checklist oral de 3 items: residuales, prediccion out-of-sample y plausibilidad fisica.

**Transicion**

"Con esto podemos cerrar la clase con una idea simple: inferir en fisica es elegir, justificar y poner a prueba modelos." 

## Slide 11 - Cierre

**Tiempo sugerido:** 1.5 minutos

**Que decir**

Retomar tres mensajes: la verosimilitud organiza la inferencia frecuentista, Bayes permite incorporar informacion fisica previa, y la validacion evita confundir ajuste con conocimiento.

**Enfasis**

Cerrar con una idea fuerte y recordable: un modelo fisico no se elige por comodidad algebraica, sino por su capacidad de explicar datos con supuestos defendibles.

**Transicion a entrevista**

Mencionar que, si hubiera mas tiempo, la discusion naturalmente se extenderia a MCMC, modelos jerarquicos, regularizacion y metodos robustos frente a outliers.

## Slide 12 - Gracias

**Tiempo sugerido:** 30 segundos

**Que decir**

Cerrar con disponibilidad para preguntas. Si se abre la entrevista inmediatamente, usar esta slide como pausa breve para cambiar del modo expositivo al modo dialogo.

## Distribucion total sugerida

1. Slides 1 a 3 (portada, ruta, objetivos): 3 minutos.
2. Slide 4 (dato al modelo): 1.5 minutos.
3. Slide 5 (ejemplo guia Poisson): 1.5 minutos.
4. Slide 6 (verosimilitud y MLE): 3 minutos.
5. Slide 7 (inferencia bayesiana): 3 minutos.
6. Slide 8 (comparacion: AIC/BIC): 2.5 minutos.
7. Slide 9 (contraste F, modelos anidados): 2.5 minutos.
8. Slide 10 (validacion y sobreajuste): 3 minutos.
9. Slides 11 y 12 (cierre y gracias): 2 minutos.

Total estimado: 22 minutos.

## Recomendaciones de ensayo

1. Ensayar una primera version de 22 minutos para identificar recortes naturales.
2. Ensayar una segunda version de 19 minutos priorizando pausas y claridad.
3. Preparar una expansion opcional de 2 minutos sobre por que minimos cuadrados surge del caso gaussiano.
4. Tener listas dos respuestas breves para la entrevista: por que se eligio una clase centrada en inferencia y por que regularizacion quedo como extension y no como nucleo.
