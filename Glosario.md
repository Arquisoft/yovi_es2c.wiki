<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Glosario – Proyecto Y</title>
</head>
<body>

<header>
  <p class="eyebrow">Proyecto Y · Wiki</p>
  <h1>📖 Glosario</h1>
  <p>Definición de los términos clave del proyecto. Su objetivo es garantizar que todo el equipo comparta el mismo vocabulario técnico y de dominio.</p>
</header>

<nav>
  <a href="Home">🏠 Home</a>
  <a href="#juego">🎮 Juego</a>
  <a href="#coordenadas">📐 Coordenadas</a>
  <a href="#formato">💾 Formato</a>
  <a href="#logica">⚙️ Lógica</a>
  <a href="#api">🌐 API</a>
</nav>

<!-- Dominio del juego -->
<section id="juego">
  <div class="section-title"><h2>🎮 Dominio del juego</h2></div>
  <table>
    <thead>
      <tr><th>Término</th><th>Definición</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Juego Y</strong></td><td>Juego de tablero abstracto para dos jugadores disputado en un tablero triangular. El objetivo es conectar los tres lados del tablero con las propias fichas.</td></tr>
      <tr><td><strong>Tablero</strong></td><td>Estructura triangular de tamaño <code>n</code> sobre la que se desarrolla la partida.</td></tr>
      <tr><td><strong>Ficha</strong></td><td>Pieza que cada jugador coloca en el tablero durante su turno.</td></tr>
      <tr><td><strong>Casilla</strong></td><td>Posición individual del tablero, identificada mediante coordenadas baricéntricas.</td></tr>
      <tr><td><strong>Turno</strong> <code>turn</code></td><td>Número entero que indica qué jugador debe mover a continuación. <code>0</code> para el primer jugador, <code>1</code> para el segundo.</td></tr>
      <tr><td><strong>Jugador</strong></td><td>Cada uno de los dos participantes de la partida, identificados por un ID numérico (0 o 1).</td></tr>
      <tr><td><strong>Movimiento</strong></td><td>Acción de colocar una ficha en una casilla del tablero.</td></tr>
      <tr><td><strong>Victoria</strong></td><td>Condición que se cumple cuando un jugador conecta los tres lados del tablero con sus fichas.</td></tr>
    </tbody>
  </table>
</section>

<!-- Coordenadas -->
<section id="coordenadas">
  <div class="section-title"><h2>📐 Coordenadas</h2></div>
  <table>
    <thead>
      <tr><th>Término</th><th>Definición</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Coordenadas baricéntricas</strong></td><td>Sistema de tres componentes <code>(x, y, z)</code> usado para identificar unívocamente cada casilla del tablero triangular.</td></tr>
      <tr><td><strong>x, y, z</strong></td><td>Las tres componentes de una coordenada baricentrica. Deben cumplir la restricción <code>x + y + z = n</code> donde <code>n</code> es el tamaño del tablero.</td></tr>
      <tr><td><code>Coordinates</code></td><td>Tipo del proyecto que encapsula una coordenada baricentrica <code>(x, y, z)</code>.</td></tr>
    </tbody>
  </table>
</section>

<!-- Formato y estado -->
<section id="formato">
  <div class="section-title"><h2>💾 Formato y estado</h2></div>
  <table>
    <thead>
      <tr><th>Término</th><th>Definición</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>YEN</strong></td><td><em>Y-game Encoded Notation.</em> Formato de serialización que representa el estado completo de una partida. Incluye el tamaño del tablero, el turno actual, los jugadores y el layout.</td></tr>
      <tr><td><code>size</code></td><td>Campo del YEN que indica el tamaño del tablero (número de casillas por lado).</td></tr>
      <tr><td><code>layout</code></td><td>Campo del YEN que representa visualmente el estado del tablero. Las filas se separan con <code>/</code> y cada casilla vacía se representa con <code>.</code></td></tr>
      <tr><td><code>players</code></td><td>Campo del YEN que contiene los identificadores de los jugadores, por ejemplo <code>["B", "R"]</code> para azul y rojo.</td></tr>
    </tbody>
  </table>
</section>

<!-- API -->
<section id="api">
  <div class="section-title"><h2>🌐 API</h2></div>
  <table>
    <thead>
      <tr><th>Término</th><th>Definición</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Endpoint</strong></td><td>Ruta HTTP que expone una funcionalidad del servidor. El endpoint principal es <code>POST /{api_version}/game/move</code>.</td></tr>
      <tr><td><code>api_version</code></td><td>Parámetro de ruta que indica la versión de la API utilizada (por ejemplo, <code>v1</code>).</td></tr>
      <tr><td><code>GameMoveRequest</code></td><td>Estructura que representa el cuerpo de la petición al endpoint: contiene el YEN actual y las coordenadas del movimiento.</td></tr>
      <tr><td><code>GameMoveResponse</code></td><td>Estructura que representa la respuesta del endpoint: contiene el YEN actualizado, el estado de la partida, el ganador y el siguiente jugador.</td></tr>
      <tr><td><code>ErrorResponse</code></td><td>Estructura que representa una respuesta de error devuelta por la API cuando ocurre algún problema.</td></tr>
    </tbody>
  </table>
</section>

<footer>
  <span>📝 Glosario mantenido por el equipo de desarrollo</span>
  <span>Última actualización: 7 de marzo de 2026</span>
</footer>

</body>
</html>