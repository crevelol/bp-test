# ADR-012 — Framework móvil: Flutter (vs React Native)

| Campo | Valor |
|-------|--------|
| **Estado** | Aceptada |
| **Ámbito** | Frontend móvil (enunciado §4) |
| **Decisión** | App móvil en **Flutter**. Alternativa evaluada: **React Native**. SPA permanece en React. |

### Comparación (2 opciones pedidas por el enunciado)

| Opción | Justificación |
|--------|---------------|
| **Flutter** (elección) | Un solo codebase (Dart) iOS/Android, alto rendimiento, UI consistente, buen soporte de biometría local y secure storage (Keychain/Keystore). |
| **React Native** (alternativa) | Reutiliza talento JS/TS alineado con la SPA React; ecosistema maduro. |

### Consecuencia en diagramas

C2 muestra el contenedor `App Movil [Container: Flutter]`.
