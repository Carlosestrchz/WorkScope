# WorkScope

[English](README.en.md) | **Español**

> Conoce cómo es realmente un lugar de trabajo antes de aceptar la vacante.

**WorkScope** es una plataforma social que permite obtener opiniones sobre ambientes laborales, así como dejar reseñas y conectar con compañeros (o ex-compañeros) de trabajo.

![Estado](https://img.shields.io/badge/estado-en%20planeaci%C3%B3n-yellow)
![Licencia](https://img.shields.io/badge/licencia-por%20definir-lightgrey)

---

## Tabla de contenido

- [¿Qué es WorkScope?](#qué-es-workscope)
- [Funcionalidades](#funcionalidades)
- [Cómo funciona el análisis con IA](#cómo-funciona-el-análisis-con-ia)
- [Arquitectura técnica](#arquitectura-técnica)
- [Estado del proyecto y roadmap](#estado-del-proyecto-y-roadmap)
- [Consideraciones legales y de privacidad](#consideraciones-legales-y-de-privacidad)
- [Contribuir](#contribuir)
- [Licencia](#licencia)
- [Autor](#autor)

---

## ¿Qué es WorkScope?

Hoy es común enterarse de las malas prácticas de una empresa **después** de haber aceptado el empleo. WorkScope busca invertir eso: reunir las experiencias reales de quienes ya trabajaron (o trabajan) en un lugar y presentarlas de forma clara, junto con un análisis que las contrasta con la **Ley Federal del Trabajo** de México.

Combina dos ideas:

1. **Red social profesional**, similar a LinkedIn, para mantener el contacto con compañeros de trabajo actuales y anteriores.
2. **Blog de calificaciones de lugares de trabajo**, que es el núcleo del proyecto.

---

## Funcionalidades

### Red social

- Registro e inicio de sesión de usuarios.
- Perfil de usuario con historial de lugares de trabajo.
- Conexión con compañeros y ex-compañeros de trabajo.
- Mensajería instantánea.
- Llamadas de voz.
- Videollamadas.

> La mensajería y las llamadas están disponibles únicamente para usuarios registrados.

### Calificaciones de lugares de trabajo

- Búsqueda de lugares de trabajo.
- Registro de un lugar de trabajo nuevo por parte de cualquier usuario registrado.
- Calificación con un sistema de **1 a 5 "thumbs"**.
- Comentarios sobre lo bueno y lo malo del lugar de trabajo.

### Agente de IA

- Síntesis general de las opiniones publicadas sobre un lugar de trabajo.
- Contraste de esas opiniones con la Ley Federal del Trabajo.
- Identificación de posibles irregularidades para informar a quienes consideran una vacante.

---

## Cómo funciona el análisis con IA

```
Reseñas de usuarios ──► Agente de IA ──► Síntesis general
                            │
                            ▼
              Ley Federal del Trabajo (México)
                            │
                            ▼
        Posibles irregularidades señaladas al usuario
```

1. Los usuarios califican y comentan un lugar de trabajo.
2. El agente reúne y resume lo que se dice.
3. Contrasta esos testimonios con la información legal con la que fue entrenado.
4. Muestra a quien busca la empresa un resumen y las posibles irregularidades detectadas.

> **Aviso:** el análisis del agente es **informativo** y se basa en opiniones de usuarios. **No constituye asesoría legal** ni prueba de que una empresa haya incumplido la ley.

---

## Arquitectura técnica

WorkScope es una **plataforma en línea** con un backend centralizado y dos clientes: web y móvil.

| Capa | Tecnología |
|------|------------|
| Backend | Java + Spring Boot |
| Frontend web | HTML, CSS y JavaScript |
| App móvil | Flutter (Dart) |
| Base de datos | PostgreSQL |

### Por definir

Los siguientes puntos aún no están decididos y se documentarán conforme se resuelvan:

| Área | Decisión pendiente |
|------|--------------------|
| Tiempo real | Mensajería instantánea |
| Llamadas | Voz y video (por ejemplo, WebRTC) |
| IA | Modelo y estrategia de entrenamiento / recuperación sobre la LFT |
| Infraestructura | Despliegue y hosting |
| Autenticación | Registro, sesiones y verificación de usuarios |

---

## Estado del proyecto y roadmap

El proyecto se encuentra en **etapa de planeación**.

- [x] Definir stack principal (Spring Boot, Flutter, web, PostgreSQL)
- [ ] Definir tiempo real, llamadas, IA e infraestructura
- [ ] Diseñar el modelo de datos
- [ ] Registro y autenticación de usuarios
- [ ] Perfiles y conexiones entre usuarios
- [ ] Registro y búsqueda de lugares de trabajo
- [ ] Sistema de calificaciones (1 a 5 thumbs) y comentarios
- [ ] Agente de IA: síntesis de opiniones
- [ ] Agente de IA: contraste con la Ley Federal del Trabajo
- [ ] Mensajería instantánea
- [ ] Llamadas de voz y videollamadas
- [ ] Moderación de contenido
- [ ] Primera versión pública (MVP)

---


## Consideraciones legales y de privacidad

Al tratarse de una plataforma de opiniones sobre empresas y personas, se tienen presentes desde el diseño:

- **Moderación:** mecanismos para reportar y revisar contenido difamatorio, falso o abusivo.
- **Privacidad:** protección de los datos personales de los usuarios conforme a la normativa mexicana aplicable.
- **Anonimato de reseñas:** definir qué tan visibles son los autores de las reseñas para protegerlos de represalias.
- **Responsabilidad del contenido:** términos de uso que aclaren que las reseñas son opiniones de los usuarios.
- **Uso de la IA:** el agente informa, no emite dictámenes legales.

---

## Contribuir

El proyecto está en una fase muy temprana. Si tienes ideas o sugerencias, puedes abrir un [issue](https://github.com/Carlosestrchz/WorkScope/issues).

---

## Licencia

Por definir.

---

## Autor

**Carlos Ignacio Estr...** — [@Carlosestrchz](https://github.com/Carlosestrchz)
