# Parte Testing

Esta sección recoge la segunda parte de las prácticas de Ingeniería del Software II del grupo 3C1.03, correspondiente a la implementación y verificación de los casos de prueba de los tres problemas del segundo trabajo teórico.

| Problema | Descripción | Repositorio | Wiki |
|---|---|---|---|
| P1 | Cálculo del coste de un aparcamiento | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1) | [Wiki P1](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/wiki) |
| P2 | Asignación de becas universitarias | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P2) | [Wiki P2](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P2/wiki) |
| P3 | Sistema de riego de invernaderos | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3) | [Wiki P3](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/wiki) |

Los tres repositorios son públicos.

## Estado verificable el 14/12/2026

| Problema | Público | Wiki propia | Rama `hotfix` | JUnit / Surefire | JaCoCo ≥80 % | Informe en Wiki | Estado |
|---|---|---|---|---|---|---|---|
| P1 Aparcamiento | Sí | No acreditada | No localizada | JUnit presente en el POM; Surefire no configurado explícitamente | No acreditado | Pendiente | Incompleto |
| P2 Becas | Sí | Sí | No localizada | JUnit presente en el POM; Surefire no configurado explícitamente | Pendiente | Página activa; cobertura pendiente | Incompleto |
| P3 Invernaderos | Sí | No acreditada | `hotfix/testing-p3` localizada | JUnit y Surefire configurados | JaCoCo configurado sin umbral bloqueante 80 % | Pendiente | Incompleto |

La comprobación pública no acredita que los tres repositorios tengan añadida a `CarmenOrmeno` como colaboradora ni que el informe final esté publicado. Por ser repositorios públicos, esta colaboración no sería necesaria si se mantienen públicos.

## Requisitos que debe cumplir el cierre

1. Mantener cada repositorio público o añadir a `CarmenOrmeno` como colaboradora.
2. Mantener activa la Wiki propia de cada problema.
3. Implementar las pruebas JUnit en una rama `hotfix`.
4. Configurar Maven Surefire y JaCoCo.
5. Exigir cobertura mínima bloqueante de líneas y ramas del 80 %.
6. Publicar en la Wiki los resultados de pruebas y cobertura.