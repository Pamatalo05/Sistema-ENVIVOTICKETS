# 🎟️ EnVivoTickets - Sistema de Gestión de Eventos

**Descripción:**  
EnVivoTickets es una plataforma web diseñada para gestionar eventos, registrar asistentes y vender entradas en línea. El sistema aplica varios patrones de diseño de software para garantizar escalabilidad, mantenimiento y facilidad de uso.

**Estado:** 🟢 En desarrollo  
**Tipo de proyecto:** Colaboración grupal durante la carrera  

---

## 👥 Integrantes
- Paulo Marcelo Tapia Loor  
- Christian Javier Macias Mendoza  
- Roberto Carlos Barrios Ureta  

---

## 🛠️ Tecnologías Utilizadas

| Tecnología / Herramienta | Descripción | Uso en el proyecto |
|--------------------------|------------|------------------|
| ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white) Java | Lenguaje de programación principal | Desarrollo de la lógica de negocio y objetos |
| ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=for-the-badge&logo=junit5&logoColor=white) JUnit | Framework de pruebas unitarias | Validación de métodos y clases |
| ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) HTML | Interfaz web | Creación de páginas y elementos del front-end |
| ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) Git | Control de versiones | Seguimiento de cambios en el proyecto |
| ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) GitHub | Gestión de repositorios remotos | Coordinación y colaboración en grupo |
| ![GitHub Desktop](https://img.shields.io/badge/GitHub_Desktop-000000?style=for-the-badge&logo=github&logoColor=white) GitHub Desktop | Gestión visual de repositorios | Manejo de commits y sincronización con GitHub |

---

## 🏗️ Patrones de Diseño Implementados

### 🎨 Patron Decorator
Se utiliza para agregar nuevas funcionalidades a un objeto existente sin modificar su estructura interna.  
- Ejemplo: agregar **bebidas** o **alimento** extra a los tickets de los eventos.

### 👁️ Patron Observer
Se utiliza para notificar a los objetos que dependen de otro objeto cuando este cambia.  
- Ejemplo: cuando se agrega una nueva característica a un evento, se notifica a los clientes que han adquirido tickets para ese evento.

### 🏛️ Patron Facade
Se utiliza para proporcionar una interfaz simplificada a un sistema complejo.  
- Ejemplo: la clase `Facade` permite que los clientes interactúen con la clase `Evento` de manera sencilla, agregando o eliminando características sin manejar la lógica interna compleja.

### 🏭 Patron Factory Method
Se utiliza para crear objetos sin especificar la clase concreta que se utilizará.  
- Ejemplo: `TicketFactory` permite crear tickets de diferentes categorías (**VIP**, **Platea**, **Balcón**) sin que el cliente tenga que instanciar directamente la clase concreta.

---

> ⚠️ Nota: Este proyecto fue desarrollado como colaboración grupal durante la carrera de Ciencias de la Computación en ESPOL.
