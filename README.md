# 🏗️ Sumaq-CALIDAD
### Aseguramiento de la Calidad y Pruebas de Software bajo ISO/IEC 25010
**Sistema de Gestión de Cobranzas y Facturación de Proyectos Inmobiliarios — SUMAQ PROJECTS S.A.C.**

![Estado CI](https://github.com/giancarlojp-dev/Sumaq-CALIDAD/actions/workflows/ci.yml/badge.svg)
![Next.js](https://img.shields.io/badge/Next.js-App%20Router-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-DB-336791)
![Calidad](https://img.shields.io/badge/ISO%2FIEC-25010-green)

> Producto Formativo (LRPD) de la asignatura **Calidad y Pruebas de Software** — Ciclo IX, Ingeniería de Sistemas, Universidad Privada San Juan Bautista (UPSJB), Filial Chincha, 2026.

---

## 📑 Tabla de contenido
1. [Descripción y contexto](#-descripción-y-contexto)
2. [Alcance](#-alcance)
3. [Estado del proyecto](#-estado-del-proyecto)
4. [Stack tecnológico](#-stack-tecnológico)
5. [Modelo de calidad ISO/IEC 25010](#-modelo-de-calidad-isoiec-25010)
6. [Calidad del proceso (CMMI / ISO 15504)](#-calidad-del-proceso-cmmi--isoiec-15504-spice)
7. [Estrategia de pruebas](#-estrategia-de-pruebas)
8. [Casos de prueba](#-casos-de-prueba)
9. [Pipeline CI/CD](#-pipeline-cicd)
10. [Métricas y criterios de aceptación](#-métricas-y-criterios-de-aceptación)
11. [Gestión del proyecto y flujo de trabajo](#-gestión-del-proyecto-y-flujo-de-trabajo)
12. [Instalación y ejecución](#-instalación-y-ejecución)
13. [Estructura del repositorio](#-estructura-del-repositorio)
14. [Calidad 4.0 (uso de IA)](#-calidad-40-uso-de-ia)
15. [Ética profesional](#-ética-profesional)
16. [Cronograma de entregables](#-cronograma-de-entregables)
17. [Equipo](#-equipo)
18. [Referencias](#-referencias)

---

## 📌 Descripción y contexto

**SUMAQ PROJECTS S.A.C.** es una empresa de gestión inmobiliaria y saneamiento físico-legal en la provincia de Cañete. Ya digitalizó el control de tareas y asistencia con la plataforma *Sumaq Workflow*, pero la **gestión de cobranzas y facturación** de sus proyectos inmobiliarios sigue dependiendo de hojas de cálculo, comprobantes físicos y mensajería informal.

Esto genera riesgos concretos:

- Inexactitud en el cálculo de cuotas, moras y saldos.
- Falta de trazabilidad de los pagos.
- Dificultad para auditar el estado financiero de cada expediente.

Este repositorio contiene el **backend (API REST) del módulo de Cobranzas y Facturación** y, sobre todo, el **plan de aseguramiento de calidad** que lo valida: pruebas unitarias, de integración y de sistema, análisis estático y un pipeline de CI/CD con pruebas de regresión.

**Pregunta de investigación:** ¿de qué manera el diseño de un backend bajo ISO/IEC 25010 y la ejecución de un plan de pruebas riguroso permiten asegurar la exactitud, seguridad y confiabilidad del sistema de cobranzas y facturación de SUMAQ PROJECTS S.A.C. en 2026?

### Objetivo general
Evaluar y validar la calidad del backend del Sistema de Gestión de Cobranzas y Facturación mediante ISO/IEC 25010, asegurando un servicio robusto, seguro y con lógica de negocio confiable.

### Objetivos específicos
1. Diagnosticar y seleccionar las características de ISO/IEC 25010 aplicables al dominio, priorizando adecuación funcional, fiabilidad, seguridad y mantenibilidad.
2. Diseñar y ejecutar un plan de pruebas unitarias y de integración sobre los endpoints críticos de facturación y pagos.
3. Implementar un pipeline de CI/CD que automatice las pruebas de regresión y el análisis estático de código.

---

## 🎯 Alcance

| Dentro del alcance | Fuera del alcance |
|---|---|
| API REST: autenticación y roles, cuotas, facturas, pagos, cálculo de mora, reportes de morosidad | Interfaz gráfica propia del módulo |
| Pruebas unitarias, de integración y de sistema | Integración con SUNAT o pasarelas de pago reales |
| Análisis estático y pipeline CI/CD | Pruebas con datos reales de clientes (confidencialidad) |
| Documentación OpenAPI/Swagger | Compatibilidad, portabilidad y *safety* (ISO/IEC 25010) |

**Limitaciones:** plazo de tres meses, alcance acotado a backend y uso exclusivo de **datos simulados**.

---

## 🚦 Estado del proyecto

| Componente | Estado |
|---|---|
| Capítulos I–III del informe (Entrega 2) | ✅ Entregado |
| Prueba de concepto `calcularMora` (8 casos, Jest) | 🟡 Documentada en el Anexo A del informe; pendiente de versionar en el repo |
| Base de código (Next.js + Prisma + autenticación) | ✅ Presente |
| Módulo Cobranzas y Facturación (API) | ⬜ Pendiente |
| Esquema Prisma de cobranzas | ⬜ Pendiente |
| Suite Jest (unitarias) | ⬜ Pendiente |
| Pruebas de integración | ⬜ Pendiente |
| Colección Postman/Newman (sistema) | ⬜ Pendiente |
| Pipeline GitHub Actions (`ci.yml`) | ⬜ Pendiente |
| Documentación OpenAPI/Swagger | ⬜ Pendiente |
| Capítulos IV–VI del informe | ⬜ En elaboración |

> Leyenda: ✅ listo · 🟡 parcial · ⬜ pendiente. Este cuadro se actualiza al cerrar cada tarea en el tablero del proyecto.

---

## 🧰 Stack tecnológico

| Capa | Tecnología |
|---|---|
| Framework | Next.js (App Router) — endpoints como *Route Handlers* en `/api` |
| Lenguaje | TypeScript |
| Base de datos / ORM | PostgreSQL + Prisma |
| Autenticación | NextAuth |
| Pruebas unitarias | Jest |
| Pruebas de integración | Supertest (o `node-mocks-http` sobre los handlers) |
| Pruebas de sistema | Postman / Newman |
| Análisis estático | ESLint |
| Documentación API | Swagger / OpenAPI |
| CI/CD | GitHub Actions |
| Gestión del trabajo | GitHub Projects + Issues + Pull Requests |

---

## 📐 Modelo de calidad ISO/IEC 25010

Se evaluó el **producto** con ISO/IEC 25010:2023 y se priorizaron seis características según el riesgo del negocio.

| Característica | ¿Se evalúa? | Aplicación al backend | Métrica asociada |
|---|---|---|---|
| Adecuación funcional | ✅ Alta | Exactitud en cuotas, moras, saldos y comprobantes | % de casos funcionales aprobados |
| Seguridad | ✅ Alta | Autenticación, RBAC, comprobantes inmutables | % de endpoints con control de acceso validado |
| Fiabilidad | ✅ Alta | Sin pérdida ni duplicidad de pagos | Errores críticos por mes |
| Mantenibilidad | ✅ Media | Código modular, cobertura y baja complejidad | Cobertura y complejidad ciclomática |
| Eficiencia de desempeño | ✅ Media | Consultas frecuentes del área administrativa | Tiempo de respuesta ≤ 1.5 s |
| Usabilidad (para API) | ✅ Media | Endpoints coherentes, errores claros, OpenAPI | % de endpoints documentados |
| Compatibilidad | ❌ | Sin integraciones externas en esta fase | — |
| Portabilidad | ❌ | Un solo entorno de despliegue | — |
| Seguridad operacional (*safety*) | ❌ | No controla procesos físicos | — |

---

## 🧭 Calidad del proceso (CMMI / ISO/IEC 15504 SPICE)

Además del producto, se evaluó la **madurez del proceso del propio equipo**. CMMI mide la organización completa (representación escalonada, niveles 1–5); SPICE mide cada proceso por separado (capacidad 0–5).

| Proceso | Nivel actual | Nivel objetivo (LRPD 03) |
|---|---|---|
| Gestión de requisitos | 1 – Ejecutado | 2 – Gestionado |
| Gestión de configuración | 1 – Ejecutado | 3 – Establecido |
| Gestión de pruebas | 2 – Gestionado | 3 – Establecido |
| Verificación y validación | 1 – Ejecutado | 2 – Gestionado |
| Integración y despliegue | 0 – Incompleto | 2 – Gestionado |

**Conclusión del diagnóstico:** el equipo está en nivel 1 de CMMI. La mejora más rentable es llegar al nivel 2: planificar, versionar y automatizar.

---

## 🧪 Estrategia de pruebas

Se aplica la **pirámide de pruebas**: muchas pruebas unitarias rápidas en la base y pocas de extremo a extremo en la cima.

| Nivel | Qué se verifica | Herramienta | Técnica |
|---|---|---|---|
| Unitarias | Reglas de negocio puras (mora, saldo, estado de factura) | Jest | Caja blanca, partición de equivalencia |
| Integración | Endpoints + base de datos PostgreSQL | Supertest | Caja negra |
| Sistema | Flujos completos (cuota → factura → pago → cierre) | Postman / Newman | Caja negra por escenarios |
| Aceptación | Contrato del API y criterios del área administrativa | Swagger / OpenAPI | Revisión contra requisitos |

**Criterios de entrada:** código integrado en `develop`, entorno de pruebas disponible y datos simulados cargados.

**Criterios de salida (ciclo aprobado):**
- 100 % de casos críticos aprobados.
- Cobertura de código ≥ 80 %.
- Sin defectos críticos abiertos.
- Endpoints críticos con respuesta ≤ 1.5 s.

**Clasificación de defectos:** crítico (bloquea la entrega), mayor y menor. Todo hallazgo se registra como *Issue* con pasos para reproducir, severidad y evidencia.

### Riesgos principales

| ID | Riesgo | Prob. | Impacto | Respuesta |
|---|---|---|---|---|
| R1 | Error en el cálculo de mora o saldos | Media | Alto | Pruebas unitarias con valores límite en cada cambio |
| R2 | Acceso indebido a comprobantes | Baja | Alto | Pruebas de autorización por rol en todos los endpoints |
| R3 | Duplicidad de pagos | Media | Alto | Pruebas de idempotencia e integridad en BD |
| R4 | Retraso por el plazo de tres meses | Alta | Medio | Alcance acotado a backend, sprints cortos |
| R5 | Cambios no controlados en el código | Media | Medio | Ramas protegidas y pull requests obligatorios |

---

## ✅ Casos de prueba

### Prueba de concepto: `calcularMora` (caja negra)

Regla usada: **0.5 % diario sobre el monto vencido, con tope de 20 %**.

| ID | Técnica | Entrada | Resultado esperado |
|---|---|---|---|
| CP-01 | Partición de equivalencia | 0 días / S/ 500 | Mora = 0 |
| CP-02 | Partición de equivalencia | 15 días / S/ 500 | Mora = S/ 37.50 |
| CP-03 | Partición de equivalencia | -5 días / S/ 500 | Error controlado (`RangeError`) |
| CP-04 | Partición de equivalencia | 10 días / S/ 0 | Error controlado (`RangeError`) |
| CP-05 | Valor límite inferior | 1 día / S/ 500 | Mora = S/ 2.50 |
| CP-06 | Valor límite superior (dentro del tope) | 30 días / S/ 500 | Mora = S/ 75.00 |
| CP-07 | Valor límite superior (excede el tope) | 120 días / S/ 500 | Mora saturada = S/ 100.00 |
| CP-08 | Tipo de dato inválido | `"15"` (texto) / S/ 500 | Error controlado (`TypeError`) |

### Casos funcionales ampliados

| ID | Nivel | Técnica | Escenario | Resultado esperado |
|---|---|---|---|---|
| CP-09 | Unitaria | Partición de equivalencia | Pago parcial de S/ 200 sobre cuota de S/ 500 | Saldo = S/ 300 |
| CP-10 | Unitaria | Valor límite | Pago exacto igual al saldo | Estado de cuota = `pagada` |
| CP-11 | Integración | Caja negra | `POST /api/pagos` con monto mayor al saldo | HTTP 400 con mensaje descriptivo |
| CP-12 | Integración | Caja negra | `POST /api/facturas` con datos válidos | HTTP 201, numeración correlativa |
| CP-13 | Integración | Caja negra | `PUT /api/facturas/{id}` sobre factura emitida | HTTP 409 (comprobante inmutable) |
| CP-14 | Sistema | Escenario completo | Cuota → vencimiento → mora → pago → cierre | Estado final `pagada` con mora correcta |
| CP-15 | Integración | Caja negra | `GET /api/reportes/morosidad` con 3 clientes en mora | Lista ordenada por deuda, sin duplicados |

### Casos no funcionales

Seguridad basada en el [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/).

| ID | Característica | Prueba | Criterio de aceptación |
|---|---|---|---|
| CNF-01 | Seguridad | Endpoint protegido sin token | HTTP 401 |
| CNF-02 | Seguridad | Rol "Auditor" intenta registrar un pago | HTTP 403 |
| CNF-03 | Seguridad | Usuario consulta comprobante de un cliente sin acceso | HTTP 403 o 404 |
| CNF-04 | Seguridad | Inyección SQL en un campo de texto (`' OR 1=1 --`) | Rechazo o neutralización |
| CNF-05 | Eficiencia | 50 solicitudes concurrentes a `GET /api/cuotas` | Tiempo promedio ≤ 1.5 s |
| CNF-06 | Fiabilidad | Registrar el mismo pago dos veces (reintento de red) | Un solo registro, sin duplicidad |
| CNF-07 | Fiabilidad | Reinicio del servicio durante una transacción | Sin pagos a medias; BD consistente |
| CNF-08 | Usabilidad (API) | Cada endpoint figura en Swagger con ejemplos y errores | 100 % documentado |

**Total especificado:** 23 casos (8 de la prueba de concepto, 7 funcionales nuevos y 8 no funcionales), con trazabilidad a cada característica priorizada.

---

## 🔄 Pipeline CI/CD

Se ejecuta en GitHub Actions en cada *push* y *pull request*. Cada etapa es una **puerta de calidad**: si falla, el cambio no avanza.

| N.º | Etapa | Herramienta | Puerta de calidad |
|---|---|---|---|
| 1 | Instalación y compilación | npm | Dependencias sin errores |
| 2 | Análisis estático | ESLint | Cero errores de lint |
| 3 | Pruebas unitarias | Jest | 100 % aprobadas |
| 4 | Pruebas de integración | Supertest + PostgreSQL | 100 % aprobadas |
| 5 | Cobertura y métricas | `jest --coverage` | Cobertura ≥ 80 % |
| 6 | Pruebas de sistema y despliegue | Newman → staging | Colección Postman aprobada |

**Regresión:** la suite completa se ejecuta en cada cambio y se compara con la línea base del sprint anterior. Una prueba que antes pasaba y ahora falla bloquea la integración.

---

## 📊 Métricas y criterios de aceptación

| Tipo | Dimensión | Métrica | Criterio |
|---|---|---|---|
| Interna | Mantenibilidad | Cobertura de código (Jest) | ≥ 80 % |
| Interna | Modularidad | Complejidad ciclomática (McCabe) | ≤ 10 por función |
| Externa | Eficiencia de desempeño | Tiempo de respuesta de endpoints críticos | ≤ 1.5 s |
| Externa | Fiabilidad | Defectos críticos | ≤ 2 por mes |
| Externa | Seguridad | Endpoints con control de acceso validado | 100 % |

---

## 👥 Gestión del proyecto y flujo de trabajo

**Metodología:** Scrum ligero, con sprints cortos alineados a las entregas del curso.

**Regla DevOps:** nadie prueba su propio código. En cada historia de usuario, una persona desarrolla y otra diseña y ejecuta las pruebas. Los roles rotan por sprint.

| Rol | Responsabilidad |
|---|---|
| Líder técnico / Dev | Arquitectura del API y revisión de pull requests |
| Desarrollador | Endpoints y lógica de negocio |
| Analista QA | Diseño y ejecución de casos de prueba, reporte de defectos |
| Responsable de CI/CD y documentación | Pipeline, Swagger/OpenAPI y evidencias |

### Flujo de ramas (Git)

```
main        → solo versiones estables
develop     → integración del sprint
feature/*   → una rama por funcionalidad o historia
```

- Nada llega a `develop` sin *pull request* revisado por otro integrante.
- Los checks del pipeline deben estar en verde para fusionar.
- Convención de commits: `feat:`, `fix:`, `test:`, `docs:`, `ci:`, `refactor:`.

### Ciclo de vida de un defecto
1. QA abre un *Issue* con pasos para reproducir, severidad y evidencia.
2. Desarrollo lo corrige en una rama `fix/*`.
3. QA vuelve a ejecutar la prueba y recién entonces lo cierra.

El seguimiento se lleva en **GitHub Projects** del repositorio.

---

## ⚙️ Instalación y ejecución

### Requisitos
- Node.js 20 o superior
- PostgreSQL 14 o superior (local o en contenedor)
- npm

### Pasos

```bash
# 1. Clonar
git clone https://github.com/giancarlojp-dev/Sumaq-CALIDAD.git
cd Sumaq-CALIDAD

# 2. Instalar dependencias
npm install

# 3. Variables de entorno
cp .env.example .env     # completar los valores (ver abajo)

# 4. Base de datos
npx prisma generate
npx prisma migrate dev

# 5. Servidor de desarrollo
npm run dev
```

Abrir [http://localhost:3000](http://localhost:3000).

### Variables de entorno

```env
DATABASE_URL="postgresql://usuario:password@localhost:5432/sumaq_calidad"
NEXTAUTH_SECRET="una-clave-larga-y-aleatoria"
NEXTAUTH_URL="http://localhost:3000"
```

> ⚠️ Nunca subas el archivo `.env` al repositorio. Todos los datos de prueba son **simulados**.

### Scripts

| Comando | Descripción |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Compilación de producción |
| `npm run lint` | Análisis estático con ESLint |
| `npm test` | Pruebas unitarias e integración *(por agregar)* |
| `npm run test:coverage` | Pruebas con reporte de cobertura *(por agregar)* |
| `npm run test:system` | Colección Newman *(por agregar)* |

---

## 🗂️ Estructura del repositorio

```
Sumaq-CALIDAD/
├── .vscode/              # Configuración del editor
├── prisma/               # Esquema y migraciones de la base de datos
├── public/               # Recursos estáticos
├── src/                  # Código fuente de la aplicación
├── .github/workflows/    # Pipeline de CI/CD (ci.yml)           ← por agregar
├── docs/                 # Informe, plan de pruebas, evidencias ← por agregar
├── postman/              # Colección Newman                     ← por agregar
├── eslint.config.mjs     # Reglas de análisis estático
├── next.config.ts
├── tsconfig.json
└── package.json
```

---

## 🤖 Calidad 4.0 (uso de IA)

Se emplean asistentes de IA (GitHub Copilot, Gemini) para acelerar la generación de casos de prueba y la especificación OpenAPI. La IA **no reemplaza el criterio del equipo de QA**: todo caso generado se revisa, se ajusta y se ejecuta antes de aceptarse.

---

## ⚖️ Ética profesional

Conforme al código ACM/IEEE-CS, el proyecto asume dos compromisos verificables mediante pruebas:

1. **Inmutabilidad de comprobantes:** ningún usuario, incluidos los administrativos, puede alterar retroactivamente un monto facturado o un pago registrado.
2. **Confidencialidad financiera:** cifrado en tránsito, credenciales en variables de entorno y control de acceso por roles.

---

## 🗓️ Cronograma de entregables

| Entregable | Contenido | Estado |
|---|---|---|
| LRPD 01 | Diagnóstico ISO/IEC 25010 y borrador SQAP (IEEE 730) | ✅ |
| LRPD 02 | Suite de pruebas unitarias + reporte de cobertura (Caps. I–III) | ✅ |
| PC3 | Archivo YAML del pipeline CI/CD | ⬜ |
| LRPD 03 (final) | Informe consolidado (Caps. I–VI) + sustentación + demo del pipeline | ⬜ |

---

## 🎓 Equipo

**Curso:** Calidad y Pruebas de Software — Ciclo IX
**Docente:** Mg. Joel Linder Vilca Pizarro
**Universidad:** Universidad Privada San Juan Bautista — Filial Chincha, Perú

| Integrante |
|---|
| Astorayme Santiago, Yerson Antony |
| Inca Silvera, José Andrés |
| Jacobo Pachas, Giancarlo Jesús |
| Yataco Pachas, Kevin Orlando |

---

## 📚 Referencias

- ISO/IEC. (2023). *ISO/IEC 25010: Product quality model*.
- ISO/IEC. (2004). *ISO/IEC 15504-1: Process assessment*.
- Chrissis, M. B., Konrad, M., & Shrum, S. (2011). *CMMI for Development* (3.ª ed.). Addison-Wesley.
- IEEE. (2014). *IEEE Std 730-2014: Software Quality Assurance Processes*.
- ISO/IEC/IEEE. (2021). *ISO/IEC/IEEE 29119-3: Test documentation*.
- Myers, G. J., Sandler, C., & Badgett, T. (2011). *The art of software testing* (3.ª ed.). Wiley.
- Humble, J., & Farley, D. (2010). *Continuous delivery*. Addison-Wesley.
- Kim, G., Humble, J., Debois, P., & Willis, J. (2016). *The DevOps handbook*. IT Revolution Press.
- Sommerville, I. (2016). *Software engineering* (10.ª ed.). Pearson.
- Pressman, R. S. (2015). *Ingeniería del software: un enfoque práctico*.
- OWASP. (2023). *OWASP API Security Top 10*.
- McCabe, T. J. (1976). A complexity measure. *IEEE TSE, SE-2*(4).
- Gotterbarn, D. et al. (2018). *ACM Code of Ethics and Professional Conduct*.
- Fontes, A., & Gay, G. (2023). ML in automated test generation. *STVR, 33*(4).

---

<sub>Proyecto académico. Los datos utilizados son simulados y no corresponden a información real de clientes de SUMAQ PROJECTS S.A.C.</sub>
