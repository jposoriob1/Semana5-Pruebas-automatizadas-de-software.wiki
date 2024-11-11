### ENTREGA SEMANA 5 ‐ GRUPO 18

### Funcinalidades a probar
* Crear post
* Editar Post
* Crear Tag
* Editar Tag
* Crear Miembros
* Modificar member
* Crear Page
* Editar Page

### Escenarios de pruebas

ID | Escenarios | Responsable
-- | -- | --
E1 | Crear Post con datos validos | Camila Guayara
E2 | Editar Post y verificar | Camila Guayara
E3 | Crear Post sin titulo pero con descripcion, y verificar | Camila Guayara
E4 | Crear post , con imagen  y publicar | Camila Guayara
E5 | Craer Post con datos vacios | Camila Guayara
E6 | Crear Tag con datos validos | Juan Pablo Osorio
E7 | Crear Tag con datos invalidos | Juan Pablo Osorio
E8 | Crear Tag con datos vacios | Juan Pablo Osorio
E9 | Crear Tag, eliminar tag | Juan Pablo Osorio
E10 | Editar Tag | Juan Pablo Osorio
E11 | Crear Miembro | Carlos Bayona
E12 | Crear Miembro vacio | Carlos Bayona
E13 | Editar Miembro con datos validos | Carlos Bayona
E14 | Editar Miembro con datos invalidos | Carlos Bayona
E15 | Crear miembro con datos invalidos | Carlos Bayona
E16 | Crear Page con datos validos | Jaime Alonso
E17 | Editar Page | Jaime Alonso
E18 | Crear Page sin titulo pero con descripcion, y verificar | Jaime Alonso
E19 | Crear page , con imagen  y publicar | Jaime Alonso
E20 | Craer Page con datos vacios | Jaime Alonso

### Pros y contras de las dos herramientas utilizadas

En la wiki del repo se describen los pros y contras de las dos herramientas utilizadas. Estos deben ser coherentes con las características de las herramientas. [15 puntos]

 **Kraken**

| **Pros**                                     | **Contras**                                                        |
|----------------------------------------------|--------------------------------------------------------------------|
| Multiplataforma (escritorio y móvil): Permite ejecutar pruebas tanto en dispositivos móviles como en navegadores de escritorio| Interfaz menos intuitiva, que hace mas lenta la depuración|
| Soporte para múltiples lenguajes, en comparación con cypress kraken soporta JavaScrip, Python y Ruby  | Menos documentación y soporte para la comunidad |
| Capacidad de pruebas en múltiples ventanas esta cualidad es útil en el caso de flujos que requieran la ejecución de múltiples ventana | La instalación es compleja y presenta dificultades para ejecutarse correctamente en sistemas operativos Windows |
|El soporte para el lenguaje Gherkin facilita la comprensión  y elaboración de las pruebas | Velocidad de ejecución más lenta|


**Cypress**

| **Pros**                                     | **Contras**                                                        |
|----------------------------------------------|--------------------------------------------------------------------|
|Cypress tiene una sintaxis amigable y una configuración simple, lo que facilita la curva de aprendizaje|Cypress solo soporta javaScript, por lo que si es necesario trabajar en otros lenguajes de programación,sería un inconveniente|
|La interfaz de Cypress permite ver paso a paso cómo se ejecutan las pruebas y facilita el debugging al permitir revisar el estado de la aplicación en cada paso|Cypress actualmente tiene limitaciones para manejar pruebas en múltiples pestañas y no es apto para dispositivos móviles reales, simulados si |
|Cuenta con una documentación amplia y soporte para la comunidad |Consume considerablemente recursos de maquina, aunque esto se puede optimizar deshabilitando funcionalidades de captura de video e imáganes, u optimizando el código para evitar pasos innecesarios|
|Se ejecuta en tiempo real sobre el navegador, lo que reduce su tiempo de ejecución |No guarda un estado de la ejecución, por cual con cualquier cambio se vuelve a ejecutar la prueba desde el inicio|



