![alt](url)<h1 align="center">YOVI ARENA</h1>

<p align="center">
  Conecta los tres lados, domina la IA y lleva tu estrategia al límite.
  YOVI ARENA es un duelo rápido, visual y competitivo.
</p>![alt](url)

<p align="center">
  <img src="assets/tri-billiard.svg" alt="YOVI Arena" width="360">
</p>

<p align="center">
  Esta wiki reúne el estado del proyecto, las decisiones técnicas, las actas
  y el conocimiento clave del desarrollo.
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
2. Arranca el backend (`gamey`) en modo server.
3. Arranca el frontend (`webapp`) con Vite.

Comandos de referencia:

```bash
# Backend
cd gamey
cargo run -- --mode server --port 4000

# Frontend
cd webapp
npm run dev
```

---

## Arquitectura

- **Frontend**: Vite + React + MUI.
- **Backend**: Rust (Gamey) con API HTTP para movimientos y bots.
- **Usuarios**: servicio Node para gestión de usuarios y resultados.
- **BD**: MongoDB (historial y métricas).

---

## Equipo de desarrollo

| Desarrollador | Correo (UO) |
|--------------|------------|
| Ikram El Mabrouk Morhnane | UO301848@uniovi.es |
| Omayma El Imami Gaada | UO300838@uniovi.es |
| Richard Robin Roque del Río | UO302698@uniovi.es |
| Enol Ruiz Barcala | UO300619@uniovi.es |
| Luis José Remuñán Ovies | UO299630@uniovi.es |

---

## Reuniones

- [Reunión 1](Reunión-1)
- [Reunión 2](Reunión-2)
- [Reunión 3](Reunión-3)
- [Reunión 4](Reunión-4)
- [Reunión 5](Reunión-5)
- [Reunión 6](Reunión-6)
- [Reunión 7](Reunión-7)
- [Reunión 8](Reunión-8)
- [Reunión 9](Reunion-9)
- [Reunión 11](Reunion-11)

---

## Glosario

- [Glosario](Glosario)
