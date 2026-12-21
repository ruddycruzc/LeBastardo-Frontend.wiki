# LE BASTARDO | Documentación del proyecto

**Una web con carácter. Un proyecto sin domesticar.**

Bienvenido a la Wiki técnica de **Le Bastardo**.

Este espacio recoge la documentación del desarrollo frontend del proyecto: su arquitectura, configuración, decisiones técnicas, funcionalidades y metodología de trabajo.

El objetivo es que cualquier integrante del equipo pueda entender cómo está construido el proyecto, por qué se han tomado determinadas decisiones y cómo continuar desarrollándolo sin perder contexto.

---

## 01. Sobre el proyecto

Le Bastardo es una plataforma web desarrollada para acompañar la expansión digital de un restaurante especializado en tacos franceses.

El proyecto está realizado por un equipo de tres desarrolladores y busca combinar una experiencia de usuario original con una arquitectura mantenible, escalable y preparada para futuras funcionalidades.

La plataforma se divide en dos grandes áreas:

- **Web pública:** experiencia de navegación, carta, personalización de productos, reservas y pedidos.
- **Panel administrativo:** herramientas internas para gestionar productos, pedidos y disponibilidad.

La identidad visual del restaurante es una parte fundamental del proyecto. El desarrollo debe respetar su estética underground, experimental y atrevida.

## 02. ¿Cómo está organizada esta Wiki?

La documentación se divide en páginas independientes, agrupadas por temática. Cada página aborda un área concreta para que la información sea fácil de localizar, consultar y mantener.

### 00. Visión general

- [01. Visión y objetivos del proyecto](01.-Visión-del-proyecto)
- [02. Alcance y funcionalidades](02.-Alcance-y-funcionalidades)
- [03. Stack tecnológico](03.-Stack-tecnológico)

### 01. Configuración y entorno

- [04. Configuración inicial del entorno](04.-Configuración-del-entorno)
- [05. Instalación y ejecución local](05.-Instalación-y-ejecución-local)
- [06. Dependencias y herramientas](06.-Dependencias-y-herramientas)

### 02. Git y colaboración

- [07. Organización de repositorios](07.-Organización-de-repositorios)
- [08. Flujo de trabajo con Git](08.-Flujo-de-trabajo-Git)
- [09. Ramas y convenciones de commits](09.-Ramas-y-commits)
- [10. Pull Requests y revisiones](10.-Pull-Requests)

### 03. Arquitectura frontend

- [11. Estructura de carpetas](11.-Estructura-de-carpetas)
- [12. Arquitectura de la aplicación](12.-Arquitectura-frontend)
- [13. Core, Shared y Features](13.-Core-Shared-y-Features)
- [14. Separación entre Storefront y Admin](14.-Storefront-y-Admin)

### 04. Navegación y seguridad

- [15. Routing y navegación](15.-Routing-y-navegación)
- [16. Layouts](16.-Layouts)
- [17. Guards e interceptores](17.-Guards-e-interceptores)

### 05. Diseño y estilos

- [18. Identidad visual y diseño](18.-Identidad-visual)
- [19. Sistema de estilos](19.-Sistema-de-estilos)
- [20. Componentes reutilizables](20.-Componentes-reutilizables)
- [21. Animaciones e interacciones](21.-Animaciones)

### 06. Desarrollo y funcionalidades

- [22. Web pública](22.-Web-pública)
- [23. Carta y productos](23.-Carta-y-productos)
- [24. Personalizador de tacos](24.-Personalizador-de-tacos)
- [25. Carrito y checkout](25.-Carrito-y-checkout)
- [26. Reservas](26.-Reservas)
- [27. Panel administrativo](27.-Panel-administrativo)

### 07. Testing y calidad

- [28. Estrategia de testing](28.-Estrategia-de-testing)
- [29. Pruebas unitarias con Vitest](29.-Testing-con-Vitest)
- [30. Pruebas E2E con Playwright](30.-Testing-con-Playwright)
- [31. Calidad, accesibilidad y responsive](31.-Calidad-y-accesibilidad)

### 08. Decisiones y mantenimiento

- [32. Registro de decisiones técnicas](32.-Decisiones-técnicas)
- [33. Problemas conocidos y soluciones](33.-Problemas-y-soluciones)
- [34. Roadmap de desarrollo](34.-Roadmap)
- [35. Guía de mantenimiento](35.-Mantenimiento)

---

## 03. Cómo leer y utilizar la documentación

La Wiki está pensada como una referencia de trabajo para todo el equipo.

Cada página debe seguir, siempre que tenga sentido, una estructura sencilla:

1. **Objetivo:** qué se explica y para qué sirve.
2. **Contexto:** dónde encaja dentro del proyecto.
3. **Implementación:** cómo está configurado o desarrollado.
4. **Justificación:** por qué se ha elegido esa solución.
5. **Ejemplos:** comandos, fragmentos de código o referencias.
6. **Estado:** qué está implementado, pendiente o en revisión.

### Estados de la documentación

- **Implementado:** desarrollado y comprobado en el proyecto.
- **Planificado:** forma parte del alcance, pero todavía no está desarrollado.
- **Pendiente:** documentación o implementación por completar.
- **En revisión:** requiere validación o una decisión del equipo.

No se documentará una funcionalidad como implementada hasta que exista en el código y se haya comprobado.

---

## 04. Criterios de documentación

Para mantener una Wiki útil y coherente:

- Una página debe tratar un tema principal.
- Evitaremos párrafos excesivamente largos.
- Utilizaremos títulos descriptivos y ejemplos prácticos.
- Los comandos se mostrarán en bloques de código.
- Las decisiones técnicas incluirán su justificación.
- Se distinguirá claramente entre lo implementado y lo previsto.
- La documentación se actualizará cuando cambie el código.
- Se evitará repetir información que ya esté explicada en otra página.

**La Wiki debe explicar tanto qué hemos hecho como por qué lo hemos hecho.**

---

## 05. Estado actual del proyecto

El proyecto se encuentra en su fase de preparación y organización inicial.

Ya se ha realizado:

- Configuración inicial de Angular.
- Integración de TypeScript y SCSS.
- Configuración de Tailwind CSS.
- Configuración de Angular SSR.
- Configuración de Vitest.
- Integración de Playwright.
- Organización inicial de carpetas.
- Configuración del repositorio y flujo de ramas.
- Primera validación de compilación y tests unitarios.

La arquitectura y las funcionalidades se documentarán a medida que se implementen y validen.

---

## 06. Equipo de desarrollo

Proyecto desarrollado por tres integrantes.

La documentación es compartida y debe servir como referencia común para facilitar la colaboración, mantener la coherencia técnica y permitir que cualquier integrante pueda continuar el trabajo de otro.

---

**LE BASTARDO**

*Tres desarrolladores. Una identidad que no se domestica.*