# Compositor IA

Sintetizador gratuito que compone canciones con armonías, en el navegador. Sin instalar nada, sin registro y sin costo.

**Pruébala aquí:** https://kalimex3009.github.io/compositor-ia/

## Qué hace

- **Dos estilos:** occidental (acordes y melodía) o budista/meditativo con **ragas** de la tradición clásica de la India.
- **Compone** canciones de 20 compases con estructura de Estrofa, Coro, Estrofa, Coro y Final.
- **Modo raga:** Alap, Tema, Variación y Serenidad, con bordón tipo tanpura, sitar, bansuri, tabla y cuenco tibetano.
- **Armonías:** segunda voz una tercera diatónica por debajo, más una tercera por encima en los coros.
- **Capas:** pad de acordes, bajo, melodía y batería sintetizada.
- **Escalas y ragas:** elige mayor, menor, dórica o lidia, u ocho ragas (Bhairav, Yaman, Bhairavi, Kafi, Miyan ki Todi, Malkauns, Bhoopali, Darbari Kanada), o deja que la app escoja. La tonalidad es aleatoria.
- **Instrumentos:** dieciséis timbres para la melodía (suave, flauta, retro, brillante, piano, campanas, cuerdas, órgano, guitarra, marimba, bajo sintético, coros, sitar, bansuri, cuenco tibetano y tanpura).
- **Controles:** tempo, creatividad de la melodía, volumen, reverb, eco, **calidez** del timbre, escala al componer y encendido de armonías y batería.
- **Sonido cálido y mateizado:** un filtro paso bajo y un estante de agudos en el master recortan el filo brillante, y cada instrumento tiene su propio corte de frecuencias altas.
- **Tabla al frente:** en el modo raga la percusión lleva el pulso con presencia clara sobre el bordón y la melodía.
- **Guarda tus canciones** favoritas en el navegador, con reproducción en bucle, renombrar y borrar.
- **Exporta e importa** tu lista como archivo JSON.
- **Guarda la canción como archivo de audio** en `.wav`, sin esperar a que suene: se renderiza completa en unos segundos, con la mezcla y la calidez que tengas puestas.
- **Graba** la reproducción en vivo y descárgala en `.webm`, útil si quieres capturar lo que suena en ese momento.

## Carátula

La portada es una ilustración de Buda Sakyamuni como asceta, con las palmas abiertas en gesto de bienvenida, acompañada de un mensaje de compasión del Dhammapada (versículo 5).

## Control de calidez

El deslizador **Calidez**, en el panel "Sonido y armonía", ajusta qué tan mate suena todo el conjunto. Va de 0 a 100 y arranca en 65.

- **Arriba (hacia 100):** el paso bajo baja hasta unos 3 400 Hz y el estante de agudos recorta hasta −6 dB, así que el sonido queda más oscuro, redondo y apagado, ideal para escucha nocturna o meditación.
- **Abajo (hacia 0):** el paso bajo sube a 9 000 Hz y el estante queda plano, devolviendo aire, detalle y presencia a los platillos y a las cuerdas.

El cambio se aplica en tiempo real sobre el master, sin cortar la reproducción, con una transición suave de 60 milisegundos para que no se escuchen saltos.

## Descargar la canción como audio

El botón **⬇ Descargar audio** guarda la canción que está cargada como un archivo `.wav` de 16 bits a 44.1 kHz, en estéreo, con una duración igual a la pieza más la cola de la reverb. No hace falta escucharla ni grabar en tiempo real: el navegador renderiza la mezcla completa en un contexto de audio fuera de línea y la descarga al terminar, en unos segundos.

El archivo respeta el volumen, la calidez y los efectos que tengas puestos en ese momento, y el nombre incluye la marca de tiempo para que no se repita. Según el largo de la pieza ocupa entre 8 y 12 MB. El botón **● Grabar**, en cambio, captura la reproducción en vivo y entrega un `.webm` más ligero, útil para compartir rápido.

## Cómo funciona la composición

Es composición generativa por reglas: elige tonalidad y escala, arma progresiones con funciones armónicas coherentes (por ejemplo V → I), y escribe melodías que caen en notas del acorde en los tiempos fuertes y se mueven por grados conjuntos en los débiles. En el modo raga no hay acordes: un bordón sostiene Sa y Pa, la melodía se mueve por grados con reposo en esas notas y adornos rápidos tipo meend, y la percusión imita bols de tabla. Las frases del modo raga se construyen sobre un motivo breve que se repite y se transforma a lo largo de la pieza, con apoyos tipo kan, deslizamientos tipo meend, pasajes rápidos tipo taan en la sección de variación, cambios de registro y resolución final en Sa o Pa. Usa azar controlado, no una red neuronal, así que funciona sin conexión y gratis.

## Uso local

Abre `index.html` con doble clic en Chrome, Edge o Firefox. También funciona desde el celular.

## Tecnología

Web Audio API pura, sin dependencias ni paso de compilación. Un solo archivo HTML con CSS y JavaScript.
