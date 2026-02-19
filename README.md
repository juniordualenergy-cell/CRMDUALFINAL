# CRM DUAL ENERGY

Sistema de gestión de clientes solares para DUAL ENERGY - Consultores energéticos.

## 🚀 Despliegue

### Opción 1: Servidor Web Estático (Recomendado)

Sube el contenido de la carpeta `dist/` a cualquier servidor web estático:

- **Apache**: Copiar a `/var/www/html/`
- **Nginx**: Copiar a `/usr/share/nginx/html/`
- **cPanel**: Subir vía File Manager a `public_html/`
- **FTP**: Subir todos los archivos de `dist/` a tu hosting

### Opción 2: Vercel (Gratuito)

1. Crea una cuenta en [vercel.com](https://vercel.com)
2. Instala Vercel CLI: `npm i -g vercel`
3. En la carpeta `dist/`, ejecuta: `vercel --prod`

### Opción 3: Netlify (Gratuito)

1. Crea una cuenta en [netlify.com](https://netlify.com)
2. Arrastra la carpeta `dist/` a la interfaz de Netlify

## 📋 Credenciales de Prueba

| Rol | Email | Contraseña |
|-----|-------|------------|
| **Administrador** | `admin@duaenergy.com` | `admin123` |
| **Colaborador** | `colab@duaenergy.com` | `colab123` |

## ✨ Funcionalidades

- **Gestión de Clientes**: PPA, Comunidad Solar, Adheridos Solar
- **Etapas de Seguimiento**: 10 etapas personalizables con notificaciones
- **Documentos**: Subida y gestión de documentos por cliente
- **Observaciones**: Notas por etapa del proyecto
- **Exportación**: Excel y CSV
- **Roles**: Administrador y Colaborador
- **Filtro por Colaborador**: Solo visible para administradores

## 📁 Estructura del Proyecto

```
dist/
├── index.html          # Página principal
├── logo-dual-energy.png # Logo de la empresa
└── assets/
    ├── index-*.js      # JavaScript compilado
    └── index-*.css     # CSS compilado
```

## ⚠️ Notas Importantes

- Los datos se guardan en el **localStorage** del navegador
- Cada dispositivo/navegador tiene su propia copia de datos
- Para persistencia en la nube, se recomienda conectar a Firebase o backend propio

## 🛠️ Desarrollo

Si necesitas modificar el código:

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Construir para producción
npm run build
```

---

**DUAL ENERGY** - Consultores energéticos
