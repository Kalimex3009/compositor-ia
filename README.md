# Compositor IA

Sintetizador gratuito que compone canciones con armonías, en el navegador. Sin instalar nada, sin registro y sin costo.

**Pruébala aquí:** https://kalimex3009.github.io/compositor-ia/

## Qué hace

- **Tres estilos:** occidental (acordes y melodía), budista/meditativo con **ragas** de la tradición clásica de la India, o **clásico** con obras de concierto en arreglos breves.
- **Compone** canciones de 20 compases con estructura de Estrofa, Coro, Estrofa, Coro y Final.
- **Modo raga:** Alap, Tema, Variación y Serenidad, con bordón tipo tanpura, sitar, bansuri, tabla y cuenco tibetano.
- **Armonías:** segunda voz una tercera diatónica por debajo, más una tercera por encima en los coros.
- **Capas:** pad de acordes, bajo, melodía y batería sintetizada.
- **Escalas y ragas:** elige mayor, menor, dórica o lidia, u ocho ragas (Bhairav, Yaman, Bhairavi, Kafi, Miyan ki Todi, Malkauns, Bhoopali, Darbari Kanada), o deja que la app escoja. La tonalidad es aleatoria.
- **Instrumentos:** dieciséis timbres para la melodía (suave, flauta, retro, brillante, piano, campanas, cuerdas, órgano, guitarra, marimba, bajo sintético, coros, sitar, bansuri, cuenco tibetano y tanpura).
- **Controles:** tempo, creatividad de la melodía, volumen, reverb, eco, **calidez** del timbre, escala u obra al componer, y encendido de armonías y batería.
- **Mezclador de pistas:** cada pista se puede silenciar, aislar, repetir en bucle y ajustar de volumen por separado.
- **Bucle y metrónomo:** botón de bucle para repetir la pieza sin parar y clic por pulso para estudiar.
- **Sonido cálido y mateizado:** un filtro paso bajo y un estante de agudos en el master recortan el filo brillante, y cada instrumento tiene su propio corte de frecuencias altas.
- **Tabla al frente:** en el modo raga la percusión lleva el pulso con presencia clara sobre el bordón y la melodía.
- **Guarda tus canciones** favoritas en el navegador, con reproducción en bucle, renombrar y borrar.
- **Exporta e importa** tu lista como archivo JSON.
- **Guarda la canción como archivo de audio** en `.wav` o `.mp3`, sin esperar a que suene: se renderiza completa, con la mezcla y la calidez que tengas puestas.
- **Graba** la reproducción en vivo y descárgala en `.webm`, útil si quieres capturar lo que suena en ese momento.

## Carátula

La portada es una ilustración de Buda Sakyamuni como asceta, con las palmas abiertas en gesto de bienvenida, acompañada de un mensaje de compasión del Dhammapada (versículo 5).

## Modo clásico

Además de componer, la app interpreta cuatro obras de dominio público en arreglos breves para el sintetizador: **Para Elisa** y **Oda a la alegría** de Beethoven, el **Minueto en Sol** de Bach y el **Canon en Re** de Pachelbel. Se eligen en el campo «Obra» al escoger el estilo Clásico.

Cada obra viene partida en pistas separadas: melodía, armonía, bajo y, en el caso del canon, cuerdas sostenidas. El arreglo respeta la melodía y la armonía de cada pieza, pero la instrumentación y el tempo son adaptaciones pensadas para el sintetizador, no una transcripción de concierto.

## Pistas, bucle y metrónomo

El panel «Pistas» muestra las pistas de la pieza en curso, cada una con su instrumento y cuatro controles:

- **M:** silencia esa pista.
- **S:** la aísla, dejando sonar solo las pistas aisladas.
- **↻:** repite el primer compás de esa pista, útil para quedarse con un ostinato.
- **Volumen:** deslizador propio de cada pista, con su valor a la vista.

En el transporte, **↻ Bucle** repite la pieza entera sin parar. El interruptor **Metrónomo** del panel de pistas agrega un clic por pulso, con acento en el primero de cada compás, para practicar o comprobar el tempo.

## Control de calidez

El deslizador **Calidez**, en el panel "Sonido y armonía", ajusta qué tan mate suena todo el conjunto. Va de 0 a 100 y arranca en 65.

- **Arriba (hacia 100):** el paso bajo baja hasta unos 3 400 Hz y el estante de agudos recorta hasta −6 dB, así que el sonido queda más oscuro, redondo y apagado, ideal para escucha nocturna o meditación.
- **Abajo (hacia 0):** el paso bajo sube a 9 000 Hz y el estante queda plano, devolviendo aire, detalle y presencia a los platillos y a las cuerdas.

El cambio se aplica en tiempo real sobre el master, sin cortar la reproducción, con una transición suave de 60 milisegundos para que no se escuchen saltos.

## Descargar la canción como audio

Hay dos botones de descarga, y los dos renderizan la pieza completa en un contexto de audio fuera de línea: no hace falta escucharla ni grabar en tiempo real.

- **⬇ WAV:** guarda un archivo `.wav` de 16 bits a 44.1 kHz en estéreo, sin pérdida. Sale en unos segundos y pesa entre 8 y 12 MB según el largo de la pieza.
- **⬇ MP3:** guarda un `.mp3` de 192 kbps en estéreo, mucho más ligero (alrededor de 1.5 MB por minuto). La codificación tarda unos veinte segundos, y el botón va mostrando el avance para que sepas que sigue trabajando.

Ambos respetan el volumen, la calidez y los efectos que tengas puestos en ese momento, y el nombre incluye la marca de tiempo para que no se repita. El botón **● Grabar**, en cambio, captura la reproducción en vivo y entrega un `.webm` más ligero, útil para compartir rápido.

La codificación MP3 usa lamejs 1.2.1 ([github.com/zhuker/lamejs](https://github.com/zhuker/lamejs)), incluido dentro del propio archivo HTML con licencia LGPL-3.0, para que la app siga funcionando sin conexión y sin dependencias externas.

## Cómo funciona la composición

Es composición generativa por reglas: elige tonalidad y escala, arma progresiones con funciones armónicas coherentes (por ejemplo V → I), y escribe melodías que caen en notas del acorde en los tiempos fuertes y se mueven por grados conjuntos en los débiles. En el modo raga no hay acordes: un bordón sostiene Sa y Pa, la melodía se mueve por grados con reposo en esas notas y adornos rápidos tipo meend, y la percusión imita bols de tabla. Las frases del modo raga se construyen sobre un motivo breve que se repite y se transforma a lo largo de la pieza, con apoyos tipo kan, deslizamientos tipo meend, pasajes rápidos tipo taan en la sección de variación, cambios de registro y resolución final en Sa o Pa. Usa azar controlado, no una red neuronal, así que funciona sin conexión y gratis.

## Uso local

Abre `index.html` con doble clic en Chrome, Edge o Firefox. También funciona desde el celular.

## Tecnología

Web Audio API pura, sin dependencias externas ni paso de compilación. Un solo archivo HTML con CSS y JavaScript; el codificador MP3 va incluido dentro del mismo archivo.
