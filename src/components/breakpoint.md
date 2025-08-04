# Curso de TailwindCss

## Clase 1 - BreakPoints

* Estos son media queris para manejar los tamaños de pantallas en nuestra aplicación, los tamaños son en si de su valor hacia arriba sm-(640px) -> hacia arriba, si se quiere poner tamaños menores al sm, solo se coloca la propiedad por ejemplo:

**Quiero un background en tamaño mas pequeño que (640px) y superior a este quiero de otro.**

<pre>```class="bg-red-500 sm:bg.blue-500"```</pre>




Breakpoint prefix	Minimum width	CSS
sm	40rem (640px)	@media (width >= 40rem) { ... }
md	48rem (768px)	@media (width >= 48rem) { ... }
lg	64rem (1024px)	@media (width >= 64rem) { ... }
xl	80rem (1280px)	@media (width >= 80rem) { ... }
2xl	96rem (1536px)	@media (width >= 96rem) { ... }

