---
name: documentacion-sistema
description: Organiza y mantiene la documentación final de un proyecto separando arquitectura, seguridad, módulos, guías, desarrollo, planes y especificaciones. Usar al crear, actualizar, revisar o reorganizar archivos Markdown dentro de docs/ sin asumir tecnologías concretas.
---

# Documentación del sistema

## Objetivo

Mantener documentación útil para operar y desarrollar el producto terminado, sin mezclarla con planes de trabajo, historial de migración o decisiones temporales.

## Antes de editar

1. Leer `docs/README.md` si existe.
2. Leer el código y los documentos relacionados con el tema.
3. Distinguir entre comportamiento implementado, comportamiento final definido y trabajo todavía planificado.
4. No afirmar que algo está implementado o verificado sin evidencia en código o pruebas.
5. No modificar documentos bajo `docs/planes/` salvo petición explícita del usuario.
6. Detectar el stack, la persistencia, la autenticación y el despliegue reales. No asumir Supabase, una base de datos, un proveedor cloud ni un framework.

## Estructura obligatoria

```text
docs/
├── README.md
├── sistema/
│   ├── arquitectura.md
│   └── <contrato-transversal>.md
├── modulos/
│   └── <modulo-del-proyecto>.md
├── guia/
│   ├── instalacion.md
│   ├── configuracion.md
│   ├── despliegue.md
│   └── <procedimiento-operativo>.md
├── desarrollo/
│   ├── entorno-local.md
│   ├── pruebas.md
│   ├── convenciones.md
│   └── <flujo-tecnico>.md
├── planes/
└── especificaciones/
```

No crear otro documento agregado que duplique esta información.

## Dónde escribir

- `docs/sistema/`: funcionamiento transversal y estable del producto final.
- `docs/modulos/`: función, flujo y reglas de cada área de negocio.
- `docs/guia/`: procedimientos concretos para instalar, configurar, desplegar u operar.
- `docs/desarrollo/`: instrucciones para mantener código, migraciones y pruebas.
- `docs/planes/`: orden futuro de implementación; no es documentación final.
- `docs/especificaciones/`: decisiones y diseños aprobados de cambios concretos.

Los nombres entre `<...>` se reemplazan por conceptos reales del proyecto. Por ejemplo, crear `autenticacion-y-seguridad.md` solo si existe autenticación, `modelo-de-datos.md` solo si hay persistencia relevante y una guía de proveedor solo si ese servicio se utiliza. No crear archivos vacíos para completar el árbol. Los módulos solo resumen contratos transversales y enlazan a su fuente principal cuando sea necesario.

## Reglas de contenido

1. Describir cómo funciona el sistema, no narrar cómo se migró.
2. Mantener una sola fuente principal por tema; enlazar en vez de copiar.
3. Usar nombres reales de archivos, componentes, datos, permisos, variables y comandos.
4. Separar las variables públicas de los secretos y explicar dónde se configuran.
5. Documentar la autorización en la frontera confiable que use el proyecto; nunca presentar una restricción visual como seguridad suficiente.
6. Señalar límites operativos que puedan causar pérdida, exposición o interpretación incorrecta de datos.
7. Conservar reglas de negocio aprobadas aunque cambie su implementación técnica.
8. Evitar contenido aspiracional, TODO vagos y pasos que no puedan verificarse.
9. Describir únicamente servicios y tecnologías detectados en el repositorio o confirmados por el usuario.

## Flujo de actualización

1. Clasificar el cambio en `sistema`, `modulos`, `guia`, `desarrollo`, `planes` o `especificaciones`.
2. Actualizar el documento principal del tema.
3. Actualizar documentos dependientes solo cuando cambie su contrato.
4. Agregar o corregir la entrada en `docs/README.md`.
5. Buscar rutas y nombres antiguos en todos los Markdown.
6. Corregir enlaces relativos afectados por movimientos.
7. Ejecutar `git diff --check`.

## Criterio de finalización

- El documento está en la categoría correcta.
- No duplica información existente.
- Los enlaces relativos funcionan.
- El índice permite encontrarlo.
- El texto coincide con las reglas y contratos reales.
- Los planes no fueron alterados sin autorización explícita.
- `git diff --check` no reporta errores.
