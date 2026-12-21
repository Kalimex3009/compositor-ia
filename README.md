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
- **Controles:** tempo, creatividad de la melodía, volumen, reverb, eco, escala al componer y encendido de armonías y batería.
- **Guarda tus canciones** favoritas en el navegador, con reproducción en bucle, renombrar y borrar.
- **Exporta e importa** tu lista como archivo JSON.
- **Graba** el audio y descárgalo en `.webm`.

## Carátula

La portada es una ilustración de Buda Sakyamuni como asceta, con las palmas abiertas en gesto de bienvenida, acompañada de un mensaje de compasión del Dhammapada (versículo 5).

## Cómo funciona la composición

Es composición generativa por reglas: elige tonalidad y escala, arma progresiones con funciones armónicas coherentes (por ejemplo V → I), y escribe melodías que caen en notas del acorde en los tiempos fuertes y se mueven por grados conjuntos en los débiles. En el modo raga no hay acordes: un bordón sostiene Sa y Pa, la melodía se mueve por grados con reposo en esas notas y adornos rápidos tipo meend, y la percusión imita bols de tabla. Usa azar controlado, no una red neuronal, así que funciona sin conexión y gratis.

## Uso local

Abre `index.html` con doble clic en Chrome, Edge o Firefox. También funciona desde el celular.

## Tecnología

Web Audio API pura, sin dependencias ni paso de compilación. Un solo archivo HTML con CSS y JavaScript.
