# Historias de Usuario – CustomJacket Studio

Partiendo de una primera versión del sitio web de CustomJacket Studio, se realizó una iteración de **mantenimiento de software** (principalmente perfectivo y correctivo) para mejorar la navegación, la claridad del proceso de compra y la atención al cliente. A continuación se describen las historias de usuario implementadas.

---

## HU1 – Mejorar navegación principal del sitio

**Como** cliente que quiere diseñar una chaqueta personalizada,  
**quiero** tener un menú principal fijo con acceso a Inicio, Personaliza, Galería, ¿Cómo funciona?, ¿Quiénes somos? y Contacto desde cualquier página,  
**para** navegar fácilmente entre las secciones del sitio sin perderme durante el proceso de compra.

- Pantallas: Todas (header de navegación).
- Tipo de mantenimiento: Perfectivo.
- Criterios de aceptación:
  - El menú se muestra igual en todas las páginas.
  - Cada opción del menú lleva a la sección correcta.
  - El estado "activo" cambia según la página donde estoy.

---

## HU2 – Personalización paso a paso de la chaqueta

**Como** cliente que quiere una chaqueta personalizada,  
**quiero** seguir un flujo paso a paso donde pueda elegir material, color, talla, vista previa, diseño, acabado y mis datos,  
**para** diseñar mi chaqueta de forma clara y sin confusiones sobre la versión actual del sitio.

- Pantalla: `Personaliza tu chaqueta`.
- Tipo de mantenimiento: Perfectivo.
- Criterios de aceptación:
  - Se muestran secciones numeradas del 1 al 7.
  - La vista previa muestra el frente y la espalda de la chaqueta.
  - El botón "Enviar mi diseño" aparece al final del flujo.

---

## HU3 – Galería de diseños reales por tipo de prenda

**Como** cliente que todavía no tiene claro el diseño que quiere,  
**quiero** ver una galería con diseños reales organizados por tipo de prenda (Cuero, Jean, Gabán, Blazer),  
**para** inspirarme y tomar ideas antes de personalizar mi chaqueta.

- Pantalla: `Galería`.
- Tipo de mantenimiento: Perfectivo.
- Criterios de aceptación:
  - Existen secciones tituladas Cuero, Jean, Gabán y Blazer.
  - Cada sección tiene un carrusel o grupo de imágenes.
  - La galería está enlazada desde el menú principal.

---

## HU4 – Explicación detallada del proceso "¿Cómo funciona?"

**Como** cliente que nunca ha comprado en CustomJacket Studio,  
**quiero** ver una explicación detallada del proceso para diseñar y enviar mi chaqueta,  
**para** entender qué tengo que hacer en cada paso y qué información debo preparar.

- Pantalla: `¿Cómo funciona?`.
- Tipo de mantenimiento: Perfectivo / Preventivo.
- Criterios de aceptación:
  - Se muestran los pasos 1 al 7 alineados con la página de Personalizar.
  - Cada paso tiene una breve descripción.
  - La información de esta página coincide con el flujo real del sitio.

---

## HU5 – Botón flotante de WhatsApp en todo el sitio

**Como** cliente que tiene dudas sobre la personalización de su chaqueta,  
**quiero** ver en todas las páginas un botón flotante de WhatsApp que abra una conversación con un asesor,  
**para** resolver mis preguntas rápidamente sin tener que buscar los datos de contacto.

- Pantallas: Todas (Inicio, Personaliza, Galería, ¿Cómo funciona?, ¿Quiénes somos?, Contacto).
- Tipo de mantenimiento: Perfectivo.
- Criterios de aceptación:
  - El botón flotante de WhatsApp aparece en la esquina inferior derecha de todas las páginas del sitio.
  - Al hacer clic, abre el chat de WhatsApp de la marca.
  - El estilo del botón es consistente en todo el sitio.