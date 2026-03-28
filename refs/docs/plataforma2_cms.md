# Plataforma 2: CMS Headless Multi-Tenant

## Resumen Ejecutivo

Se propone construir un CMS Headless multi-tenant como core del negocio.

## Objetivos

-   Multi-tenancy
-   APIs
-   Internacionalización
-   White-label
-   Embebidos

## Alternativas

1.  Spring Boot (Recomendada)
2.  NestJS
3.  CMS Open Source

## Decisiones (ADRs)

-   Headless first
-   tenant_id como base
-   Modelo flexible de contenido
-   APIs REST/GraphQL

## Stack

-   Spring Boot / NestJS
-   PostgreSQL
-   JWT / OAuth2

## Conclusión

El CMS es el core estratégico y habilita escalabilidad y control total.
