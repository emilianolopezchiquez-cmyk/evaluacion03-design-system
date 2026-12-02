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
