# Estado — Green & Blue Alliance

**Ahora:** web publicada en https://greenandbluealliance.org (comprobado el 2026-12-10: responde 200 y la dirección de github.io redirige allí). No hay trabajo a medias.

## Hecho
- 2026-09-07: web estática completa (portada, qué hacemos, metodología, equipo con 8 fichas, colabora, contacto, aviso legal, privacidad, 404), despliegue en GitHub Pages y una protección para que un «Re-run» antiguo no publique una versión vieja.
- 2026-10-07: paso a dominio propio (`site` y `base: '/'` en `astro.config.mjs`).
- 2026-10-28: bloque y enlace de Teaming en Colabora, contador de visitas en el pie (Abacus, parte de 15.000) explicado en Privacidad, espacios corregidos en la portada y correo info@ confirmado.
- 2026-12-10: CLAUDE.md y este STATUS.md.
- 2026-12-10: nueva sección **Embajadores** (menú, junto a Equipo): «Embajadores europeos del Pacto por el Clima», con la ficha de Natalia Rodríguez Ruiz a partir de su CV (sin su teléfono ni su correo). Colección `src/content/embajadores/`; páginas `/embajadores/` y `/embajadores/<nombre>/`.
- 2026-12-12: la página de Embajadores ya no es «del Pacto Europeo por el Clima»: presenta la comunidad de embajadores de Green and Blue Alliance con el texto de la asociación y cierra con «¿Y tú?» y un botón a Contacto. La ficha de Natalia no cambia (ella sí es embajadora del Pacto).

## Pendiente
- Que Natalia (o su familia, si es menor) revise y dé el visto bueno a su ficha y a la foto antes de publicarla.
- Datos registrales de la asociación (CIF, número de registro, domicilio) en `entidad` de `src/config.ts`: son **obligatorios** en el aviso legal, que mientras tanto muestra un aviso.
- Perfiles de redes sociales en `redes` de `src/config.ts` (todos a `null`, no se muestran).
- Teléfono público, si se quiere mostrar (`contacto.telefono`).
- README desactualizado: el apartado «Dónde vive el sitio» habla aún del subdirectorio de github.io y de las constantes `SITE`/`BASE`, que ya no existen.
- No hay `public/CNAME`: el dominio está puesto en Settings → Pages. Valorar añadirlo para que quede en el repo.
