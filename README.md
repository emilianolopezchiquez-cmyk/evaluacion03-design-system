# DS-SaludTec · Sistema de Diseño

![Figma](https://img.shields.io/badge/Figma-Design_System-F24E1E?logo=figma&logoColor=white)
![WCAG](https://img.shields.io/badge/WCAG_2.2-AA_Compliant-008763)
![DTCG](https://img.shields.io/badge/Tokens-DTCG_2025.10-1558B0)

Sistema de diseño modular para la aplicación de reserva de citas médicas **SaludTec**, construido con variables nativas de Figma, tokens semánticos con alias y componentes accesibles bajo estándares WCAG 2.2 AA.

🔗 **[Ver archivo en Figma (Solo lectura)](https://www.figma.com/design/mffJAxIRPHWwbpfOlPiDek/DS-Lopez-Eval03?node-id=41-171&t=N2V8SPSuNGELxxHc-1)**

## Tabla de contenidos
- [1. Fundamentos y Design Tokens (P1)](#1-fundamentos-y-design-tokens-p1)
- [2. Tipografía, Espaciado y Button (P2)](#2-tipografía-espaciado-y-button-p2)
- [3. Input, Card y Pantalla de prueba (P3)](#3-input-card-y-pantalla-de-prueba-p3)
- [4. Especificación DTCG y Arquitectura (P4)](#4-especificación-dtcg-y-arquitectura-p4)
- [5. Bitácora de uso crítico de IA](#5-bitácora-de-uso-crítico-de-ia)
- [6. Checklist de verificación](#6-checklist-de-verificación)
- [7. Conclusión](#7-conclusión)

---

## 1. Fundamentos y Design Tokens (P1)
![Primitives](img/p1-primitives.png)
![Tokens](img/p2-tokens.png)
![Prueba](img/p3-prueba1.png)
![Prueba](img/p4-prueba1.1.png)
![Fundamentos](img/p5-fundamentos.png)
![Justificacion](img/p6-justificacion.png)

## 2. Tipografía, Espaciado y Button (P2)
![Radius](img/p7-radius.png)
![Space](img/p8-space.png)
![Estilos](img/p9-estilos.png)
![Button](img/p10-button.png)
![PruebaAL](img/p11-pruebaAL.png)

## 3. Input, Card y Pantalla de prueba (P3)
![Input](img/p12-input.png)
![Card](img/p13-card.png)
![PantallaPrueba](img/p14-pantallaprueba.png)
![PruebaAnidamiento](img/p15-pruebaanidamiento1.png)
![PruebaAnidamiento](img/p16-pruebaanidamiento2.png)

---

## 4. Especificación DTCG y Arquitectura (P4)

### Conceptos de Design Tokens Format Module 2025.10

| Concepto | Cómo lo define la especificación | Ejemplo de mi archivo (`tokens.json`) |
| :--- | :--- | :--- |
| **Grupo** | Objeto JSON que agrupa tokens relacionados jerárquicamente sin tener la propiedad `$value` propia | `"color": { "bg": { ... } }` |
| **`$value`** | Propiedad obligatoria que contiene el valor concreto del token o una referencia a otro token | `"$value": "#1558B0"` |
| **`$type`** | Propiedad que declara el tipo de dato del token (`color`, `dimension`, etc.) para su validación | `"$type": "color"` |
| **`$description`** | Propiedad opcional en texto plano que documenta el propósito o uso previsto del token | `"$description": "Fondo de acción principal"` |
| **Alias** | Referencia dinámica al `$value` de otro token mediante la ruta separada por puntos entre llaves | `"$value": "{primitives.blue.700}"` |

### Arquitectura del Sistema

```mermaid
flowchart LR
    P[Primitives] --> T[Tokens Semánticos]
    T --> B[Component: Button]
    T --> I[Component: Input]
    T --> C[Component: Card]
    B --> C
    B --> S[Pantalla: Reservar cita]
    I --> S
    C --> S
```
## 5. Bitácora de uso crítico de IA

| # | Pregunta | IA usada | ¿Qué propuso la IA? | Decisión | ¿Por qué? |
| - | -------- | -------- | ------------------- | :------: | --------- |
| 1 | P1 | Gemini | Mantener el azul `#2B7BD6` del prototipo original para botones con texto blanco | Rechazó | Al verificar en WebAIM Contrast Checker dio **4.27:1**, por debajo del umbral 4.5:1 de WCAG 1.4.3; se reemplazó por `#1558B0` (6.82:1). |
| 2 | P1 | Gemini | Usar `#595959` para textos secundarios y `#8C8C8C` para bordes sobre fondo blanco | Aceptó | Se comprobó en WebAIM que `#595959` logra **7.00:1** (≥ 4.5:1) y `#8C8C8C` alcanza **3.38:1** (≥ 3.0:1 para elementos no textuales). |
| 3 | P2 | Gemini | Configurar el componente `Button` con Auto Layout en `Hug contents` y alto fijo de `44 px` | Aceptó | Se verificó en Figma que `Hug contents` adapta el ancho a textos largos sin recortes y `44 px` supera el mínimo de `24 × 24 px` (WCAG 2.5.8). |
| 4 | P2 | Gemini | Nombrar el tercer estado de interacción del botón como `Pressed` | Corrigió | Se contrastó con la guía de la evaluación y se renombró a `Focus` en el panel de variantes de Figma agregando un anillo de `2 px` (`color/border/focus`). |
| 5 | P3 | Gemini | Implementar "con ícono / sin ícono" como propiedad `Boolean` y `Layout` de Card como `Variante` | Aceptó | Se comprobó en el panel de propiedades de Figma que el boolean evita duplicar el set de 12 a 24 variantes, mientras que `Layout` cambia la dirección del Auto Layout. |
| 6 | P3 | Gemini | Revisar contraste en la pantalla `Reservar cita` | Corrigió | Al auditar la pantalla manualmente se detectó que una instancia tenía el botón final anidado dentro de una Card y que faltaba verificar el estado Error sin depender solo del color (WCAG 1.4.1). |

## 6. Checklist de verificación

- [x] **Inventario y contrastes (P1):** Paleta auditada en WebAIM cumpliendo ≥ 4.5:1 en texto y ≥ 3:1 en bordes.
- [x] **Colecciones con alias (P1):** `Primitives` y `Tokens` creadas sin valores hexadecimales directos en tokens semánticos.
- [x] **Escala tipográfica y espaciado (P2):** 8 estilos de texto modulares (base 16 px, razón 1.25), `Spacing` (`4` a `48`) y `Radius` (`sm`, `md`, `lg`).
- [x] **Componente Button (P2):** 12 variantes (`Primary`, `Secondary`, `Ghost` × `Default`, `Hover`, `Focus`, `Disabled`) con Auto Layout y alto `44 px`.
- [x] **Componente Input (P3):** 5 estados accesibles con mensaje descriptivo e ícono en `Error` (WCAG 1.4.1).
- [x] **Componente Card (P3):** 2 layouts (`Vertical`, `Horizontal`), propiedades booleanas e instancias anidadas de `Button`.
- [x] **Pantalla Reservar cita (P3):** Construida al 100% con instancias y verificada en *Selection colors* sin colores sueltos.
- [x] **Documentación y JSON (P4):** Archivo `tokens/tokens.json` válido bajo formato DTCG 2025.10 y repositorio documentado.

---

## 7. Conclusión

Durante el desarrollo del sistema de diseño **DS-SaludTec**, las decisiones arquitectónicas clave fueron tomadas mediante criterio técnico y verificación empírica más allá de las sugerencias iniciales de la IA. La separación estricta entre **primitivos y tokens semánticos con alias** permitió desacoplar la intención visual de los valores hexadecimales, asegurando escalabilidad ante cambios de marca o futuros modos oscuros. Asimismo, configurar el componente `Button` con **Auto Layout (`Hug contents`)** en lugar de dimensiones fijas eliminó el truncamiento de etiquetas largas, y elegir una propiedad **Boolean** para el ícono evitó una explosión combinatoria de 24 variantes innecesarias, reservando las **variantes** únicamente para cambios estructurales como el `Layout` de `Card`. Por otro lado, la prueba de desacoplamiento (*Detach instance*) demostró por qué mantener intacta la jerarquía de componentes anidados preserva la única fuente de verdad del sistema, mientras que el diseño del estado `Error` en `Input` combinando borde, ícono y texto garantizó el cumplimiento de **WCAG 1.4.1** sin depender exclusivamente del color.

Al auditar las propuestas de la IA con herramientas oficiales, se detectaron errores críticos como mantener colores con contraste insuficiente (`#2B7BD6` con 4.27:1 en WebAIM) o denominar `Pressed` al estado `Focus`, los cuales fueron corregidos contrastando contra la especificación WCAG y el panel de propiedades de Figma. En conclusión, la IA resultó muy útil para acelerar la estructuración de tablas, plantillas JSON y documentación en Markdown, pero no sustituye la validación manual en el lienzo ni las pruebas reales de accesibilidad y comportamiento responsivo.