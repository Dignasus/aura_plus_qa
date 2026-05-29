# Aura+ | Plan de Pruebas de Software y QA

Este repositorio contiene la documentación y ejecución de un plan de pruebas estructurado para **Aura+**, un sistema de billetera digital web ejecutado en entorno local. El objetivo del proyecto fue asegurar la calidad del software mediante la identificación de vulnerabilidades, evaluación de funcionalidades críticas y propuestas de mitigación utilizando técnicas dinámicas de caja negra.

##  Enfoque y Herramientas
* **Metodología:** Pruebas dinámicas de caja negra.
* **Tipos de Pruebas:** Funcionales, de Seguridad y de Usabilidad.
* **Herramientas de Análisis:** Chrome DevTools (inspección de almacenamiento local y consola), navegador web y VS Code para el despliegue local.

##  Hallazgos y Vulnerabilidades Críticas
Durante la ejecución de los Casos de Prueba, se detectaron brechas de seguridad significativas que comprometen la integridad del sistema:
1. **Manipulación de Saldos (Crítica):** El sistema confía ciegamente en los datos del cliente, permitiendo alterar los fondos de la billetera al editar directamente la variable `auraSaldo` en el `LocalStorage` sin ninguna validación de integridad.
2. **Control de Accesos:** Ausencia de protección en las rutas, permitiendo el acceso directo a vistas protegidas mediante la URL sin validar la sesión.
3. **Saneamiento de Datos:** El formulario de registro de contactos permite el ingreso de caracteres alfabéticos en campos estrictamente numéricos (RUT y Número de Cuenta).
4. **Exposición de Datos Sensibles:** El correo electrónico del usuario se almacena como texto plano en el `LocalStorage`.

##  Propuestas de Solución y Factibilidad
Como parte del aseguramiento de calidad, se elaboró una matriz de factibilidad técnica recomendando:
* **Integridad de Saldo:** Recalcular dinámicamente el saldo en cada carga sumando/restando el historial inmutable de transacciones, invalidando ediciones manuales en el storage.
* **Route Guards:** Implementación inmediata de scripts de validación de sesión para proteger el acceso a `menu.html`.
* **Validación RegEx:** Uso de Expresiones Regulares en los eventos `oninput` para bloquear caracteres inválidos en formularios.
* **Cifrado Ligero:** Aplicar encriptación Base64 para proteger los datos de sesión almacenados localmente.

##  Documentación Adjunta
En la carpeta `/docs` se encuentra el informe técnico detallado con la planificación completa, los casos de prueba ejecutados y las capturas de evidencia de DevTools.