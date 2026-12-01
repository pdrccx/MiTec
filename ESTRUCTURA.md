# Estructura del repositorio

Este documento describe cómo está organizado el repositorio **MiTec** y para qué sirve cada carpeta y archivo. Cualquier archivo nuevo debe ubicarse según estas reglas. Si algo no encaja, se consulta al CCB antes de crearlo.

## Árbol

```
MiTec/
├── README.md              Presentación del proyecto y enlaces a la documentación
├── LICENSE                Licencia (The Unlicense)
├── ESTRUCTURA.md          Este documento
├── ESTANDAR.md            Estándar de uso: nombres, versiones y commits
│
├── index.html             Sección Principal (página de inicio)
├── conocenos.html         Sección Conócenos: Filosofía y Directorio
├── oferta-educativa.html  Sección Oferta educativa: Carreras y Modalidades
├── servicios.html         Sección Servicios: SCE, Moodle y Bolsa de trabajo
├── faq.html               Sección Preguntas frecuentes (FAQ)
│
├── design-system.css      Hoja de estilos común (colores y tipografía oficiales)
├── guia-diseno.html       Guía visual del sistema de diseño
├── plantilla-modulo.html  Plantilla base de la que parte cada sección
├── logo.png               Logotipo institucional
│
├── img/                   Imágenes propias de cada sección
└── AldairCVU/             Histórico: CVU de la práctica U2_6 (no forma parte del sitio)
```

## Propósito de cada parte

| Elemento | Propósito | Quién lo modifica |
|---|---|---|
| `README.md`, `LICENSE`, `ESTRUCTURA.md`, `ESTANDAR.md` | Documentación y reglas del repositorio | CCB |
| `index.html` y los `*.html` de sección | Páginas del sitio. Una sección = un archivo en la raíz | El colaborador asignado a la sección |
| `design-system.css`, `guia-diseno.html`, `plantilla-modulo.html`, `logo.png` | Apariencia uniforme con los colores oficiales del ITSZN. Todas las secciones lo comparten | Solo el responsable del diseño, con aprobación del CCB |
| `img/` | Imágenes que usa una sección. Se nombran según `ESTANDAR.md` | El colaborador de la sección |
| `AldairCVU/` | Trabajo de una práctica anterior. Se conserva como historial y no se enlaza desde el sitio | Nadie |

## Secciones del sitio

| Sección | Archivo | Subsecciones | Rama de trabajo |
|---|---|---|---|
| Principal | `index.html` | — | `feature/PaginaPrincipal` |
| Conócenos | `conocenos.html` | Filosofía, Directorio | `feature/conocenos` |
| Oferta educativa | `oferta-educativa.html` | Carreras, Modalidades | `feature/oferta-educativa` |
| Servicios | `servicios.html` | SCE, Moodle, Bolsa de trabajo | `feature/servicios` |
| FAQ | `faq.html` | — | `feature/faq` |

Las subsecciones van dentro del archivo de su sección, con un `id` para enlazarlas (por ejemplo `conocenos.html#filosofia`).

## Ramas

- `main`: contiene solo trabajo revisado y aprobado por el CCB. Nadie hace push directo a `main`.
- `feature/<seccion>`: una rama por sección del sitio.
- `docs/<tema>`: cambios a la documentación del repositorio.
- `fix/<tema>`: correcciones sobre algo que ya está en `main`.

Todo cambio entra a `main` por **Pull Request**, como lo define `ESTANDAR.md`.
