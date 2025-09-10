# 📝 Entregable 1 - CABA Pro  

Esta página contiene toda la información del primer entregable del proyecto **CABA Pro**, incluyendo el logo del equipo, el modelo verbal y los diagramas C4 que representan la arquitectura del sistema.  

---

## 🎨 Logo del Equipo  

<p align="center">
  <img src="https://github.com/user-attachments/assets/6ac64827-df59-4594-bba9-b16b12703f41" 
       alt="Logo del equipo" 
       width="400" 
       style="border-radius: 20px;"/>
</p>


**Identidad del equipo:**  
Nuestro equipo escogió este logo porque simboliza **unicidad y trabajo en conjunto**.  
Somos **tres desarrolladores** con un mismo objetivo: **sacar este proyecto adelante** y entregar una solución eficiente y bien estructurada.

---

## 🗣️ Modelo Verbal - CABA Pro  

**CABA Pro** es un sistema integral de **gestión de arbitraje** desarrollado para la **Asociación CABA de Baloncesto**. Su objetivo es reemplazar los procesos manuales y dispersos (basados en hojas de cálculo, grupos de WhatsApp y llamadas telefónicas) que generan **duplicidad de trabajo, errores frecuentes** y una **comunicación fragmentada**.  

---

### 🎯 Propósito del Sistema  

Con **CABA Pro**, todas las operaciones relacionadas con la **gestión arbitral** se concentran en una única **plataforma web**, robusta y confiable, que permitirá:  

- 📋 **Administración eficiente:** creación y gestión de perfiles de árbitros con sus datos relevantes.  
- 📅 **Programación centralizada:** asignación de partidos y roles específicos para cada encuentro.  
- 💰 **Gestión financiera simplificada:** reportes de liquidación de pagos basados en escalafones y turnos, garantizando **orden** y **transparencia**.  

---

### 👥 Actores Principales  

- **Administrador:**  
  - Crea y gestiona árbitros, partidos y reportes de pago.  
  - Supervisa estadísticas y métricas de desempeño.  

- **Árbitro:**  
  - Accede a su panel personalizado para ver asignaciones.  
  - Acepta o rechaza partidos según disponibilidad.  
  - Consulta su historial y reportes de pago.  

---

### 🔔 Comunicación Centralizada  

El sistema incorpora un **módulo de notificaciones internas** —similar a la campana de notificaciones de aplicaciones modernas— para enviar:  
- 📢 Avisos de nuevas asignaciones  
- ⏰ Recordatorios de partidos  
- ✅ Confirmaciones y actualizaciones  

Así, toda la interacción entre administradores y árbitros se mantiene **dentro de la misma plataforma**.  

---

### 🚀 Beneficios Clave  

- ⚡ **Eficiencia:** elimina la coordinación manual por múltiples canales.  
- 🛡️ **Reducción de errores:** toda la información se valida en un entorno único.  
- 🔍 **Transparencia:** cada asignación, aceptación y liquidación queda registrada.  
- 🗂️ **Historial y trazabilidad:** fácil acceso a reportes y asignaciones pasadas.  
- 📊 **Métricas útiles:** estadísticas sobre árbitros más activos y comprometidos.  

---

### 🏁 Resumen  

**CABA Pro** es el **centro de comunicación y administración** de árbitros de la Asociación CABA de Baloncesto.  
Ofrece **orden, claridad y control** en la gestión arbitral, resolviendo las ineficiencias actuales mediante una plataforma **unificada y moderna**.  


---

## 🏗️ Modelo C4  

A continuación, se presentan los diagramas del **Modelo C4** para entender la arquitectura del sistema en diferentes niveles:  

### 🔹 Nivel 1: Diagrama de Contexto  
Muestra el sistema **CABA Pro** como una única caja central con sus actores principales (Administrador, Árbitro) y sistemas externos. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/7dfa7c9b-f981-434e-985c-c8cbd4264ede" alt="Diagrama de contexto" width="600"/>
</p>


---


### 🔹 Nivel 2: Diagrama de Contenedores  
Representa la arquitectura a alto nivel:   

<p align="center">
  <img src="https://github.com/user-attachments/assets/5b9db778-62c9-4222-81f1-9477471d70ea" alt="Diagrama de contenedores" width="800"/>
</p>

---

### 🔹 Nivel 3: Diagrama de Componentes  
Describe los principales componentes de la aplicación: 

<p align="center">
  <img src="https://github.com/user-attachments/assets/81a629b1-d9b2-4e2b-81f8-ee62aa097490" alt="Diagrama de componentes" width="900"/>
</p>

---

### 🔹 Nivel 4: Diagrama de Clases del Dominio
Muestra las entidades clave y sus relaciones:  

<p align="center">
  <img src="https://github.com/user-attachments/assets/41df6030-9828-4496-a5a4-dd92530a9939" alt="Diagrama de clases" width="900"/>
</p>

---

## ⚙️ Arquitectura MVC

El proyecto sigue el patrón **Modelo - Vista - Controlador (MVC)**:
- **Modelo:** Entidades y repositorios con JPA.
- **Vista:** Plantillas Thymeleaf.
- **Controlador:** Rutas HTTP para usuarios y administradores.
- **Servicios:** Contienen la lógica de negocio. 