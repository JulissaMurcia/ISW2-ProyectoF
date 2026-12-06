# Evidencia - Práctica 8: DevOps, CI/CD y Observabilidad

## 1. URL Pública de la Aplicación en Producción
La aplicación **Patitas** se encuentra desplegada y operando bajo protocolo HTTPS en el siguiente dominio público:
* **URL en línea:** https://patitas.website
* **Repositorio:** https://github.com/JulissaMurcia/ISW2-ProyectoF

---

## 2. Descripción del Pipeline de Integración Continua (CI)
El flujo de automatización configurado en `.github/workflows` se ejecuta de manera automática ante cada `push` o `pull_request` dirigido a la rama principal (`main`). El pipeline realiza las siguientes etapas:

1. **Checkout del código fuente:** Descarga la última versión del repositorio en el entorno virtual de GitHub Actions (`ubuntu-latest`).
2. **Configuración del entorno Node.js:** Instala la versión de Node.js requerida y habilita la caché de dependencias para optimizar los tiempos de ejecución.
3. **Instalación de dependencias:** Ejecuta `npm ci` para garantizar una instalación limpia y reproducible de los paquetes definidos en `package-lock.json`.
4. **Ejecución de pruebas unitarias y cobertura:** Corre la suite de pruebas automatizadas (`npm test`) generando el reporte de cobertura de código.
5. **Análisis de calidad de código (SonarCloud):** Envía las métricas de cobertura y análisis estático a SonarCloud para verificar la ausencia de vulnerabilidades, *code smells* y deuda técnica.
6. **Validación de despliegue:** Una vez superadas todas las verificaciones en verde, Vercel despliega automáticamente la versión actualizada en https://patitas.website.

---

## 3. Evidencia de Ejecución en Verde (GitHub Actions)
A continuación se adjunta la captura de pantalla del flujo de GitHub Actions completado exitosamente (check en verde):

![Run en verde de GitHub Actions](https://github.com/JulissaMurcia/ISW2-ProyectoF/actions)
