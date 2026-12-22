# Ciencias_ocultas_II
Noticias sobre ciencias ocultas y fenómenos paranormales, en español e inglés.

**Web:** https://yowahesp.github.io/Ciencias_ocultas_II/

## Cómo funciona
- Todo está en `index.html`, sin dependencias ni compilación.
- Las noticias llegan a través del Worker propio `noticias-proxy` (Cloudflare), que guarda las claves de GNews y NewsAPI. **En este repositorio no debe haber ninguna clave.**
- Solo se descarga el idioma que se está viendo. Cada fuente se guarda 30 minutos en el navegador; si una deja de responder, se muestran sus últimas noticias guardadas (máximo 7 días) y se avisa en «Fuentes activas».

## Añadir o quitar una fuente
Se edita la constante `FUENTES`. Para un RSS nuevo, su dominio tiene que estar en la lista `ALLOWED_FEED_HOSTS` del Worker.

| Campo | Significado |
|---|---|
| `min` | Puntuación temática mínima (0 = se acepta todo) |
| `secciones` | Categorías del medio a las que les bastan 2 puntos |
| `dias` | Antigüedad máxima de las noticias |
| `idioma` | El medio mezcla idiomas: se comprueba artículo a artículo |

## Filtro temático
Compara palabras completas y sin tildes. Cada término inequívoco suma 4 puntos en el titular y 2 en el resumen; cada término ambiguo, 2 y 1. La prensa general necesita al menos un término inequívoco y 4 puntos, y se descarta si trata de ficción, deporte, software o publicidad (`RUIDO`).
