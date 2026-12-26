# Viajes

Portfolio de fotografía de viajes.

**[Ver la web](https://bravosergiooo.github.io/viajes/)**

## Cómo se recorre

- **Portada:** la lista de viajes, cada uno con su color y sus fechas.
- **Esfera:** al entrar en un viaje, las fotos flotan formando una esfera que sigue al ratón o al dedo.
- **Órbita:** al elegir una foto, el resto sale despedido y aparece un carrusel que gira alrededor de un planeta. Cada viaje tiene el suyo. Se pasa de foto arrastrando, con la rueda, con las flechas del teclado o con los botones.
- **Cuadrícula:** todas las fotos del viaje de un vistazo, sin 3D.
- **Visor:** cada foto a pantalla completa, con su fecha y los datos de la cámara cuando los hay.

Funciona en ordenador y en móvil.

## Cómo está hecha

- [React](https://react.dev) y [Vite](https://vite.dev)
- [Three.js](https://threejs.org) y [React Three Fiber](https://github.com/pmndrs/react-three-fiber) para la parte 3D
- [Framer Motion](https://motion.dev) para las transiciones

Los planetas no son imágenes: se dibujan en el momento a partir de unos pocos colores.

La web es estática. Un programa propio lee la ficha y las fotos de cada viaje, prepara varias versiones en WebP, retira los datos de ubicación y actualiza la portada.

## Qué hay en este repositorio

Solo la web ya terminada, tal como se publica con GitHub Pages:

| Ruta | Contenido |
|---|---|
| `index.html` y `assets/` | La web compilada |
| `viajes.json` | La lista de viajes de la portada |
| `viajes/` | Las fotos y los datos de cada viaje |

## Créditos

Fotografías de [@bravosergiooo](https://github.com/bravosergiooo). Si quieres usar alguna, pide permiso antes.

Tipografía: Helvetica o, donde no está instalada, [TeX Gyre Heros](https://www.gust.org.pl/projects/e-foundry/tex-gyre/heros), de B. Jackowski y J. M. Nowacki, con licencia GUST Font License.
