### ENTREGA SEMANA 6 ‐ GRUPO 18

Enlace a documentos

Estrategia 1: https://docs.google.com/document/d/1cUMsxRqUVDwOWG_BrSSb0CkEaA7qCK_0Ge8xX0Ks2rU/edit?tab=t.0

Estrategia 2: https://docs.google.com/document/d/18I1EzrOxun-VsQAiPzIOu4ZkwG8MFukF13Y7hS-Ds9Q/edit?tab=t.0

Enlace al video: https://youtu.be/dU72LHuJpVY

Enlace a incidencias reportadas: https://github.com/jameshell/PruebasAutomatizadas/issues

### Funcinalidades a probar
* Crear post
* Editar Post
* Crear Tag
* Editar Tag
* Crear Miembros
* Modificar member
* Crear Page
* Editar Page

### Escenarios de pruebas semana 5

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



### Escenarios de pruebas semana 6 VRT

ID | Escenarios | Funcionalidad | Responsable
-- | -- | -- | --
E1-VRT | Crear Post con datos validos | Crear post | Camila Guayara
E2-VRT | Editar Post y verificar | Editar post | Camila Guayara
E5-VRT | Craer Post con datos vacios | Crear post | Camila Guayara
E6-VRT | Crear Tag con datos validos | Crear tag | Juan Pablo Osorio
E10-VRT | Editar Tag | Editar tag | Juan Pablo Osorio
E11-VRT | Crear Miembro | Crear miembro | Carlos Bayona
E13-VRT | Editar Miembro con datos validos | Editar Miembro | Carlos Bayona
E16-VRT | Crear Page con datos validos | Crear page | Jaime Alonso
E17-VRT | Editar Page | Editar Page | Jaime Alonso
E20-VRT | Craer Page con datos vacios | Crear page | Jaime Alonso

### Pros y contras de las dos herramientas utilizadas

 **Reseble**

| **Pros**                                     | **Contras**                                                        |
|----------------------------------------------|--------------------------------------------------------------------|
|Es compatible con navegadores, mostrando comparaciones directamente en aplicaciones web | No esta optimizado para trabajos exclusiovos de back-end o sin interfaz visual |
| Adecuado para regresion visual y de UX/UI  | Es orientado solo a aplicaciones web |
| Fácil de integrar en proyectos web y con una API clara para la comparación de imágenes | Comparaciones de imágenes grandes pueden ser más lentas. |
| Detección de diferencias perceptuales | Menos adecuado para comparaciones estrictas a nivel de píxel  |




**Pixelmatch**

| **Pros**                                     | **Contras**                                                        |
|----------------------------------------------|--------------------------------------------------------------------|
|Mayor presición a nivel pixel|Mayor configuracion para hacer los datos visibles.|
|Ligero y con pocas dependencias|Carece de interfaz visual.|
|Ideal para comparar grandes volumnes de imagenes|No hace deteccion de diferencias perceptuales, se centra en diferencias pixel a pixel|
|Diseñado para alto rendimiento| No tiene un generador de reportes incluido cosa que librerias como BackstopJS si tienen |


