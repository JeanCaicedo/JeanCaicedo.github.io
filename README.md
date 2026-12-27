# Portafolio de Jean Caicedo

Sitio personal publicado en GitHub Pages: <https://jeancaicedo.github.io/>

Es una sola página en HTML, CSS y JavaScript, sin frameworks ni compilación.

## Qué incluye

- **Cuarto en pixel art**: cada objeto lleva a una sección. Con teclado o puntero se ven los diez nombres.
- **Cuatro horas del día**, según la hora de Barranquilla o elegidas con el control. De noche toda la página es oscura. `/?hora=noche` fija una hora (`amanecer`, `dia`, `tarde`, `noche`).
- **Enlace directo a cada perfil**: `/?perfil=soporte` y `/?perfil=oficina` cambian la frase de la portada y muestran primero ese perfil.
- **Proyectos con capturas** hechas con datos de ejemplo.
- Funciona sin JavaScript, respeta `prefers-reduced-motion` y se puede imprimir.

## Verlo en local

```bash
git clone https://github.com/JeanCaicedo/JeanCaicedo.github.io.git
cd JeanCaicedo.github.io
python -m http.server 8000
```

Abre <http://localhost:8000>.

## Estructura

```
index.html          Página completa
404.html            Página para enlaces que no existen
Curriculum.pdf      CV descargable
cielo/cuarto/       Pixel art del cuarto, los objetos, los cartuchos y los libros
cielo/nubes/        Nubes ya teñidas para cada hora en AVIF (-m para el teléfono), con copia en WebP para Safari anterior a iOS 16
cielo/proyectos/    Capturas de los proyectos (-m para el teléfono, -noche con el tema oscuro, 1x y 2x)
cielo/fuentes/      Tipografías Rufina y Host Grotesk
cielo/creditos.txt  Origen de las fotos de nubes
images/             Icono e imagen para compartir
```

## Licencia

Código bajo licencia MIT. Las tipografías Rufina y Host Grotesk usan la licencia SIL OFL 1.1.
