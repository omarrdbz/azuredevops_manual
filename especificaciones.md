# Estándar Corporativo de Pipelines en Azure DevOps

**Enfoque: On-Prem + Control de Costos + Seguridad Baseline**

---

# 1\. Objetivo

Definir el modelo estándar para la gestión de pipelines CI/CD en Azure DevOps, asegurando:

* Separación estricta de CI y CD
* Artefactos inmutables y versionados
* Seguridad progresiva
* Control de costos
* Cumplimiento del principio de mínimo privilegio

---

# 2\. Principios Comunes (Obligatorios)

Aplican a todos los sistemas, legacy y modernos.

## 2.1 Separación CI / CD

* CI en Microsoft-hosted agents (efímeros)
* CD solo donde exista dependencia física o de red

---

## 2.2 Artefactos Inmutables

* Se construye una sola vez
* Se despliega múltiples veces
* Todo pipeline debe generar artefactos versionados

---

## 2.3 Principio de Mínimo Privilegio

* Agentes sin permisos administrativos globales
* Cuentas técnicas dedicadas
* Permisos explícitos sobre IIS y filesystem

---

## 2.4 Secretos Fuera del Código

* Prohibido secretos en repositorios
* Prohibido texto plano
* Uso mínimo: Variable Groups cifrados
* Objetivo: Azure Key Vault

## 

## 2.5 Seguridad Progresiva

Baseline obligatorio:

* SAST (Microsoft Security DevOps)
* Escaneo de dependencias NuGet

Opcional evolutivo:

* Integración con herramientas externas (ej. Snyk)

---

# 3\. Arquitectura Recomendada (On-Prem Legacy)

## 3.1 Alcance

* Aplicaciones .NET / IIS
* Infraestructura física o VMs locales
* Restricciones de red / compliance

---

## 3.2 Modelo Arquitectónico

|Componente|Responsabilidad|
|-|-|
|CI|Microsoft-hosted agent|
|CD|Self-hosted agent dedicado|
|IIS On-Prem|Solo recibe artefactos|

---

## 3.3 Regla Crítica

El servidor IIS NO compila.  
Solo recibe artefactos firmados/versionados.

---

# 4\. Preparación de Infraestructura

## 4.1 Servidor IIS

* IIS + ASP.NET habilitado
* Sin Visual Studio
* Sin Build Tools
* Carpeta de deploy con permisos controlados

---

## 4.2 Agente Self-Hosted (Solo CD)

* Cuenta dedicada (ej: svc\_ado\_deploy)
* Sin permisos de administrador global
* Permisos explícitos únicamente sobre:

  * Sitio IIS
  * web.config
  * Carpeta de aplicación

Separación recomendada por pools:

* Pool Dev
* Pool Test
* Pool Prod

---

# 5\. Gestión de Secretos

## 5.1 Estado Actual (Baseline)

* Azure DevOps Variable Groups cifrados
* Rotación manual documentada

Seguridad barata pero efectiva.

---

## 5.2 Evolución Planificada

* Migración a Azure Key Vault
* Service Connection dedicada
* Rotación sin redeploy
* Centralización de auditoría

---

# 6\. Pipeline Estándar (Core)

## 6.1 CI – Template Reutilizable

Objetivo: Compilar, probar y generar artefactos seguros.

Responsabilidades:

1. Restore
2. Build
3. Tests automáticos
4. SAST (Microsoft Security DevOps)
5. Dependency Scan (NuGet)
6. Publicar artefacto versionado

Principios:

* Microsoft-hosted agent
* Sin acceso a secretos productivos
* Artefactos inmutables

---

## 6.2 CD – Template On-Prem

Objetivo: Desplegar artefactos aprobados.

Responsabilidades:

1. Descargar artefacto
2. Inyectar secretos
3. Backup previo (rollback simple)
4. Deploy en IIS
5. Health check básico post-deploy

Controles:

* Aprobación manual obligatoria en Producción
* Agente dedicado
* Rollback documentado (backup previo del wwwroot)

---

# 7\. Controles de Seguridad

## 7.1 Gates Antes del Deploy

* Tests exitosos
* SAST sin hallazgos críticos
* Escaneo de dependencias sin vulnerabilidades altas
* Aprobación manual (Producción)

---

## 7.2 Hardening

* Agente con cuenta dedicada sin admin
* Secretos solo desde Key Vault (objetivo)
* Entornos separados (Dev/Test/Prod)
* Rollback automático o semi-automático

---

# 8\. Reglas Obligatorias

* Prohibido compilar en servidores productivos
* Prohibido secretos en repositorios
* Todo despliegue a Producción requiere aprobación
* Todo pipeline debe generar artefactos
* Separación CI/CD obligatoria

---

# 9\. Reglas Recomendadas

* Tests automáticos obligatorios
* SAST en cada build
* Observabilidad post-deploy
* Pools separados por entorno

---

# 10\. Riesgos Controlados

* Sin secretos persistentes
* Sin compilación en Producción
* Rollback documentado
* Reducción de superficie de ataque

---

# 11\. Roadmap de Seguridad

## Fase 1 – Baseline (Actual)

* Microsoft Security DevOps
* Dependency Scan básico
* Aprobaciones manuales en Producción
* Backup manual pre-deploy

---

## Fase 2 – Integración Avanzada

* Herramientas externas desacopladas (ej. Snyk)
* Stage independiente
* Modo warning en Dev/Test
* Blocking en Producción

---

# 12\. Entregables Esperados

* Runbooks versionados
* Templates YAML corporativos
* Pipelines auditables
* Documentación de arquitectura
* Diagramas de flujo CI/CD

---

# 13\. Core Corporativo Resumido

Todo pipeline debe cumplir:

* Multi-stage
* Artefactos versionados
* CI en Microsoft-hosted
* CD controlado
* Gates de seguridad
* Separación de entornos
* Aprobaciones en Producción
