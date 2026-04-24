<h1 align="center">YOVI ARENA</h1>

<p align="center">
  Conecta los tres lados, domina la IA y lleva tu estrategia al límite.
  YOVI ARENA es un duelo rápido, visual y competitivo.
</p>

<p align="center">
  <img src="Foto-yovi.png" width="800">
</p>

<p align="center">
  <img src="assets/tri-billiard.svg" alt="YOVI Arena" width="360">
</p>

<p align="center">
  Esta wiki reúne el estado del proyecto, las decisiones técnicas, las actas y el conocimiento clave del desarrollo.
</p>

---

## Accesos rápidos

- [Guía rápida](#guía-rápida)
- [Arquitectura](#arquitectura)
- [Reuniones](#reuniones)
- [Glosario](#glosario)

---

## Guía rápida

1. Clona el repo y abre el proyecto.
2. Arranca el backend (gamey) en modo server.
3. Arranca el frontend (webapp) con Vite.

Comandos de referencia:

```bash
# Backend
cd gamey
cargo run -- --mode server --port 4000

# Frontend
cd webapp
npm run dev

<h2 data-start="962" data-end="978">Arquitectura</h2>
<ul data-start="979" data-end="1195">
<li data-start="979" data-end="1015">
<strong data-start="981" data-end="993">Frontend</strong>: Vite + React + MUI.
</li>
<li data-start="1016" data-end="1082">
<strong data-start="1018" data-end="1029">Backend</strong>: Rust (Gamey) con API HTTP para movimientos y bots.
</li>
<li data-start="1083" data-end="1152">
<strong data-start="1085" data-end="1097">Usuarios</strong>: servicio Node para gestión de usuarios y resultados.
</li>
<li data-start="1153" data-end="1195">
<strong data-start="1155" data-end="1161">BD</strong>: MongoDB (historial y métricas).
</li>
</ul>
<hr data-start="1196" data-end="1200">
<h2 data-start="1201" data-end="1225">Equipo de desarrollo</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Desarrollador | Correo (UO)
-- | --
Ikram El Mabrouk Morhnane | UO301848@uniovi.es
Omayma El Imami Gaada | UO300838@uniovi.es
Richard Robin Roque del Río | UO302698@uniovi.es
Enol Ruiz Barcala | UO300619@uniovi.es
Luis José Remuñán Ovies | UO299630@uniovi.es

</div></div>
<hr data-start="1538" data-end="1542">
<h2 data-start="1543" data-end="1556">Reuniones</h2>
<ul data-start="1557" data-end="1818">
<li data-start="1557" data-end="1582">
<a data-start="1559" data-end="1581" class="decorated-link cursor-pointer" rel="noopener">Reunión 1<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1583" data-end="1608">
<a data-start="1585" data-end="1607" class="decorated-link cursor-pointer" rel="noopener">Reunión 2<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1609" data-end="1634">
<a data-start="1611" data-end="1633" class="decorated-link cursor-pointer" rel="noopener">Reunión 3<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1635" data-end="1660">
<a data-start="1637" data-end="1659" class="decorated-link cursor-pointer" rel="noopener">Reunión 4<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1661" data-end="1686">
<a data-start="1663" data-end="1685" class="decorated-link cursor-pointer" rel="noopener">Reunión 5<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1687" data-end="1712">
<a data-start="1689" data-end="1711" class="decorated-link cursor-pointer" rel="noopener">Reunión 6<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1713" data-end="1738">
<a data-start="1715" data-end="1737" class="decorated-link cursor-pointer" rel="noopener">Reunión 7<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1739" data-end="1764">
<a data-start="1741" data-end="1763" class="decorated-link cursor-pointer" rel="noopener">Reunión 8<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1765" data-end="1790">
<a data-start="1767" data-end="1789" class="decorated-link" rel="noopener" href="Reunion-9">Reunión 9<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
<li data-start="1791" data-end="1818">
<a data-start="1793" data-end="1817" class="decorated-link" rel="noopener" href="Reunion-11">Reunión 11<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
</ul>
<hr data-start="1819" data-end="1823">
<h2 data-start="1824" data-end="1836">Glosario</h2>
<ul data-start="1837" data-end="1859">
<li data-start="1837" data-end="1859">
<a data-start="1839" data-end="1859" class="decorated-link" rel="noopener" href="Glosario">Glosario<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-97566a9e.svg#304883" fill="currentColor"></use></svg></span></a>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="1860" data-end="1902" data-is-last-node=""><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼ5 ͼj"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"></div></div></div></div></div></div></div></div></div></div></div></div></div></pre>Arquitectura
Frontend: Vite + React + MUI.
Backend: Rust (Gamey) con API HTTP para movimientos y bots.
Usuarios: servicio Node para gestión de usuarios y resultados.
BD: MongoDB (historial y métricas).
Equipo de desarrollo
Desarrollador	Correo (UO)
Ikram El Mabrouk Morhnane	UO301848@uniovi.es

Omayma El Imami Gaada	UO300838@uniovi.es

Richard Robin Roque del Río	UO302698@uniovi.es

Enol Ruiz Barcala	UO300619@uniovi.es

Luis José Remuñán Ovies	UO299630@uniovi.es
Reuniones
Reunión 1
Reunión 2
Reunión 3
Reunión 4
Reunión 5
Reunión 6
Reunión 7
Reunión 8
[Reunión 9](https://github.com/Arquisoft/yovi_es2c/wiki/Home/Reunion-9)
[Reunión 11](https://github.com/Arquisoft/yovi_es2c/wiki/Home/Reunion-11)
Glosario
[Glosario](https://github.com/Arquisoft/yovi_es2c/wiki/Home/Glosario)