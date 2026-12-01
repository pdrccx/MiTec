# Estándar de uso del repositorio

Reglas que todo el equipo sigue al trabajar en **MiTec**. El CCB revisa que cada Pull Request las cumpla antes de aceptarlo.

---

## 1. Reglas de nombres

Basadas en las convenciones de nomenclatura de archivos para gestión de datos.

### Reglas generales

| Regla | Correcto | Incorrecto |
|---|---|---|
| Solo minúsculas | `oferta-educativa.html` | `Oferta-Educativa.html` |
| Palabras separadas con guion medio `-` | `bolsa-trabajo.png` | `bolsa trabajo.png`, `bolsa_trabajo.png` |
| Sin acentos, ñ ni caracteres especiales | `conocenos.html` | `conócenos.html` |
| Nombres cortos y descriptivos | `faq.html` | `preguntas-que-hacen-frecuentemente.html` |
| Fechas en formato `AAAAMMDD` | `aviso-20261201.pdf` | `aviso-1-12-26.pdf` |

### Nemónicos

El nombre de un archivo se arma así: `<seccion>-<contenido>.<extension>`

| Nemónico | Significado | Ejemplo |
|---|---|---|
| `principal` | Sección Principal | `principal-banner.jpg` |
| `conocenos` | Sección Conócenos | `conocenos-directorio.png` |
| `oferta` | Sección Oferta educativa | `oferta-carreras.png` |
| `servicios` | Sección Servicios | `servicios-sce.png` |
| `faq` | Sección Preguntas frecuentes | `faq-icono.svg` |

Las páginas de sección usan el nombre completo de la sección: `conocenos.html`, `oferta-educativa.html`, `servicios.html` y `faq.html`.

### Ramas

| Tipo | Formato | Ejemplo |
|---|---|---|
| Sección del sitio | `feature/<seccion>` | `feature/servicios` |
| Documentación | `docs/<tema>` | `docs/estandar-uso` |
| Corrección | `fix/<tema>` | `fix/nombre-instituto` |

---

## 2. Reglas de versiones

Basadas en **Semantic Versioning 2.0.0**: `MAYOR.MENOR.PARCHE`

| Parte | Cuándo aumenta | Ejemplo |
|---|---|---|
| `MAYOR` | Cambio que rompe lo anterior (rediseño completo, cambio de estructura) | `1.4.2` → `2.0.0` |
| `MENOR` | Se agrega una sección o funcionalidad nueva sin romper lo existente | `1.1.0` → `1.2.0` |
| `PARCHE` | Corrección pequeña (texto, enlace roto, error de estilo) | `1.2.0` → `1.2.1` |

- Mientras el sitio no esté completo, la versión es `0.x.y`.
- Cuando `main` tenga todas las secciones terminadas y probadas, se publica la versión **`1.0.0`**.
- Cada versión se marca con una **etiqueta de Git** sobre `main`, con prefijo `v`:

```bash
git tag -a v0.2.0 -m "Seccion Conocenos"
git push origin v0.2.0
```

### Plan de versiones

| Versión | Contenido |
|---|---|
| `v0.1.0` | Documentación, sistema de diseño y página Principal |
| `v0.2.0` | Conócenos |
| `v0.3.0` | Oferta educativa |
| `v0.4.0` | Servicios |
| `v0.5.0` | FAQ |
| `v1.0.0` | Sitio completo y probado |

---

## 3. Reglas para los commits

Basadas en las buenas prácticas para escribir commits en Git.

### Formato

```
<tipo>: <descripción en imperativo>

<cuerpo opcional: qué cambió y por qué>
```

### Tipos

| Tipo | Uso | Ejemplo |
|---|---|---|
| `feat` | Contenido o funcionalidad nueva | `feat: agregar subseccion de carreras` |
| `fix` | Corrección de un error | `fix: corregir enlace a Moodle` |
| `docs` | Cambios en la documentación | `docs: actualizar estructura del repositorio` |
| `style` | Cambios visuales que no alteran el contenido | `style: alinear tarjetas de servicios` |
| `refactor` | Reorganizar código sin cambiar lo que hace | `refactor: mover imagenes a img/` |
| `chore` | Tareas de mantenimiento | `chore: borrar archivos temporales` |

### Reglas

1. La descripción va en **imperativo** y en minúsculas: "agregar", no "agregué" ni "Agregado".
2. Máximo **50 caracteres** en la primera línea y sin punto final.
3. Un commit = un cambio lógico. No mezclar secciones distintas en un mismo commit.
4. Nada de mensajes vacíos o sin significado como `cambios`, `avance` o `ya quedo`.
5. Hacer **push al final de cada sesión de trabajo**.

---

## 4. Flujo de trabajo

1. Actualizar `main` y crear la rama de la sección:
   ```bash
   git switch main
   git pull
   git switch -c feature/<seccion>
   ```
2. Copiar `plantilla-modulo.html` como `<seccion>.html` y trabajar sobre ella.
3. Hacer commits siguiendo este estándar y `git push` al terminar cada sesión.
4. Cuando la sección esté **terminada**, abrir un **Pull Request** hacia `main` que diga qué se hizo.
5. El **CCB** revisa el Pull Request:
   - **Aceptado:** el CCB hace el merge a `main`.
   - **Rechazado:** el CCB escribe en el Pull Request la razón del rechazo y qué hay que corregir.
6. Si hay **conflictos**, el colaborador actualiza su rama con `main` (`git merge main`), los resuelve y vuelve a subirla.

### El CCB revisa que

- [ ] La sección use `plantilla-modulo.html` y `design-system.css` sin estilos "a mano".
- [ ] La información coincida con https://www.itszn.edu.mx/
- [ ] Los nombres de archivos y ramas sigan la sección 1.
- [ ] Los commits sigan la sección 3.
- [ ] Los enlaces del menú funcionen.
