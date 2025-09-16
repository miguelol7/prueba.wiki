# 2. Descripción General

---

## 2.1 Perspectiva del Producto
**carrreteras** es un sistema de información vial que integra programación, estructuras de datos y técnicas de inteligencia artificial para mejorar la movilidad en el departamento de un pueblo.  

El producto ofrece:
- Reportes en tiempo real de eventos que afectan la circulación: derrumbes, accidentes, retenes de tránsito, retenes de policía, obras en la vía y manifestaciones.  
- Algoritmos que calculan rutas alternas seguras y eficientes.  
- Notificaciones instantáneas a los usuarios cercanos al evento.  
- Predicción de riesgos viales con base en factores como clima, historial de cierres y congestión.  

El sistema se presenta como una aplicación **móvil con soporte en la nube**, accesible desde dispositivos Android o iOS, con un backend escalable que maneja la información de eventos y rutas.  

---

## 2.2 Funciones del Producto
Las principales funciones de **carreteras** son:  

- **Registro y autenticación de usuarios.**  
- **Reporte de eventos viales en tiempo real** (derrumbes, accidentes, retenes, obras).  
- **Visualización de mapa interactivo** con cierres y rutas disponibles.  
- **Cálculo de ruta óptima** considerando peso en grafos (tiempo, distancia, congestión).  
- **Notificaciones instantáneas** de nuevos eventos (Observer Pattern).  
- **Historial de eventos** recientes en la zona.  
- **Predicción de riesgos viales** mediante modelos de IA.  

---

## 2.3 Clases de Usuarios
El sistema contempla diferentes tipos de usuarios:  

- **Conductores particulares:** reciben notificaciones y rutas alternas.  
- **Transportadores (público y de carga):** optimizan rutas de logística y entregas.  
- **Autoridades viales y de policía:** acceden a reportes para coordinar mejor la gestión del tráfico y seguridad.  

---

## 2.4 Entorno Operativo
Para el funcionamiento del sistema se requiere:  

- **Dispositivo móvil** con GPS habilitado y conexión a internet.  
- **Backend** desplegado en la nube (ej. AWS, Heroku o similar).  
- **Base de datos** para almacenamiento de eventos y usuarios.  
- **API de mapas** (Google Maps, OpenStreetMap).  

Restricciones y condiciones:  
- La precisión depende de la conexión a internet y la cobertura de GPS.  
- La exactitud de los reportes depende de la colaboración de los usuarios y el registro de eventos.  
- El sistema funciona como prototipo en un pueblo, con posibilidad de escalar a otras regiones.  
