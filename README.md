# Tema Premium de Tiendanube (Mejora por Google AI)

Este repositorio contiene el **Base Theme** de Tiendanube con mejoras de diseño premium, estilizado moderno y animaciones avanzadas integradas directamente.

## Mejoras de Diseño Aplicadas

Hemos optimizado el archivo `static/css/style-colors.scss.tpl` con las siguientes características:
- **Transición de Carga**: Animación suave de aparición (`FadeIn`) al cargar cualquier página.
- **Tarjetas de Producto Premium**:
  - Bordes sutiles y esquinas redondeadas modernas (`border-radius: 16px`).
  - Sombra difusa y elevación interactiva al posicionar el cursor (`hover translateY`).
  - Efecto de zoom suave sobre la imagen del producto.
- **Tipografía y Estilo Visual**:
  - Jerarquía visual mejorada para nombres y precios de productos.
  - El precio en descuento resalta con los colores de acento configurados.
- **Botones Modernizados**:
  - Botones con bordes más redondeados (`border-radius: 10px`), textos en minúscula estilizada y efectos de elevación/sombra dinámicos.
  - Gradiente en el botón de compra principal para un aspecto más premium.
- **Navegación / Header**:
  - Efecto **Glassmorphism** (fondo translúcido con desenfoque de fondo `backdrop-filter`) para los encabezados claros y oscuros.

---

## Cómo Instalar y Vincular el Tema a tu Tiendanube

Tiendanube permite sincronizar tu diseño directamente desde un repositorio de **GitHub**. Para hacerlo, sigue estos pasos:

### 1. Crear tu Repositorio en GitHub
1. Ve a tu cuenta de [GitHub](https://github.com/) y crea un repositorio nuevo llamado, por ejemplo, `mi-tiendanube-premium`.
2. Copia la URL de clonación de tu repositorio (tipo `https://github.com/tu-usuario/mi-tiendanube-premium.git`).

### 2. Configurar la URL de tu repositorio localmente
Desde la terminal en el directorio del proyecto, cambia el origen remoto al tuyo y sube el código:

```powershell
# Cambiar la dirección remota por la de tu nuevo repositorio
git remote set-url origin https://github.com/tu-usuario/mi-tiendanube-premium.git

# Subir los archivos actualizados
git add .
git commit -m "Upgrade: Diseño Premium por Antigravity IDE"
git branch -M main
git push -u origin main
```

### 3. Vincular con tu Tiendanube
1. Ingresa a tu [Administrador de Tiendanube](https://admin.tiendanube.com).
2. Ve a **Mi Tiendanube** > **Diseño** > **Diseños borradores** (o en la sección de desarrolladores de temas si estás usando una cuenta de partner).
3. Selecciona la opción de **Vincular con GitHub**.
4. Autoriza la cuenta de GitHub y selecciona tu repositorio `mi-tiendanube-premium`.
5. ¡Listo! Tiendanube sincronizará automáticamente cualquier cambio que subas a este repositorio y podrás previsualizar o activar tu diseño premium.
