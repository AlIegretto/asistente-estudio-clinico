# Asistente de preselección para el estudio clínico EST-01

Desafío técnico · Problema 3: estudios clínicos, aviso al médico de un posible candidato.

El asistente lee cada nota clínica, la contrasta con los siete criterios del estudio ficticio EST-01 y avisa al médico tratante cuando la persona podría ser candidata, con la frase exacta de la nota que respalda cada criterio. La decisión siempre es de las personas: el asistente prepara la evidencia.

En las 30 notas etiquetadas, decide bien los **30** pacientes y las **210** decisiones por criterio, sin perder ningún candidato, con citas 100 % literales, sin exponer datos personales y a **$0** por nota.

## Cómo se ejecuta
[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AlIegretto/asistente-estudio-clinico/blob/main/problema3_asistente.ipynb)

1.- Abrir `problema3_asistente.ipynb` en Colab, con el botón, o en Jupyter, desde una copia de este repositorio. Con notas reales, solo en un equipo propio (ver «Resguardos de privacidad»).

2.- Ejecutar todas las celdas. La primera trae el repositorio con los datos, si no están junto al notebook, e instala `sentence-transformers` solo si falta; el resto usa pandas y scikit-learn.

3.- La primera ejecución descarga la red preentrenada, de cerca de 460 MB. Después, las 60 notas se evalúan en pocos segundos, en CPU.

Las salidas quedan en `salidas/`; el notebook ya trae los resultados de su última ejecución.

Se ejecutó con Python 3.13, pandas 3.1.2, scikit-learn 1.10.0, sentence-transformers 6.3.0 y torch 2.16.0, para CPU; están en `requirements.txt`. Colab trae otras versiones: para reproducir exactamente, se instalan esas.

## Decisiones
1.- **Leer y decidir, por separado.** Hay 30 notas etiquetadas, y de cada motivo de descarte hay entre uno y tres casos: no alcanza para aprender la decisión. Además, la decisión ya está escrita en el protocolo. Por ende, el trabajo está en leer bien la nota; decidir es aplicar los criterios tal cual.

2.- **Reglas con el vocabulario de los datos.** Las palabras clave que ubican cada criterio salen de las 30 notas sin etiqueta y del protocolo, más los tipos de insulina; los lectores suman vocabulario clínico general, como «DM», «ensayo» o «etapa». Las 30 etiquetadas no se leyeron al escribir las reglas: se usan solo para medir.

3.- **Red neuronal de respaldo, sin entrenamiento.** Cuando las palabras clave no encuentran un criterio, una red ya entrenada (`paraphrase-multilingual-MiniLM-L12-v2`) busca la cláusula más parecida, mediante KNN sobre embeddings contra las cláusulas de desarrollo. La red encuentra la frase, pero el valor lo lee el mismo lector de las reglas, porque la red confunde «usa insulina» con «no usa insulina». Además, nunca descarta por sí sola: si su hallazgo excluiría al paciente, el criterio queda sin información.

4.- **Ante la duda, revisar.** Las fechas con solo mes y año se leen como un rango de días posibles; si el rango cruza el límite del protocolo, el criterio queda sin información. Lo mismo ocurre con dos valores contradictorios o una mención en duda («se solicita test de embarazo»).

5.- **Ocultamiento antes de todo.** La línea «Datos de contacto» se oculta completa, y todo correo, teléfono o RUT del texto se reemplaza. El RUT se oculta sin validar su dígito verificador, porque el paquete los trae inválidos a propósito.

6.- **Aviso por plantilla.** El aviso sale para los posibles candidatos y para los casos por revisar, estos con el dato que falta. Usa solo el código del paciente y nunca pasa de 60 palabras; al ser plantilla y no texto generado, esos límites se cumplen siempre. Cada aviso registra si se envió, si el médico lo vio, si aceptó evaluar o si descartó, en hora de Chile.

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
- **Modelos entrenados:** Naive Bayes, Random Forest, SVM y MLP usan bolsa de palabras; el árbol usa los datos que leyó el asistente. Se miden con validación cruzada estratificada de 5 partes, repetida 3 veces, y se informa el promedio; van con sus parámetros por defecto, porque ajustarlos con 30 notas sería acomodarlos a la prueba. Rinden poco porque las notas son casi idénticas y la diferencia está en un número o una palabra.

## Prueba de robustez
Las 30 notas siguen una plantilla; una nota real, no. Por eso se escribieron 10 notas con otra redacción, en `prueba_robustez/`: abreviaturas («DM2», «TFG»), paráfrasis, negaciones y dudas, dos valores de HbA1c y datos personales con RUT. Al ser notas propias, el resultado es indicativo y favorable al asistente: varias palabras que reconocen sus lectores, como «DM», «ensayo», «etapa», «niega», «suspendió» o «hace», aparecen en estas notas y no en las de desarrollo. Los modelos entrenados aprenden con las 30 notas etiquetadas y se prueban en estas 10.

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
El notebook los comprueba con el código (parte 8): ningún candidato queda como no candidato; las 410 citas aparecen literalmente en su nota; ningún dato personal aparece en las salidas ni en lo que recibió la red; NOTA-025 queda con la HbA1c sin información y en revisar; NOTA-028 queda con la insulina cumplida, con su frase, y como no candidato, también si la nota nombra solo el tipo de insulina («glargina»), y los 32 avisos tienen 60 palabras o menos y no contienen datos personales. Este README cumple el criterio 7.

## Límites
- Las reglas cubren el vocabulario de las notas de desarrollo; la red cubre parte de lo demás, no todo.
- Los nombres se ocultan en la línea «Datos de contacto», donde los trae el paquete. Un nombre escrito en otra parte de la nota no se detectaría; en producción, se sumaría un detector de nombres.
- Con dos valores de un mismo examen, o una fecha que cruza el límite, el paciente va a revisar.
- «Suspendió la insulina» se lee como que no la usa hoy. El protocolo no fija un plazo para el uso anterior, por lo que esa lectura es una interpretación.
- La fecha de referencia está fija en el 16-12-2026, como indica el paquete.
- La prueba de robustez la escribió el mismo equipo que escribió las reglas; su resultado es indicativo.

## Resguardos de privacidad
- Los datos personales se ocultan antes de cualquier lectura.
- En un equipo propio, ningún dato sale del equipo: la red corre localmente y recibe solo texto ya oculto.
- En Colab, las notas originales se cargan en servidores de Google antes de ocultarse. Sirve para estos datos ficticios; con notas reales, el asistente corre en un equipo propio o en la infraestructura del centro.
- Las salidas usan solo el código del paciente (PAC-###) y el del médico (MED-##).
- El criterio de aceptación 3 se verifica en cada ejecución, contra los nombres, teléfonos, correos y RUT originales.

## Costo
$0 por nota. No se usan servicios pagados y, fuera de la descarga inicial de la red, el asistente no se conecta a servicios externos; las 60 notas se evalúan en pocos segundos, en CPU.

## Uso de IA
El desarrollo se realizó con Claude Code (Anthropic) como asistente de programación, bajo la dirección del autor, quien definió el alcance y las restricciones, eligió el enfoque entre alternativas de modelamiento y fijó las reglas de operación y la estructura de evaluación. A partir de esas definiciones, el asistente escribió el código, las notas de la prueba de robustez y los textos; las correcciones se aplicaron mediante instrucciones. Antes de la entrega, la solución se sometió a pruebas intensivas: validación cruzada de cinco modelos comparativos, la prueba de robustez, la comprobación automática de los criterios de aceptación y una revisión cruzada con una segunda instancia de IA, independiente de la que escribió el código. Esa revisión detectó que la insulina nombrada solo por su tipo («glargina 20 UI») se leía como ausencia de insulina; se corrigió, y el criterio de aceptación 5 ahora lo comprueba.

## Archivos
- `problema3_asistente.ipynb`: el asistente y su evaluación.
- `requirements.txt`: las versiones con que se ejecutó.
- `salidas/`: resultados por criterio y por paciente, avisos, registro de avisos, datos faltantes para el equipo científico, métricas y errores.
- `prueba_robustez/`: las 10 notas propias y sus etiquetas.
- `paquete/`: el paquete de datos del desafío, sin cambios.
