<p align="center">
  <img src="web/assets/banner.svg" alt="Ctrl+Alt+Destroy: BattleBot de sumo diseñado y construido en equipo" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tecnolog%C3%ADa_el%C3%A9ctrica-2025%2F26-9d4edd" alt="Tecnología eléctrica, curso 2025/26">
  <img src="https://img.shields.io/badge/equipo-3_personas-c77dff" alt="Equipo de 3 personas">
  <img src="https://img.shields.io/badge/ESP32-PCB_en_KiCad-ff7ab6" alt="ESP32 y PCB en KiCad">
  <img src="https://img.shields.io/badge/licencia-MIT-5a2d82" alt="Licencia MIT">
</p>

<p align="center">
  <b>BattleBot de tipo sumo diseñado y construido por el equipo Ctrl+Alt+Destroy</b><br>
  Grado en Robótica · Escola Politécnica Superior de Enxeñaría (EPSE) · USC<br>
  Asignatura: <a href="https://www.usc.gal/es/estudios/grados/ingenieria-arquitectura/grado-robotica-2a-edicion/20252026/tecnologia-electrica-19946-19042-2-105699">Tecnología eléctrica</a> (curso 2025/2026)
</p>

<p align="center">
  <a href="https://www.youtube.com/live/FVRY-8WoZKk">▶ Ver la batalla</a> ·
  <a href="https://liln0e.github.io/Ctrl-Alt-Destroy/">Web del proyecto</a> ·
  <a href="https://battlebots.robotica.gal/Ctrl-Alt-Destroy/">Web oficial (battlebots.robotica.gal)</a>
</p>

---

![Robot final](web/assets/fotos/robot_final.jpeg)

## 🤖 Descripción

**Ctrl+Alt+Destroy** es un robot BattleBot desarrollado como proyecto de la asignatura **Tecnología eléctrica** del Grado en Robótica. Junta electrónica, modelado e impresión 3D, programación y documentación técnica en un robot funcional que compitió en el torneo de la asignatura.

- **Electrónica:** PCB propia diseñada en KiCad, con una ESP32 como controlador principal.
- **Mecánica:** chasis y tapa diseñados por el equipo e impresos en 3D.
- **Software:** código Arduino para el control de motores, la lectura de sensores y la lógica de combate.
- **Documentación:** web hecha con Jekyll, con documentación técnica, costes y fotos del proceso.

## 📁 Estructura del repositorio

```txt
Ctrl-Alt-Destroy/
├── README.md
├── LICENSE
├── electronica/   → Esquemático y PCB en KiCad
├── mecanica/      → Modelos 3D (.3mf) y G-code del chasis y la tapa
├── software/      → Código del robot (sumo_robot_final.ino)
└── web/           → Web de documentación (Jekyll)
```

Documentación detallada en la web:

- [Documentación técnica](https://liln0e.github.io/Ctrl-Alt-Destroy/documentacion.html)
- [Costes](https://liln0e.github.io/Ctrl-Alt-Destroy/costes.html)
- [Fotos del proceso](https://liln0e.github.io/Ctrl-Alt-Destroy/fotos.html)

## 👥 Equipo

<p align="center">
  <img src="web/assets/logos/logo_color_sinfondo.png" alt="Logo del equipo Ctrl+Alt+Destroy" width="180">
</p>

| Integrante | Rol |
|---|---|
| **Carmen Sestelo Arias** · [@carmensesteloarias](https://github.com/carmensesteloarias) | Electrónica, diseño de la PCB, código y construcción del robot |
| **Brais Maciñeiras Pena** · [@braisiiito](https://github.com/braisiiito) | Modelado e impresión 3D del chasis, código y coordinación |
| **Noelia Castro Rodríguez** · [@liln0e](https://github.com/liln0e) | Repositorio, web, documentación y decoración del robot |

## 💻 Ver la web en local

```bash
bundle install
bundle exec jekyll serve --source web
```

## 📜 Licencia

Proyecto académico publicado bajo la [licencia MIT](./LICENSE).

## 📌 Sobre este repositorio

El proyecto empezó en septiembre de 2025 en GitHub, en [carmensesteloarias/BattleBot](https://github.com/carmensesteloarias/BattleBot). Después, por indicación del profesor, el desarrollo pasó al GitLab de la asignatura ([epse-usc/Ctrl-Alt-Destroy](https://gitlab.com/epse-usc/Ctrl-Alt-Destroy)), que es el repositorio oficial del equipo. Ese repositorio es privado: solo pueden verlo los miembros del grupo de la asignatura.

Este repositorio es una copia del de GitLab, con su historial completo. Aquí la web se publica en GitHub Pages con [`.github/workflows/pages.yml`](.github/workflows/pages.yml). El archivo `.gitlab-ci.yml` se mantiene porque es el que usa el repositorio oficial.

<p align="center">
  <img src="web/assets/footer.svg" alt="" width="100%">
</p>
