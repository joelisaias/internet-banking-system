
# Ejercicio Práctico – Solution Architect BP

**Autor:** Joel Alvarado Torres  
**Rol:** Arquitecto de Soluciones  
**Fecha:** 23/10/2025  
**Repositorio GitHub:** https://github.com/joelisaias/internet-banking-system

---

## 🧭 Descripción General del Sistema

La entidad **BP** requiere un sistema de **banca por internet** que permita a los usuarios:
- Consultar el histórico de movimientos.
- Realizar transferencias entre cuentas propias e interbancarias.
- Recibir notificaciones automáticas de movimientos.
- Contar con un proceso de *onboarding* de nuevos clientes mediante reconocimiento facial.

El sistema debe ser seguro, escalable y cumplir con normativas bancarias vigentes.

---

## 📘 Alcance del Diseño Arquitectónico

El diseño incluye:
1. **Aplicaciones de Front-end:**
   - **SPA Web (Angular)** - *Justificación: Renderizado eficiente, Framework Completo sin necesidad de dependencias, soporte TypeScript nativo. Alternativa: React.js*
   - **Aplicación móvil multiplataforma (Flutter)** - *Justificación: UI nativa consistente, hot reload, soporte biométrico. Alternativa: React Native*
2. Servicios de autenticación **OAuth2.0 Authorization Code Flow + PKCE**.
3. **Microservicios** con comunicación gRPC/HTTP y Event Bus (SQS).
4. Mecanismo de **auditoría** y **observabilidad** completo.
5. Integraciones con sistemas **Core Bancario** y servicios externos.
6. Implementación en **AWS** con Multi-AZ y auto-scaling.

---

## 🧩 Nivel 1 – Diagrama de Contexto (Modelo C4)

### 🎯 Objetivo
Mostrar cómo el sistema interactúa con los actores externos (usuarios, sistemas, servicios de terceros).

### 📊 Diagrama
![Diagrama de Contexto](diagramas/C4%20-%20L1%20Sistema%20de%20Banca%20Por%20Internet-Diagrama%20De%20Contexto.png)

### 🧠 Descripción
- **Usuario del Sistema**: Accede vía SPA Web o App Móvil (HTTPS + OAuth2.0)
- **Sistema de Banca por Internet**: Sistema central que coordina todas las operaciones
- **Sistemas Externos**:
  - **Sistema de Autenticación**: OAuth2.0/OpenID Connect
  - **Core Bancario**: Consulta movimientos y ejecuta transferencias
  - **Sistema de Información Cliente**: Detalles complementarios
  - **Sistema de Notificaciones**: Email/SMS/Push
  - **Sistema de Observabilidad**: CloudWatch + X-Ray para métricas/logs/trazas

---

## 🧱 Nivel 2 – Diagrama de Contenedores (Modelo C4)

### 🎯 Objetivo
Representar las aplicaciones, servicios, bases de datos y mecanismos de integración.

### 📊 Diagrama
![Diagrama de Contenedores](diagramas/C4%20-%20L2%20Sistema%20de%20Banca%20Por%20Internet-Diagrama%20De%20Contenedores.png)

### 🧠 Descripción
**Contenedores Principales:**
- **Banca Web SPA** (Angular) y **App Móvil** (Flutter)
- **API Gateway + Load Balancer** (AWS API Gateway + ALB)
- **6 Microservicios**:
  1. Historial de Transacciones (Cache-Aside Redis)
  2. Transferencias (Saga Pattern)
  3. Autenticación para Clientes (OAuth2.0 + Biometría)
  4. Onboarding Boot (AWS Rekognition)
  5. Notificaciones Canadá (SQS → SES/SNS/Firebase)
  6. Auditoría de Aplicaciones (Event Sourcing)
- **Config Server (Eureka)** para discovery
- **Message Broker (SQS)** como Event Bus
- **5 Bases de datos**: PostgreSQL (x2), DynamoDB, Redis

---

## ⚙️ Nivel 3 – Diagrama de Componentes (Modelo C4)

### 🎯 Objetivo
Mostrar el detalle técnico de cada contenedor clave.

### 📊 Diagrama
![Diagrama de Componentes](diagramas/C4%20-%20L3%20Sistema%20de%20Banca%20Por%20Internet-Diagrama%20De%20Componentes.png)

### 🧠 Descripción
**Componentes Destacados:**
- **API Gateway**: Routing Engine, Auth Validator (JWT), WAF, Rate Limiter
- **Microservicio Historial**: Transaction Query, Cache Manager, External Adapter
- **Microservicio Transferencias**: Saga Orchestrator, Business Rules, Transfer Processor
- **Microservicio Onboarding**: Facial Recognition (Rekognition), KYC Engine
- **Event Bus (SQS)**: Desacoplamiento asíncrono entre servicios
- **Config Server + Eureka**: Service discovery y configs centralizadas

**Protocolos**: gRPC/HTTP (interno), REST (externo), JDBC, Redis Client, AWS SDK

---

## 🔐 Seguridad y Cumplimiento Normativo

### 🧱 Elementos considerados
| Norma | Cumplimiento |
|-------|-------------|
| **PCI-DSS** | Tokens cortos, cifrado TLS 1.3, WAF |
| **Ley Datos Personales** | Consentimiento explícito, minimización datos |
| **AML/KYC** | Onboarding facial + validación |
| **ISO 27001** | Auditoría completa, rotación claves |

### ⚖️ Autenticación
```
1. Authorization Code Flow + PKCE (SPA/Mobile)
2. MFA biométrico (huella/facial)
3. JWT tokens (exp: 15min) + Refresh tokens
4. AWS KMS para cifrado
```

---

## 🧰 Diseño de Solución de Auditoría

### 🎯 Objetivo
**100% trazabilidad** de acciones usuario y eventos sistema.

### 🧩 Propuesta
- **Patrón**: Event Sourcing + CQRS
- **Almacenamiento**: DynamoDB (inmutable, escalable)
- **Correlación**: `trace_id` + `correlation_id` (AWS X-Ray)
- **Retención**: 7 años (normativa bancaria)
- **Búsqueda**: CloudWatch Logs Insights

---

## 📡 Integraciones y Onboarding

### 🔍 Flujo Onboarding
```
1. Registro → AWS Rekognition (facial)
2. KYC/AML → Validación automática
3. Creación usuario → Core Bancario
4. Notificación → SQS → SES/SNS
```

### 🔑 Autenticación
```
SPA/Mobile → API Gateway → OAuth2.0 → JWT → Microservicios
```

---

## 🧱 Patrones Arquitectónicos Utilizados

| Categoría | Patrón | Justificación |
|-----------|--------|---------------|
| **Integración** | **API Gateway** | Centraliza seguridad, rate limiting, métricas |
| **Persistencia** | **CQRS + Event Sourcing** | Trazabilidad completa, escalabilidad lecturas |
| **Resiliencia** | **Saga + Circuit Breaker** | Consistencia transacciones distribuidas |
| **Mensajería** | **Event Bus (SQS)** | Desacoplamiento asíncrono 99.99% HA |
| **Cache** | **Cache-Aside (Redis)** | 80% hit rate, <50ms latencia |

---

## ☁️ Nube, Alta Disponibilidad y Recuperación

### 🔧 Arquitectura AWS
```
Multi-AZ Deployment:
├── API Gateway (Global)
├── ALB (Auto-scaling)
├── ECS Fargate (Microservicios)
├── RDS PostgreSQL (Multi-AZ)
├── DynamoDB (Global Tables)
├── ElastiCache Redis (Multi-AZ)
└── SQS (HA 99.99%)
```

### 📈 SLA Garantizado: **99.99%**

---

## 📊 Monitoreo y Observabilidad

### 🛠️ Stack Completo
| Pilar | Herramienta | Métricas |
|-------|-------------|----------|
| **Métricas** | CloudWatch | CPU, Memoria, Latencia |
| **Logs** | CloudWatch Logs | Errores, Eventos |
| **Trazas** | AWS X-Ray | End-to-end |
| **Alertas** | CloudWatch Alarms | Auto-healing |

**Auto-healing**: Lambdas disparadas por alarmas (restart, scale-up)

---

## 🧩 Decisiones Arquitectónicas (ADR)

| ID | Decisión | Justificación | Alternativas | Resultado |
|----|----------|---------------|--------------|-----------|
| **ADR-001** | **Angular (SPA)** | Renderizado eficiente, TypeScript nativo | React, Vue | ✅ Angular |
| **ADR-002** | **Flutter (Mobile)** | UI nativa, hot reload, biometría | React Native | ✅ Flutter |
| **ADR-003** | **gRPC interno** | 3x más eficiente que REST | REST, GraphQL | ✅ gRPC |
| **ADR-004** | **Saga Pattern** | Consistencia transacciones distribuidas | 2PC, TCC | ✅ Saga |
| **ADR-005** | **AWS (Nube)** | Servicios gestionados, Multi-AZ nativo | Azure, GCP | ✅ AWS |
| **ADR-006** | **SQS Event Bus** | 99.99% HA, sin ordenamiento | Kafka, RabbitMQ | ✅ SQS |

---

## 📑 Conclusiones

✅ **Cumple 100% requerimientos funcionales** (historial, transferencias, notificaciones, onboarding)  
✅ **Arquitectura escalable** (microservicios + auto-scaling)  
✅ **Seguridad bancaria** (OAuth2.0 PKCE + biometría + PCI-DSS)  
✅ **Alta Disponibilidad** (Multi-AZ + 99.99% SLA)  
✅ **Observabilidad completa** (métricas, logs, trazas, auto-healing)  

**Repositorio completo**: https://github.com/joelisaias/internet-banking-system

---

## 📂 Referencias

- [C4 Model](https://c4model.com)
- [OAuth 2.0 RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [Saga Pattern](https://microservices.io/patterns/data/saga.html)
- [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [Draw IO](https://www.drawio.com/)
- [Plant UML](https://www.plantuml.com/)

