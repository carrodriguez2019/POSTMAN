# API Testing Starter Project

Este proyecto documenta mis primeros pasos interacturando con APIs utilizando Postman, realizando peticiones tipo REST y validando respuestas.

---

## 🛠️ Tecnologías y Herramientas

- **Pruebas de API**:  
  ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)  
  ![REST API](https://img.shields.io/badge/REST--API-005571?style=flat-square&logo=google-cloud&logoColor=white)

- **Entorno de Pruebas**:  
  ![JSONPlaceholder](https://img.shields.io/badge/JSONPlaceholder-Mock--API-5e6061?style=flat-square)

- **Control de Versiones**:  
  ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)  
  ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

- **Documentación**:  
  ![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white)

- **Metodologías**:  
  ![Manual Testing](https://img.shields.io/badge/-Manual%20Testing-blue) 
  ![API Testing](https://img.shields.io/badge/-API%20Testing-orange) 
  ![HTTP Status Codes](https://img.shields.io/badge/-HTTP%20Status%20Codes-blueviolet) 
  
 ---
 
## 📁 Estructura del Repositorio

```text
api-testing-starter/
├── collections/        # Archivo JSON de la colección de Postman
├── screenshots/        # Evidencias de pruebas y diagramas
└── README.md           # Documentación técnica
```
---

## 📋 Conceptos Aplicados

**¿Qué es una API?**
Una API (Application Programming Interface) es un conjunto de reglas que permite que dos aplicaciones se comuniquen entre sí. Actúa como un intermediario o "mesero": el cliente hace un pedido (request), la API lo lleva al servidor y luego trae la respuesta al cliente.

**¿Qué es un Status Code?**
Los codigos de estado HTTP son respuestas estandarizadas del servidor que indican si una petición se completo con éxito o no. Se dividen en categorías:

- **2xx (Success)**: Todo salió bien (ej. 200 OK).
- **4xx (Client Error)**: El error está en la petición del usuario (ej. 404 Not Found).
- **5xx (Server Error)**: El servidor falló al procesar una petición válida (ej. 500 Internal Server Error).

---

## 🛠️ Ejecución del Proyecto
1. Importa la coleccion ubicada en /collections.
2. Ejecuta el request **Get single post by ID**

---

## 📸 Evidencia de Ejecución

**Captura de Pantalla del Request:**

Aquí se muestra el request:
![Respuesta](screenshoots/get.png)

**Captura de Pantalla del Response:**

Aquí se muestra la respuesta exitosa (200 OK) de la API:

![Respuesta](screenshoots/body.png)

**Flujo de Comunicación de la API**

Para este proyecto, el flujo de datos sigue el modelo estándar de petición-respuesta HTTP:

![Diagrama de flujo de la API](screenshoots/flujo-api.png)

---
