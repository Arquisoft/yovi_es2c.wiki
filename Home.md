<h1 align="center">YOVI ARENA</h1>

<p align="center">
  Conecta los tres lados, domina la IA y lleva tu estrategia al límite.
  YOVI ARENA es un duelo rápido, visual y competitivo.
</p>

<p align="center">
  <img src="Foto-yovi.png" width="800">
</p>

<p align="center">
  Esta wiki reúne el estado del proyecto, las decisiones técnicas, las actas y el conocimiento clave del desarrollo.
</p>

---

## Accesos rápidos

- [Guía rápida](#guía-rápida)
- [Estado del proyecto](#estado-del-proyecto)
- [Arquitectura](#arquitectura)
- [Equipo de desarrollo](#equipo-de-desarrollo)
- [Reuniones](#reuniones)
- [Glosario](#glosario)

---

## Qué es YOVI ARENA

YOVI ARENA es una aplicación web de estrategia basada en partidas rápidas donde dos jugadores, o un jugador contra la IA, compiten por conectar los tres lados del tablero antes que su rival.

El proyecto combina una interfaz moderna en React, un motor de juego en Rust y servicios auxiliares para usuarios, resultados e historial de partidas. Esta wiki centraliza la visión funcional y técnica del sistema.

## Guía rápida

1. Clona el repo y abre el proyecto.
2. Arranca el backend (`gamey`) en modo server.
3. Arranca el frontend (`webapp`) con Vite.

### Comandos de referencia

```bash
# Backend
cd gamey
cargo run -- --mode server --port 4000

# Frontend
cd webapp
npm run dev
```

## Estado del proyecto

- Juego local entre dos jugadores disponible.
- Juego contra bots disponible.
- Sistema de perfiles y selección de avatares integrado.
- Registro de resultados e historial de partidas integrado.
- Frontend conectado con servicios de juego y usuarios.

### Repositorio principal

- [Repositorio del proyecto](https://github.com/Arquisoft/yovi_es2c)

## Arquitectura

- Frontend: Vite + React + MUI.
- Backend: Rust (Gamey) con API HTTP para movimientos y bots.
- Usuarios: servicio Node para gestión de usuarios y resultados.
- BD: MongoDB (historial y métricas).

### Visión general

`Frontend (React)` -> `Servicio de usuarios` -> `Motor Gamey` -> `MongoDB`

## Equipo de desarrollo

| Desarrollador | Correo (UO) |
| --- | --- |
| Ikram El Mabrouk Morhnane | UO301848@uniovi.es |
| Omayma El Imami Gaada | UO300838@uniovi.es |
| Richard Robin Roque del Río | UO302698@uniovi.es |
| Enol Ruiz Barcala | UO300619@uniovi.es |
| Luis José Remuñán Ovies | UO299630@uniovi.es |

## Reuniones

- [Reunión 1](Reunión-1)
- [Reunión 2](Reunión-2)
- [Reunión 3](Reunión-3)
- [Reunion 4](Reunion-4)
- [Reunión 5](Reunión-5)
- [Reunión 6](Reunión-6)
- [Reunión 7](Reunión-7)
- [Reunión 8](Reunión-8)
- [Reunion 9](Reunion-9)
- [Reunión 11](Reunión-11)

## Glosario

- [Glosario](Glosario)
