# DOCUMENTACIÓN DEL PROYECTO
## Sitio Web de Panadería "Panera's"

---

**Universidad:** UPTAEB  
**Carrera:** Ingeniería en Informática  
**Trayecto:** I  
**Asignatura:** Introducción a la Informática  
**Fecha:** Noviembre 2026  

---

## 1. ¿De qué trata el proyecto?

Este proyecto es un sitio web para una panadería llamada Panera's que está ubicada en Barquisimeto, Venezuela. La idea era hacer una página donde los clientes pudieran ver los productos que vende la panadería, como los panes, tortas y pasteles, además de poder ver la información de contacto y la ubicación del negocio.

El sitio no tiene backend ni base de datos, solo es HTML y CSS porque apenas estoy en primer trayecto y eso es lo que hemos visto hasta ahora.

---

## 2. Tecnologías que se usaron

- **HTML5** — Para hacer la estructura de cada página
- **CSS3** — Para los colores, el diseño y las animaciones
- **Google Fonts** — Se usaron dos fuentes: Poppins (para el texto normal) y Playfair Display (para los títulos)
- **WAMP64** — Para correr el proyecto en local desde la computadora

No se usó JavaScript porque el profesor indicó que el proyecto debía hacerse solo con HTML y CSS.

---

## 3. Estructura de archivos

Así quedó organizado el proyecto:

```
Proyecto Panera/
│
├── index.html              <- Página principal
│
├── pages/
│   ├── productos.html      <- Vitrina de productos
│   ├── servicios.html      <- Servicios que ofrece la panadería
│   ├── acerca.html         <- Quiénes somos
│   └── contacto.html       <- Ubicación y contacto
│
├── css/
│   ├── styles.css          <- Estilos base (reset, tipografía, header, botones)
│   ├── componentes.css     <- Estilos de las tarjetas, carruseles y formulario
│   └── responsive.css      <- Estilos para que se vea bien en celular y tablet
│
├── images/
│   ├── panes-dulces/       <- Fotos de los panes dulces
│   ├── panes-salados/      <- Fotos de los panes salados
│   ├── tortas/             <- Fotos de las tortas
│   ├── pasteleria/         <- Fotos de pasteles y donuts
│   └── logo.jpeg           <- Logo de la panadería
│
└── doc/
    └── documentacion.pdf   <- Este documento
```

---

## 4. Páginas del sitio

### 4.1 Inicio (index.html)

Es la página principal. Tiene un encabezado con el logo y el menú de navegación, una sección de bienvenida (hero) con una descripción de la panadería, un carrusel que muestra algunos productos destacados y un pie de página con los enlaces y datos de contacto.

### 4.2 Productos (productos.html)

Aquí se muestran todos los productos organizados por categorías:

- **Panes Dulces** — 6 productos (pan de frutas, pan de queso con guayaba, pan de tunja, entre otros)
- **Panes Salados** — 19 productos (pan canilla, pan francés, enrollados de jamón y queso, entre otros)
- **Tortas** — 2 productos (torta marmoleada y torta de chocolate)
- **Pastelería** — 14 productos (donas, muffins, galletas, palmeras, entre otros)

Cada producto se muestra en una tarjeta con foto, nombre y descripción. Los productos se organizan en carruseles que se mueven solos.

### 4.3 Servicios (servicios.html)

Muestra los servicios que ofrece la panadería como tortas personalizadas, pan por mayor y pedidos especiales. Cada servicio está en una tarjeta con un ícono y una descripción corta.

### 4.4 Quiénes Somos (acerca.html)

Tiene información sobre la historia de la panadería, una imagen ilustrativa y los valores del negocio (calidad, frescura y atención).

### 4.5 Contacto / Ubicación (contacto.html)

Muestra la dirección, el número de WhatsApp y el Instagram de la panadería. También hay un formulario para que los clientes puedan enviar un mensaje (aunque el formulario no envía datos porque no hay backend).

---

## 5. Cómo funciona el carrusel

Los carruseles se hicieron solo con CSS usando animaciones. Cada carrusel tiene un contenedor con `overflow: hidden` y adentro hay una fila de tarjetas que se mueve de izquierda a derecha usando la propiedad `animation` de CSS con `@keyframes`.

Como cada carrusel tiene diferente cantidad de productos, se le asignó una duración distinta a cada uno para que todos se muevan a la misma velocidad visual:

- Panes Dulces (6 productos): 15 segundos
- Panes Salados (19 productos): 48 segundos
- Tortas (2 productos): 5 segundos
- Pastelería (14 productos): 35 segundos

Si el usuario pasa el mouse por encima del carrusel, este se pausa.

---

## 6. Cómo funciona el menú en celular

El menú en dispositivos pequeños se hace con un `checkbox` invisible de HTML. Cuando el usuario hace clic en el ícono de las tres barras (hamburguesa), el checkbox cambia de estado y con CSS se muestra el menú lateral. Esto se logra con el selector `:checked` de CSS sin necesidad de JavaScript.

---

## 7. Colores del sitio

Los colores se guardaron como variables en CSS para usarlos en todo el proyecto sin repetir el código:

| Variable | Color | Para qué se usa |
|---|---|---|
| `--color-fondo` | #0c111d | Fondo principal (azul muy oscuro) |
| `--color-tarjeta` | #131b2e | Fondo de las tarjetas |
| `--color-oscuro` | #070b13 | Fondo del header y footer |
| `--color-dorado` | #cf9f67 | Color de acento (dorado) |
| `--color-texto` | #f0f3f8 | Texto blanco claro |
| `--color-gris` | #8d98ab | Texto secundario gris |

---

## 8. Cómo correr el proyecto

1. Tener instalado **WAMP64** en Windows
2. Copiar la carpeta del proyecto dentro de `C:\wamp64\www\`
3. Iniciar WAMP64
4. Abrir el navegador y entrar a: `http://localhost/Panera-s-Project-main/Proyecto%20Panera/`

---

## 9. Cosas que se podrían mejorar después

- Agregar una base de datos para guardar los pedidos del formulario
- Hacer que el formulario realmente envíe los mensajes por correo
- Agregar más productos con sus precios
- Hacer un carrito de compras

Esas mejoras requerirían usar JavaScript y un lenguaje de servidor como PHP, que lo veremos en trayectos más avanzados.

---

*Documentación elaborada por el estudiante como parte del proyecto de la asignatura.*
