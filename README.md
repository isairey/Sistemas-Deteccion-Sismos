# 🌍 Sistema de Detección de Sismos

Aplicación web desarrollada con **Laravel (PHP)** para la detección, monitoreo y visualización de actividad sísmica en tiempo real, permitiendo gestionar y analizar información de eventos sísmicos de manera eficiente.

---

## 📌 Descripción

El **Sistema de Detección de Sismos** es una plataforma que permite registrar, consultar y visualizar datos relacionados con movimientos telúricos. Está diseñado para centralizar información sísmica y facilitar su análisis mediante una interfaz clara y estructurada.

El sistema puede integrarse con fuentes externas de datos sísmicos o sensores para obtener información en tiempo real.

---

## 🚀 Características

- 🌍 Monitoreo de actividad sísmica
- 📍 Registro de ubicación de sismos
- 📊 Visualización de magnitud, profundidad y fecha
- 🔍 Búsqueda y filtrado de eventos
- 🔐 Sistema de autenticación de usuarios
- 📡 Integración con APIs externas (opcional)
- 📈 Panel de administración

---

## 🛠️ Tecnologías utilizadas

- **Laravel** → Framework PHP  
- **PHP** → Lógica del servidor  
- **MySQL** → Base de datos  
- **HTML5** → Estructura  
- **CSS3** → Diseño  
- **JavaScript** → Interactividad  

---

## 📂 Estructura del proyecto

```
sistema-sismos/
│
├── 📁 app/
│ ├── 📁 Models/
│ ├── 📁 Http/Controllers/
├── 📁 resources/
│ ├── 📁 views/
│ ├── 📁 js/
│ ├── 📁 css/
├── 📁 routes/
│ └── web.php
├── 📁 database/
│ ├── 📁 migrations/
├── 📁 public/
├── .env
└── README.md
```

---

## ⚙️ Requisitos

- PHP 7.4 o superior  
- Composer  
- MySQL  
- Servidor local (XAMPP, Laragon, etc.)

---

## 🔧 Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/isairey/Sistemas-Deteccion-Sismos.git
```
Acceder al proyecto:
```
cd Sistemas-Deteccion-Sismos
```
Instalar dependencias:
```
composer install
```
Configurar entorno:
```
cp .env.example .env
```
Generar clave:
```
php artisan key:generate
Configurar base de datos en .env
```
Ejecutar migraciones:
```
php artisan migrate
```
---

## ▶️ Ejecución
```
php artisan serve
```
Abrir en navegador:
```
http://127.0.0.1:8000
```
---
## 💡 Funcionamiento

El sistema permite:

- Registrar eventos sísmicos
- Consultar información detallada
- Visualizar datos organizados
- Integrar datos en tiempo real desde APIs externas

---
## 🎨 Interfaz

- Diseño limpio y estructurado
- Navegación intuitiva
- Panel administrativo funcional

---
## 📈 Mejoras futuras

- 🗺️ Integración con mapas interactivos
- 🔔 Alertas en tiempo real
- 📊 Gráficas y estadísticas
- 📱 Versión móvil
- ☁️ Despliegue en la nube
- 🤝 Contribuciones

Las contribuciones son bienvenidas:
```
Fork del proyecto
Crear una rama (feature/nueva-funcionalidad)
Commit de cambios
Pull Request
```
---

## 📄 Licencia

Este proyecto está bajo licencia MIT.

---

## 👨‍💻 Autor

Desarrollado por **Isai Reyes Peña**
