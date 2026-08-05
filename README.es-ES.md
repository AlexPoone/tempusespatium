

## *Aprende cualquier tema en cualquier idioma (sin perder la paz interior)*

> [!IMPORTANT]
> Este repositorio está siendo renovado. Existe una desordenada [**lista de tareas pendientes**](TODO.md).

Tempus E Spatium (pronunciado _TEM-poo-se-SPA-ti-oom_) es _latín para espacio y tiempo_. Es una aplicación de entretenimiento educativo para adultos que aprenden **aprovechando la Web Semántica**.

Los modelos de IA como los LLM son totalmente **ineficaces** para generar bancos de preguntas en comparación con el uso de la Web Semántica, especialmente para temas que requieren conocimientos altamente específicos, así como aquellos que implican un formato específico (por ejemplo, del tipo 'Only Connect'), y también aquellos que contienen trucos y pistas falsas.

[README](https://github.com/SoftFeta/tempusespatium/raw/master/README.pptx)

```sparql
#defaultView:Timeline
SELECT DISTINCT ?eventLabel ?date ?dateLabel ?coord ?img
WHERE
{
  { ?event wdt:P31* wd:Q178561. } UNION
  { ?event wdt:P31* wd:Q81672. }
  
  ?event wdt:P585* ?date .
  ?event wdt:P18+ ?img.
  OPTIONAL { ?event wdt:P625 ?coord }

FILTER(YEAR(?date) > 1900).

SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
   FILTER(EXISTS {
   ?event rdfs:label ?lang_label.
   FILTER(LANG(?lang_label) = "en")
 })
}
ORDER BY DESC(?dateLabel)
```

```sparql
#defaultView:Graph
SELECT DISTINCT ?country ?countryLabel ?country_EN ?country_DE ?country_FR ?capital ?capitalLabel ?flagLabel ?armsLabel ?imgLabel
WHERE
{
  ?country wdt:P31 wd:Q3624078 .
  #not a former country
  FILTER NOT EXISTS {?country wdt:P31 wd:Q3024240}
  #and no an ancient civilisation (needed to exclude ancient Egypt)
  FILTER NOT EXISTS {?country wdt:P31 wd:Q28171280}
   ?country wdt:P36 ?capital.
     ?country wdt:P41 ?flag.
   ?country wdt:P94 ?arms.
   ?capital wdt:P18 ?img.

     SERVICE wikibase:label { bd:serviceParam wikibase:language "en".
     }
     SERVICE wikibase:label { bd:serviceParam wikibase:language "en".
            ?country rdfs:label ?country_EN.
     } hint:Prior hint:runLast false.
     SERVICE wikibase:label { bd:serviceParam wikibase:language "de".
            ?country rdfs:label ?country_DE.
     } hint:Prior hint:runLast false.
     SERVICE wikibase:label { bd:serviceParam wikibase:language "fr".
            ?country rdfs:label ?country_FR.
     } hint:Prior hint:runLast false.}
ORDER BY ?countryLabel 
```

```sparql
#defaultView:Table
SELECT DISTINCT ?country ?countryLabel ?country_EN ?country_FR ?anthemLabel ?anthem_FR ?audioLabel
WHERE
{
  ?country wdt:P31 wd:Q3624078 .
  #not a former country
  FILTER NOT EXISTS {?country wdt:P31 wd:Q3024240}
  #and no an ancient civilisation (needed to exclude ancient Egypt)
  FILTER NOT EXISTS {?country wdt:P31 wd:Q28171280}
   ?country wdt:P85 ?anthem.
   ?anthem wdt:P51 ?audio.

     SERVICE wikibase:label { bd:serviceParam wikibase:language "en".
     }
     SERVICE wikibase:label { bd:serviceParam wikibase:language "en".
            ?country rdfs:label ?country_EN.
     } hint:Prior hint:runLast false.
     SERVICE wikibase:label { bd:serviceParam wikibase:language "fr".
            ?country rdfs:label ?country_FR.
     } hint:Prior hint:runLast false.
     SERVICE wikibase:label { bd:serviceParam wikibase:language "fr".
            ?anthem rdfs:label ?anthem_FR.
     } hint:Prior hint:runLast false.
}
ORDER BY ?countryLabel
```

<!--
# Esfinges Desbocadas
Fuente Papyrus
Espectros/Dunas de arena de las Esfinges

Hola profesor, ¿podría comentar sobre mi idea de proyecto? Es un juego de mesa educativo y laberíntico para adultos y jóvenes adultos. Llamémoslo 'Esfinges Desbocadas'. La idea principal es extraer datos de Wikipedia y realizar un análisis mínimo para generar preguntas de nivel adulto sobre diversos campos.

Un aventurero/arqueólogo a lomos de un camello se perdió en el Valle de los Muertos en Egipto, que es laberíntico con muchos caminos divergentes. Con cinco HP (cuatro extremidades y el cuerpo principal), el aventurero debe huir de las dunas de arena (colinas del desierto). El camello puede caminar una casilla o trotar a través de dos. De este modo, el usuario tiene una ligera libertad para elegir el tema que le guste, pero no conoce la pregunta real. Una esfinge aparece y bloquea el camino. Al igual que en las leyendas, la esfinge pide al jugador que responda preguntas para dejarlo pasar. Una vez revelada la pregunta, no se puede cancelar. Si el jugador responde incorrectamente, la esfinge se comerá una extremidad y perderá un punto de vida.

Al principio, los jugadores eligen tres temas que están disponibles como WikiProyectos. El raspador descargará artículos relevantes analizados mediante XPath. Esto significa que cada pregunta se genera sobre la marcha. Los títulos tendrán tres colores, cada uno representando uno de los tres temas. El orden se aleatorizará.
Los tipos de pregunta incluyen:
1. Completar la frase. Cada pregunta de este tipo se genera a partir de un párrafo. Aprovechan el hecho de que las palabras enlazadas son más importantes que las que no lo están. Aparecen en dos formas. En la primera, se darán algunas letras, o de lo contrario sería demasiado difícil adivinar: digamos que la palabra es 'palimpsesto', p________t. En la segunda, se proporcionará un anagrama en su lugar.
2. Ubicación en el mapa. El objetivo podría ser un evento histórico, el lugar de nacimiento de una celebridad o un sitio patrimonial. Por ejemplo, ¿dónde tuvo lugar la Batalla de Hastings? (Usaré WebKit para manejar las cosas de la API de Google Maps y JavaScript)

Las casillas de puente son más desafiantes, ya que el aventurero debe enfrentar al dios cocodrilo Sobek, quien está enfadado con los protagonistas por saquear artefactos.

Para introducir más azar (RNG), los cenizos (25%) y los puentes que se rompen (50%) tienen la posibilidad de perder instantáneamente una vida y no tienen preguntas. Pueden aparecer de forma adyacente y, por lo tanto, son inevitables. El aventurero debe elegir el camino más seguro. En algunas casillas, el aventurero puede recoger anjós para reducir la probabilidad de caer en cenizos o puentes que se rompen, escarabeos para saltarse una pregunta y arbustos secos para hacer que el camello corra tres casillas. El anjós, el escarabeo y los arbustos secos se consumirán (se romperán, desaparecerán o se digerirán) tras su uso.

Me pregunto si puedo añadir más tipos de preguntas al juego. Quizás algo divertido como 'dibuje el límite entre Inglaterra y Escocia' (el problema es que estas no son preguntas generales, sino de geografía) y 'reorganicé los símbolos para formar las IPA de una palabra inglesa difícil' (dada una base de datos de frecuencia de uso).

Planeo implementarlo usando Python y SDL. ¿Hay algo que deba tener en cuenta, como atajos o trampas? ¡Gracias!
-->
