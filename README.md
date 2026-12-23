# Asistente de preselección para el estudio clínico EST-01

Desafío técnico · Problema 3: estudios clínicos, aviso al médico de un posible candidato.

El asistente contrasta cada nota clínica con los siete criterios del estudio ficticio EST-01. Prepara un aviso para el médico tratante y una ficha con la evidencia textual y los datos faltantes. El médico decide si conversa con el paciente y el equipo científico confirma la elegibilidad.

En las 30 notas etiquetadas, el asistente acertó **30 de 30** clasificaciones y **210 de 210** criterios. La regla simple acertó **14 de 30** y descartó a los diez candidatos. En otras diez notas ficticias con distinta redacción, el asistente acertó **8 de 10**; los dos casos en que se equivocó pasaron a revisión.

## Cómo se ejecuta
[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AlIegretto/asistente-estudio-clinico/blob/main/problema3_asistente.ipynb)

1.- Abrir `problema3_asistente.ipynb` en Colab con el botón o en Jupyter desde una copia del repositorio. Usar exclusivamente datos ficticios.

2.- Ejecutar todas las celdas. La primera trae el repositorio con los datos, si no están junto al notebook, e instala `sentence-transformers` solo si falta; el resto usa pandas y scikit-learn.

3.- La primera ejecución descarga la red preentrenada, de cerca de 460 MB. Después, las 60 notas se evalúan en pocos segundos, en CPU.

Las salidas quedan en `salidas/`; el notebook ya trae los resultados de su última ejecución.

Para repetir la ejecución local en Jupyter, usar Python 3.13 e instalar las versiones de las librerías con `python -m pip install -r requirements.txt`. Las versiones disponibles en Colab pueden variar.

## Decisiones
1.- **Leer y decidir, por separado.** Hay 30 notas etiquetadas, y de cada motivo de descarte hay entre uno y tres casos: no alcanza para aprender la decisión. Además, la decisión ya está escrita en el protocolo. Por ende, el trabajo está en leer bien la nota; decidir es aplicar los criterios tal cual.

2.- **Reglas de lectura.** Las palabras clave se definieron a partir del protocolo, las 30 notas sin etiqueta y vocabulario clínico como «DM», «ensayo» y los tipos de insulina. Las 30 notas etiquetadas se usan para evaluar el asistente. Las pruebas posteriores con cambios de redacción se informan por separado.

3.- **Red neuronal de respaldo, sin entrenamiento.** Cuando las palabras clave no encuentran un criterio, una red ya entrenada (`paraphrase-multilingual-MiniLM-L12-v2`) busca la cláusula más parecida, mediante KNN sobre embeddings contra las cláusulas de desarrollo. La red encuentra la frase, pero el valor lo lee el mismo lector de las reglas, porque la red confunde «usa insulina» con «no usa insulina». Además, nunca descarta por sí sola: si su hallazgo excluiría al paciente, el criterio queda sin información.

4.- **Ante la duda, revisar.** Las fechas con solo mes y año se leen como un rango de días posibles; si el rango cruza el límite del protocolo, el criterio queda sin información. Lo mismo ocurre con dos valores contradictorios o una mención en duda («se solicita test de embarazo»).

5.- **Privacidad.** Antes de evaluar la nota se ocultan los datos de contacto. Si el nombre acompaña a la edad en «Paciente Nombre Apellido de 50 años», se conserva «50 años» como cita literal.

6.- **Aviso por plantilla.** Se genera un aviso para cada posible candidato y cada caso por revisar. El aviso identifica al paciente solo por su código e indica qué se cumple y qué falta. El notebook simula el envío y las respuestas del médico: visto, aceptó evaluar o descartó. El registro usa la hora de Chile. No se contacta a médicos ni a pacientes.

7.- **Codificación.** El diagnóstico se codifica con la CIE-10 (E11 para diabetes tipo 2; E10 para tipo 1). El sexo biológico se lee con los códigos de la Norma Técnica N°231: el embarazo no aplica en hombres (código 1) ni sobre los 50 años.

## Métrica
La métrica principal es **candidatos perdidos**: un candidato que queda como no candidato no recibe aviso, y es el error que el protocolo no tolera; debe ser cero. Los demás errores cuestan menos: un caso por revisar es trabajo manual, y un falso candidato lo descarta el médico al ver la evidencia. Por eso, con «posible candidato» como clase positiva, se informan la **sensibilidad**, es decir, la proporción de candidatos reales que se marcan como tales, y la **especificidad**, la proporción de los demás que quedan fuera; un candidato que va a revisar baja la sensibilidad, aunque no se pierde, porque igual recibe aviso. Se suman la **exactitud balanceada** y el **F1 macro**, que pesan igual las tres clases (10, 14 y 6 pacientes), y el porcentaje que va a **revisar**, que mide el trabajo manual. La exactitud sola no basta: una regla que descarta a todos acierta 14 de 30 sin encontrar a ningún candidato.

## Resultados en las 30 notas etiquetadas

| Modelo | Exactitud | Sensibilidad | Especificidad | Exactitud balanceada | F1 macro | Candidatos perdidos (de 10) | A revisar | Cita la nota |
|---|---|---|---|---|---|---|---|---|
| **Asistente (reglas + red)** | **1,000** | **1,000** | **1,000** | **1,000** | **1,000** | **0** | 20 % | Sí, literal |
| Asistente (solo reglas) | 1,000 | 1,000 | 1,000 | 1,000 | 1,000 | 0 | 20 % | Sí, literal |
| Regla simple de palabras clave | 0,467 | 0,000 | 1,000 | 0,333 | 0,212 | 10 | 0 % | No |
| Naive Bayes | 0,467 | 0,533 | 0,700 | 0,384 | 0,349 | 4,7 | 3,3 % | No |
| Random Forest | 0,467 | 0,333 | 0,717 | 0,376 | 0,344 | 6,0 | 3,3 % | No |
| SVM | 0,400 | 0,500 | 0,583 | 0,365 | 0,359 | 4,0 | 11,1 % | No |
| MLP | 0,467 | 0,500 | 0,633 | 0,381 | 0,340 | 4,7 | 1,1 % | No |
| Árbol de decisión (datos leídos) | 0,411 | 0,433 | 0,733 | 0,377 | 0,377 | 3,0 | 25,6 % | No |

- **Regla simple:** posible candidato si la nota menciona la diabetes tipo 2 y la HbA1c, y no menciona embarazo, insuficiencia renal, insulina ni estudio. Descarta las 30 notas: «insulina» y «estudio» aparecen en casi todas, casi siempre negadas («Sin insulina», «No participa en otros estudios clínicos»).
- **Modelos entrenados:** Naive Bayes, Random Forest, SVM y MLP usan bolsa de palabras; el árbol usa los datos que leyó el asistente. Se informa el promedio de una validación cruzada estratificada de 5 partes, repetida 3 veces. Se fijaron los parámetros sin optimizarlos sobre las 30 notas: SVM lineal, MLP con una capa oculta de 50 neuronas y árbol de profundidad máxima 5.

## Prueba de robustez
Las 30 notas etiquetadas siguen una plantilla. Para probar otras formas de escribir se prepararon [10 notas adicionales](prueba_robustez/) con abreviaturas, paráfrasis, negaciones, dudas, valores contradictorios de HbA1c y datos personales ficticios. Los cinco modelos comparativos se entrenaron con las 30 notas etiquetadas y se probaron en estas 10. Al ser notas propias, el resultado es indicativo.

| Modelo | Exactitud | Sensibilidad | Especificidad | Exactitud balanceada | F1 macro | Candidatos perdidos | A revisar |
|---|---|---|---|---|---|---|---|
| **Asistente (reglas + red)** | **0,800** | **0,750** | **1,000** | **0,850** | **0,749** | **0** | 30 % |
| Asistente (solo reglas) | 0,700 | 0,500 | 1,000 | 0,767 | 0,652 | 0 | 40 % |
| Regla simple de palabras clave | 0,500 | 0,000 | 1,000 | 0,333 | 0,222 | 4 | 0 % |
| Naive Bayes | 0,500 | 0,250 | 0,667 | 0,350 | 0,317 | 3 | 0 % |
| Random Forest | 0,500 | 0,250 | 0,833 | 0,350 | 0,316 | 3 | 0 % |
| SVM | 0,500 | 0,000 | 1,000 | 0,333 | 0,222 | 4 | 0 % |
| MLP | 0,500 | 0,500 | 0,500 | 0,367 | 0,348 | 2 | 0 % |
| Árbol de decisión (datos leídos) | 0,400 | 0,250 | 0,833 | 0,550 | 0,411 | 3 | 30 % |

La red suma un acierto y sube la sensibilidad de 0,50 a 0,75: encuentra «DM2 diagnosticada en 2017», «TFG estimada 68 ml/min» y «Niega participación en ensayos clínicos», que las palabras clave no ven.

## Tres errores explicados
En las 30 notas etiquetadas el asistente no comete errores; los tres siguientes son de la prueba de robustez.

1.- **ROB-05, otro estudio.** La red encuentra «Participó en un ensayo clínico que terminó en agosto de 2026», que excluiría al paciente. Como la red no descarta por sí sola, el paciente va a revisar en vez de no candidato. Es el costo aceptado del resguardo: un error leve, a cambio de que una lectura dudosa nunca descarte.

2.- **ROB-09, HbA1c.** La nota trae dos valores: 10,8 % en septiembre y 9,1 % en noviembre. El asistente no supone cuál está vigente; el paciente va a revisar en vez de posible candidato. Tomar el más reciente exige leer la fecha de cada valor; queda como mejora.

3.- **ROB-10, diagnóstico.** «DM1 desde los 12 años» no trae la palabra «diabetes», y la red no la asocia a un diagnóstico. El criterio queda sin información en vez de no cumple; aun así, el resultado del paciente es correcto, porque el uso de bomba de insulina lo excluye.

## Criterios de aceptación
La parte 8 del notebook comprueba los seis primeros criterios. Las tablas y los tres errores explicados en este README cubren el séptimo.

- Ninguno de los diez candidatos fue descartado. Las [410 citas](salidas/resultados_por_criterio.csv) aparecen literalmente en las notas originales.
- Los datos personales de referencia quedaron fuera de las salidas y del texto que recibió la red. Los [32 avisos](salidas/avisos.csv) tienen entre 38 y 39 palabras.
- En NOTA-025 falta la HbA1c y el paciente queda por revisar. En NOTA-028 se acredita el uso de insulina y se descarta al paciente. Se comprueba también la variante «glargina 20 UI».

## Pruebas de regresión
En una prueba adicional se reemplazó «Sin insulina» o «No usa insulina» por «Insulina: no usa». La versión anterior descartó a los diez candidatos aun cuando citó la nota correctamente. Se corrigió el alcance de la negación y los diez conservaron su clasificación.

El notebook repite esa prueba y verifica cuatro casos más. Por ejemplo, «Sin hipoglicemias con insulina» confirma el uso de insulina y «HbA1c del 12 de noviembre: pendiente» deja el resultado sin información. Estas 14 variantes se excluyen de las métricas anteriores.

## Límites
- Las reglas cubren el vocabulario de las notas de desarrollo; la red cubre parte de lo demás, no todo.
- Si dos valores del mismo examen llevan a decisiones opuestas o una fecha cruza el límite, el criterio queda sin información. El paciente pasa a revisión si no hay otro motivo de descarte.
- «Suspendió la insulina» se lee como que no la usa hoy. El protocolo no fija un plazo para el uso anterior, por lo que esa lectura es una interpretación.
- La fecha de referencia está fija en el 16-12-2026, como indica el paquete.

## Resguardos de privacidad
- Este prototipo se evaluó exclusivamente con datos ficticios. Los patrones cubren la línea «Datos de contacto», el formato de nombre y edad descrito y ciertos formatos de correo, teléfono y RUT. Pueden quedar nombres en otras partes del texto.
- La red se ejecuta en el mismo entorno del notebook y recibe el texto después del ocultamiento. En Colab las notas originales ya están en servidores de Google al iniciar el proceso.
- El uso con pacientes reales requeriría validar la desidentificación y la interpretación clínica en infraestructura autorizada, con controles de acceso y revisión humana.

## Costo
$0 por nota en servicios externos. El modelo se descarga al inicio y la evaluación de las 60 notas toma pocos segundos en CPU.

## Uso de IA
Definí el alcance, elegí el enfoque de modelamiento y establecí cómo evaluar la solución. Utilicé Claude Code (Anthropic) para implementar el código, generar las diez notas de robustez y redactar la documentación. Una revisión inicial permitió corregir el reconocimiento de la insulina nombrada solo por su tipo.

Para la revisión final utilicé GPT (OpenAI) en OpenCode. Con esta herramienta se reprodujeron los resultados, se corrigió la lectura de negaciones y fechas, se amplió el ocultamiento de nombres y se incorporaron las pruebas de regresión. Las correcciones de código se realizaron mediante instrucciones a ambas herramientas.

## Archivos
- `problema3_asistente.ipynb`: el asistente y su evaluación.
- `requirements.txt`: las versiones con que se ejecutó.
- `salidas/`: resultados por criterio y por paciente, avisos, registro de avisos, datos faltantes para el equipo científico, métricas y errores.
- `prueba_robustez/`: las 10 notas propias y sus etiquetas.
- `paquete/`: el paquete de datos del desafío, sin cambios.
