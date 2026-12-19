# VISITAS

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

Aplicación web (PWA) para organizar las **visitas previas a un encargo**: presupuestos, consultas, informes preliminares y similares.

**Versión 1.0** · 16/12/2026 · Autor: Javier Peña Alcalde

## Qué hace

- Crea una ficha por visita con expediente autogenerado (`AAAAMMDD_VISnn`), fecha, objeto, lugar, posible cliente y observaciones (con dictado).
- Hace fotos sueltas, desde galería o en **ráfaga**, y guarda los originales en carpeta (`expediente › Fotos`). En la ficha queda una copia reducida, con pie de foto y marcas (flechas, círculos, recuadros).
- Genera un **listado estadístico en Word** (resumen por objeto y por mes + listado de visitas) filtrable por periodo y objeto.
- Copia de seguridad automática, exportación/importación en JSON e intercambio con una carpeta (OneDrive) para varios dispositivos.

## Uso

Abre <https://chocarat.github.io/VISITAS/index.html> en Chrome (Android) e instálala. Consulta `guia.pdf` para el manual.

## Archivos

| Archivo | Función |
|---|---|
| `index.html` | Aplicación completa |
| `manifest.json` | Datos de instalación (PWA) |
| `sw.js` | Service worker (funcionamiento sin conexión) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `guia.pdf` | Guía de uso |

## Historial de versiones

### v1.0 (16/12/2026)
- Primera versión.
- Fichas de visita con expediente autogenerado, fotos sueltas, de galería o en ráfaga, con marcas y pie de foto.
- Listado estadístico en Word filtrable por periodo y objeto.
- Copia automática, exportación/importación en JSON e intercambio con carpeta.

## Datos y privacidad

Los datos se guardan en el propio dispositivo (IndexedDB). No se envían a ningún servidor. La librería `docx` (MIT) se carga desde internet solo al generar el listado en Word.

## Licencia

MIT. © 2026 Javier Peña Alcalde.
