# actuarial-toolkit
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1JIfXnWgt3EwfKyAm-PFFSs67mj8BCo-M)


Herramientas actuariales reutilizables en Python, desarrolladas como portafolio
profesional. En construcción activa.

## 🎯 Propósito

Repositorio de utilidades actuariales de propósito general con estándares de
producción: validaciones de entrada, tests de cordura, documentación completa.
Desarrollado como proyecto de práctica deliberada para competir a nivel
Analista Actuarial.

## 📦 Módulos

| Módulo | Estado | Descripción |
|---|---|---|
| `life_table` | ✅ v1.0 | Tablas de vida, anualidades y primas puras de seguros de vida determinísticos |
| `claims` | 🚧 En desarrollo | Carga de triángulos y factores de desarrollo (Fase 1) |

## 🗂️ Estructura


## ⚠️ Notas actuariales importantes

- Todas las tablas de mortalidad incluidas son **ilustrativas** (ley de
  Makeham). En producción se deben usar tablas oficiales (SOA, IASS, regulatorias locales).
- Las funciones implementan las definiciones actuariales desde cero
  (no fórmulas cerradas) con fines didácticos y de validación cruzada.
- Hipótesis estándar: muertes uniformemente distribuidas (UDD) dentro de cada año.

## 👤 Autor

Felipe Mingo — Actuario
linkedin.com/in/felipemingo/ | Contacto: felipemingo321@gmail.com

## 📄 Licencia

MIT — ver [LICENSE](LICENSE).
