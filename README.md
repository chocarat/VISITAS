# VISITAS

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

Aplicación web (PWA) para organizar las **visitas previas a un encargo**: presupuestos, consultas, informes preliminares y similares.

**Versión 1.3** · 22/12/2026 · Autor: Javier Peña Alcalde

## Qué hace

- Crea una ficha por visita con expediente autogenerado (`AAAAMMDD_VISnn`), fecha, objeto, **tipo de trabajo** (lista que crece con los tipos nuevos), lugar, posible cliente y observaciones (con dictado).
- Registra el **seguimiento del presupuesto**: referencia, emisión (fecha e importe) y respuesta del cliente (pendiente, aceptado o rechazado, con fecha).
- Hace fotos sueltas, desde galería o en **ráfaga**, y guarda los originales en carpeta (`expediente › Fotos`). En la ficha queda una copia reducida, con pie de foto y marcas (flechas, círculos, recuadros).
- Muestra en pantalla una **vista previa del listado** y lo genera en **Word** (horizontal): resumen por objeto, por mes y por tipo de trabajo, resumen de presupuestos (emitidos, aceptados, rechazados, pendientes, importes, tasas de aceptación y plazos medios) y listado de visitas. Filtrable por periodo, objeto, tipo de trabajo y estado del presupuesto.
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

### v1.3 (22/12/2026)
- Vista previa del listado en pantalla desde Inicio (sin generar el Word y sin conexión): resumen por objeto, mes y tipo de trabajo, resumen de presupuestos y listado de visitas, con las mismas cifras que el Word. Desde la vista previa se puede generar el Word.

### v1.2 (22/12/2026)
- Nuevo campo «Tipo de trabajo» (Proyecto, Proyecto de reforma, Dictamen, IEE, CEE, Levantamiento…): se elige de una lista o se escribe uno nuevo, que pasa a la lista.
- Nuevo campo «Referencia del presupuesto» (la del Excel de presupuestos), visible cuando hay presupuesto emitido.
- Filtro por tipo de trabajo, tabla «Tipo de trabajo» en el resumen del Word y columnas nuevas en el listado.
- Búsqueda en Inicio también por tipo y referencia.

### v1.1 (22/12/2026)
- Tarjeta «Presupuesto» en la ficha: emitido (fecha e importe) y respuesta (pendiente, aceptado, rechazado, con fecha).
- Etiqueta del estado del presupuesto en la lista de visitas.
- El listado estadístico pasa de Ajustes a Inicio (con filtros desplegables) y se genera en horizontal, con resumen de presupuestos y sin columna de fotos.
- Filtro del listado por estado del presupuesto.

### v1.0 (16/12/2026)
- Primera versión.
- Fichas de visita con expediente autogenerado, fotos sueltas, de galería o en ráfaga, con marcas y pie de foto.
- Listado estadístico en Word filtrable por periodo y objeto.
- Copia automática, exportación/importación en JSON e intercambio con carpeta.

## Datos y privacidad

Los datos se guardan en el propio dispositivo (IndexedDB). No se envían a ningún servidor. La librería `docx` (MIT) se carga desde internet solo al generar el listado en Word.

## Licencia

MIT. © 2026 Javier Peña Alcalde.
