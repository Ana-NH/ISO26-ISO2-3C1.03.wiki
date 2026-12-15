# Parte Testing

Esta sección recoge la segunda parte de las prácticas de Ingeniería del Software II del grupo 3C1.03, correspondiente a la implementación y verificación de los casos de prueba de los tres problemas del segundo trabajo teórico.

| Problema | Descripción | Repositorio | Wiki |
|---|---|---|---|
| P1 | Cálculo del coste de un aparcamiento | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1) | [Wiki P1](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/wiki) |
| P2 | Asignación de becas universitarias | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P2) | [Wiki P2](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P2/wiki) |
| P3 | Sistema de riego de invernaderos | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3) | [Wiki P3](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/wiki) |

Los tres repositorios son públicos.

## Estado verificado el 15/12/2026

| Problema | Repositorio y Wiki pública | Rama `hotfix` | JUnit / Surefire / JaCoCo | Informe de resultados y cobertura en la Wiki | Estado |
|---|---|---|---|---|---|
| P1 · Aparcamiento | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1) · [Wiki](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P1/wiki) | `hotfix/testing-problema1` | Configurados; cobertura superior al 80 % | Publicado: 152 pruebas, 97,30 % líneas y 100 % ramas | Acreditado |
| P2 · Becas | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P2) · [Wiki](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P2/wiki) | `hotfix/pruebas-junit` | Configurados; umbrales JaCoCo del 80 % | **Pendiente**: falta publicar resultados finales en su Wiki | Incompleto |
| P3 · Riego de invernaderos | [Repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3) · [Wiki](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/wiki) | `hotfix/testing-problema3` | Configurados; cobertura superior al 80 % | Publicado: 376 pruebas, 98,73 % líneas y 100 % ramas | Acreditado |

Los tres repositorios son públicos, por lo que su contenido es accesible al profesorado. La publicación del informe final de P2 continúa pendiente.

## Requisitos que debe cumplir el cierre

1. Mantener cada repositorio público o añadir a `CarmenOrmeno` como colaboradora.
2. Mantener activa la Wiki propia de cada problema.
3. Implementar las pruebas JUnit en una rama `hotfix`.
4. Configurar Maven Surefire y JaCoCo.
5. Exigir cobertura mínima bloqueante de líneas y ramas del 80 %.
6. Publicar en la Wiki los resultados de pruebas y cobertura.