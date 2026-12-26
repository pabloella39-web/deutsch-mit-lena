# Deutsch mit Lena · app Android con Claude

Lena es una tutora de alemán para tu móvil Android. Usa la API de Claude (Anthropic) con tu propia clave: no necesita una suscripción a Claude, solo un poco de saldo en la API, que pagas por uso.

## Qué hace

**Conversación**
- Chateas con Lena en alemán, escribiendo o hablando con el micrófono.
- Habla a tu nivel (desde A2), corrige tus frases y te enseña palabras nuevas muy poco a poco.
- **Modo conversación (manos libres)**: Lena habla, se abre el micrófono, contestas… Se activa en Ajustes → Voz.

**Ejercicios de gramática** (pestaña «Ejercicios»)
- Escribe el tema que quieras («el dativo», «Perfekt con sein», «verbos separables»…) o elige uno de los sugeridos para tu nivel.
- Lena prepara 5, 10 o 15 ejercicios (en lotes pequeños en paralelo, con reintentos automáticos) con la regla explicada en español y ejemplos que puedes escuchar.
- Cinco tipos: rellenar el hueco, elegir la opción correcta, ordenar palabras, transformar frases y **traducir una frase del español al alemán** (puedes pedir una tanda solo de traducciones con el selector «Tipo»).
- Corrección al momento con explicación. Si crees que tu respuesta también vale, pulsa «Creo que mi respuesta también vale» y Lena la revisa.
- Al terminar: tu puntuación, tus fallos y la opción de hacer otra ronda. Si aciertas casi todo, la siguiente es un poco más difícil; si fallas mucho, un poco más fácil.
- **Repasar tus errores**: Lena guarda los errores que te corrige en el chat. Puedes practicarlos con «Repasar mis errores recientes» o con «Practicar este error» en cada corrección.
- También puedes pedirlos en el chat: *«Kannst du mir Übungen zum Dativ geben?»* o *«hazme ejercicios de verbos modales»*.

**Consultas** (pestaña «Consultas»)
- Traduce frases del alemán al español y del español al alemán, con alternativas formales o informales cuando cambian el significado.
- Pregunta lo que quieras sobre alemán: «¿qué verbos van con *zu*?», «verbos con preposición fija», «diferencia entre *wissen* y *kennen*»… Cada respuesta trae traducción, un ejemplo y un botón para escucharlo.
- Guarda tus últimas 15 consultas en el móvil.

**Escribir** (pestaña «Escribir»)
- **Dictado**: Lena lee 3 o 5 frases a tu nivel (también más despacio) y tú las escribes. Te marca palabra por palabra qué has acertado, avisa de mayúsculas y de ä, ö, ü, ß, y tiene una pista en español si te atascas.
- **Texto corto**: eliges un tema, escribes 3 a 7 frases y Lena devuelve tu texto corregido, con cada error explicado en español. Los errores pasan a «Repasar mis errores» para practicarlos después. Tu borrador se guarda por si cierras la app.

Tu nivel, tus palabras, la conversación y tus ejercicios se guardan solo en el móvil.

---

## 1. Consigue tu clave de API de Claude (5 minutos)

1. Entra en https://platform.claude.com y crea una cuenta.
2. En **Billing**, añade saldo. Con 5 $ tienes para muchos meses de práctica (ver «Cuánto cuesta»).
3. En **API keys**, pulsa **Create key**, ponle un nombre (por ejemplo «Lena») y copia la clave. Empieza por `sk-ant-`.
4. Guárdala en un sitio seguro: es como una contraseña.

## 2. Instala la app

1. Descarga `DeutschMitLena.apk` desde la sección **Releases** de este repositorio (la versión más reciente).
2. Ábrelo en el móvil. Android te pedirá permiso para instalar apps de esa fuente; actívalo.
3. Si Play Protect avisa de que es una app desconocida, elige **Instalar de todos modos**.
4. Abre **Lena**, pega tu clave y pulsa **Guardar y probar**.
5. Si no oyes a Lena, entra en **Ajustes → Voz → Instalar la voz alemana**.

Si ya tenías instalada una versión anterior, la nueva se instala encima y **conserva tu progreso**. Solo tendrás que pegar la clave de Claude la primera vez.

## Cuánto cuesta

La app usa **Claude Haiku 5.5**, el modelo más rápido y económico: 0,10 $ por millón de tokens de entrada y 0,50 $ por millón de salida.

| Uso | Coste aproximado |
|---|---|
| Un mensaje en el chat | 0,0003 $ |
| Una ronda de 10 ejercicios | 0,001 $ |
| 1.000 mensajes + 100 rondas de ejercicios | unos 0,40 $ |

Puedes ver tu gasto en platform.claude.com → Usage, y poner un límite mensual en Billing. La API funciona aunque no tengas suscripción a Claude.

## Mantenimiento

- **Si Anthropic retira el modelo**: Lena pregunta sola a la API cuál es el modelo Haiku más nuevo y lo empieza a usar. También puedes escribir otro modelo en **Ajustes → Modelo**.
- **Actualizaciones**: cada cambio que se sube a este repositorio genera un APK nuevo en **Releases**. Lleva una firma fija (`app/lena-release.keystore`), así que se instala encima sin perder el progreso. No borres ese archivo.
- **No desinstales la app** si quieres conservar tu progreso: se guarda solo en el móvil.
- **Tu clave** se guarda solo en el móvil y únicamente se envía a `api.anthropic.com`. Si crees que alguien la tiene, bórrala en la consola y crea otra.

## Estructura del proyecto

- `app/src/main/assets/index.html`: la app (interfaz, conversación, ejercicios, nivel y conexión con Claude)
- `app/src/main/java/com/lenadeutsch/app/MainActivity.java`: puente con Android (voz, micrófono, guardado y conexión segura)
- `.github/workflows/apk.yml`: fabricación automática del APK en GitHub
- Con Android Studio: **Open** → esta carpeta → **Build → Build APK(s)**.

## Sección "De clase" (v13)
En **Ejercicios** hay un bloque «De clase» con 16 temas de tus apuntes: preposiciones con acusativo, dativo y genitivo, verbos con preposición, wo(r)-/da(r)-, zu-Infinitiv, um…zu/damit, estado civil, carta de amor y vocabulario (alemán→español y español→alemán). Pulsa un tema y Lena genera ejercicios nuevos cada vez.

## Pestaña «Hoy» (v18)
- **Repaso de palabras**: tarjetas con repaso espaciado (las que fallas vuelven mañana, las que sabes cada vez más tarde). Los sustantivos se colorean por género: der azul, die rojo, das verde. Con frases de ejemplo y audio.
- **Palabras de clase**: botón para añadir a tu repaso las 149 palabras y verbos de tus apuntes (máximo 8 nuevas al día).
- **Sesión diaria**: repaso de palabras + 6 ejercicios que mezclan tus temas de clase y traducciones.
- **Error que se repite**: si cometes 3 veces el mismo tipo de error, aparece un botón para practicar solo eso.
- **Aviso diario**: notificación a la hora que elijas (19:00 por defecto). No avisa si ya has practicado ese día. En Android 13 o superior la app pide permiso para notificaciones.

## Ruta y herramientas semanales (v19)
- **Ruta de A2 a B1**: 30 temas en orden. Un tema se da por dominado con un 70 % de aciertos o más.
- **Lo que dimos en clase**: escribes qué habéis visto y la app crea tarjetas y 8 ejercicios de eso.
- **Hoy solo tengo 5 minutos**: 5 tarjetas y 2 ejercicios rápidos.
- **Tu semana**: días practicados, palabras repasadas, ejercicios, aciertos y el error que más se repite.

## Repaso total y vocabulario que sube de nivel (v21)
- **Repaso total**: 10 ejercicios al azar con TODO lo de clase (todos los temas, las frases de tus hojas, tus palabras y lo que cuentes en «Lo que dimos en clase»). Cada tanda mezcla áreas distintas y no repite frases recientes. También está como «Todo mezclado al azar» en Ejercicios. La sesión diaria y los 5 minutos usan la misma mezcla.
- **Vocabulario que avanza**: las tarjetas pasan de reconocer (alemán→español) a producir (español→alemán) y, en las más aprendidas, a escribir la palabra. Cuando te quedan pocas palabras sin ver, la app añade 10 nuevas de un nivel algo más alto, con temas que rotan.
- **Ejercicios que suben**: si aciertas un tema por encima del 85 %, la siguiente vez es algo más difícil; si fallas mucho, más fácil. Tu nivel sube poco a poco con tus aciertos.

## Clase del 13 de noviembre (v22)
Añadidos: gern/mögen/gefallen/schmecken, preposición + artículo (Akk o Dat), TeKaMoLo, wenn/ob y da(r)- + ob/dass, la lista ampliada de verbos con dativo, 34 palabras nuevas y 52 frases de tus hojas. Todo entra en el Repaso total.


## v24 – Fotos de apuntes
En la pestaña «Hoy», en «Lo que dimos en clase», pulsa «📷 Subir fotos de los apuntes» (hasta 20 de una vez; en la galería marca varias a la vez). Claude lee las páginas y añade a tu app los temas, las tarjetas de vocabulario y las frases, que entran en el repaso aleatorio. Muestra lo añadido y puedes hacer ejercicios de eso al momento. Las fotos solo se envían a Claude con tu clave; no se guardan.

## v26 – Pestaña «Libro» (Schritte international)
Nueva pestaña «Libro»: eliges el PDF del libro en tu tablet (queda guardado solo en la app, no va dentro de la APK ni se sube a ningún sitio). Pasas las páginas, pulsas «Detectar ejercicios» y Claude (modelo Sonnet) pone sobre la propia página huecos para escribir, botones para marcar opciones y casillas para números o letras. Contestas encima y pulsas «Corregir»: ✓ verde, ✕ rojo y la solución escrita bajo el hueco, con una explicación corta. Las respuestas se guardan por página. Usa tu clave de Claude (una página cuesta unos céntimos). El libro no trae soluciones: Claude resuelve cada ejercicio y, en los de audio, si no está seguro no corrige.

## v27 – Varios libros y pantalla completa
- En «Libro» puedes añadir varios PDF («＋ Añadir libro») y cambiar de uno a otro con los botones de arriba. Si ya tenías el libro de la v26, aparece como el primero.
- Cada libro guarda aparte los ejercicios detectados y tus respuestas y correcciones de cada página, así que no hay que repetir nada al volver. Se conservan al cerrar la app.
- «⛶ Pantalla completa» muestra el libro ocupando toda la pantalla (sin barras del sistema), con una barra pequeña para pasar de página, hacer zoom, detectar y corregir. El botón Atrás del móvil sale de la pantalla completa.
- «Quitar este libro de la app» borra el PDF y las respuestas de ese libro (pide confirmación).

## v28 – Correcciones más justas
- Traducir y transformar: si tu frase no coincide con la lista de respuestas, la app la revisa sola con Claude (sin pulsar nada) y la da por buena si está bien escrita y significa lo mismo, aunque use otra estructura (por ejemplo «um … zu gehen» en vez de «für den Supermarkt»).
- La revisión juzga en dos pasos (gramática y significado) y no puede decir «es correcta» y a la vez marcarla mal.
- Al crear ejercicios de traducir, se pide a Claude que incluya hasta 4 traducciones correctas distintas.

## v30 – Pronombres con preposición
- «Ich warte auf den Bus» → «Ich warte darauf» es la respuesta correcta (da(r)- para cosas; «auf ihn» solo para personas). La app lo daba por malo; ahora la regla va incluida al crear, verificar y revisar los ejercicios.
- La segunda revisión (cuando tu frase no coincide con la lista) usa un modelo más fuerte (Sonnet) para equivocarse menos.

## v31 – Subir de nivel más justo y ejercicios que van subiendo
- Puntos: serie de ejercicios con 85 % o más +1,5; con 50–85 % +0,6; por debajo −0,2. Tarjeta bien repasada +0,08 (máx. 1 punto al día); ejercicio correcto del libro +0,04 (máx. 1 por corrección). El chat y las palabras dominadas siguen igual.
- En «Tu nivel» ves cuántos puntos te faltan para el siguiente nivel y cómo se suman.
- Cada serie va de más fácil a más difícil (el último tercio da un paso más). Si ya estás en la mitad alta de tu nivel, ese último tercio es de nivel siguiente. Si has acertado mucho en las últimas series, la dificultad base sube también.

## v32 – Huecos ambiguos
- «Ich wohne seit einem Jahr bei ___ Großmutter» admite der, meiner, seiner… La app solo aceptaba una. Ahora, si fallas un hueco, Claude lo revisa solo y lo da por bueno si tu frase es correcta.
- Al crear ejercicios se exige que un hueco ante un sustantivo solo tenga una respuesta posible, o que estén listadas todas las válidas.

## v33 – Soluciones erróneas y ejercicios mal planteados
- Los ejercicios se verifican con Sonnet: resuelve cada uno antes de compararlo con la solución, y se descarta el que no coincide o pide algo imposible (por ejemplo un caso que no aparece en las frases).
- Regla nueva de oraciones de relativo: el pronombre toma el género del sustantivo y el caso de su función dentro de la oración de relativo; el verbo va al final.
- Si fallas y Claude detecta que la solución que mostraba la app era incorrecta, la sustituye por la correcta. Si el ejercicio estaba mal planteado, no cuenta (ni suma ni resta).

## v34 – Leer y Verbos
- **Leer**: la IA (Sonnet) escribe un texto un escalón por encima de tu nivel con 9 preguntas: test, verdadero/falso, hueco de verbo, preguntas abiertas y una redacción. Las abiertas se corrigen con IA; el resto, en local. Vocabulario del texto guardable en el repaso.
- **Verbos**: tablas de verbos fuertes y mixtos (137) con huecos: infinitivo, Präteritum, Partizip II, haben/sein, presente y español; también «Perfekt completo» y «del español al alemán». Sin gastar saldo; recuerda tus fallos.
- Barra de pestañas desplazable. Contenido de clase nuevo (Perfekt, Präteritum vs. Perfekt, vocabulario de literatura).

## v35 – Voz más natural
- Al arrancar, la app elige sola la mejor voz alemana instalada (prefiere las de red y de mayor calidad).
- Ajustes › Voz: selector «Voz alemana» para probar otras.

## v36 – Libro "Begegnungen B1+"
- Pestaña Libro: guía del libro (capítulos con salto a Teil A–D, explicaciones gramaticales en español con páginas y botón "Practicar", "Explícame la página").
- Ejercicios: bloque "Del libro Begegnungen B1+" (33 temas) que también entra en el repaso mezclado.
- Leer: fuente "Del libro" (28 textos o una página cualquiera); la app lee la página del PDF del usuario con visión y crea 9 preguntas.
- ~410 palabras del libro añadidas a las palabras de clase.
- El PDF del libro NO está en el repositorio (copyright): se carga desde Libro → ＋ Añadir libro.

## v37 – Modo voz
- Botón "🎙 Modo voz" en la barra del tema (conversación): pantalla completa, reconocimiento dentro de la app (sin ventana de Google), Lena responde hablando, dice la corrección ("Besser: …") y vuelve a escuchar sola.
- Opciones: leer correcciones en voz, ocultar el texto de Lena, ver traducción. Toca el círculo para hablar, parar o saltar.
- Nuevo permiso de micrófono (RECORD_AUDIO).
