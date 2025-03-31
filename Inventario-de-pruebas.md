# PRUEBAS EXPLORATORIAS

## Aplicación bajo pruebas (APB)
Nombre del APB: `Ghost`

## Versión/Hash commit
`v5.115.1 a1eb39f`

## Ambiente de pruebas
`Browser: Chrome 134, Sistema Operativo: Windows 10, MacOS 15.3.2, Viewport inicial: http://localhost:2368`

---

## Escenarios de pruebas ejecutados

| Identificador de la prueba | Fecha (dd/mm/aaaa) | Autor/Tester    | Funcionalidad                                      | Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix) | Nombre del escenario                                       | Enlace a video de la prueba                                                                                                                                                                                                                                                                                    | Errores encontrados (Id de las incidencias) |
|----------------------------|--------------------|-----------------|----------------------------------------------------|---------------------------------|---------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| 1| 29/03/25 | Juan Hernandez | Publicar y administrar contenido| Funcional | Positivo| Crear una nueva publicación y guardarla | [Video](https://github.com/user-attachments/assets/103d16cb-5c22-4cfa-b90d-01f5e71b5ee1) | |
| 2| 29/03/25 | Juan Hernandez | Publicar y administrar contenido| Funcional | Positivo| Publicar un borrador existente| [Video](https://github.com/user-attachments/assets/3164a39e-76ab-4260-bc75-10e02a3f0247) | |
| 3| 29/03/25 | Juan Hernandez | Editor de texto (Koenig)| Funcional | Positivo| Agregar texto con formato y una imagen | [Video](https://github.com/user-attachments/assets/d266b454-687f-4128-b8b7-4b7a286b0349) | |
| 4| 29/03/25 | Juan Hernandez | Editor de texto (Koenig)| Funcional | Positivo| Insertar y configurar un bloque de galería | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/jp_hernandezr1_uniandes_edu_co/EdEdbnBe8PNOqW6q8A5g9HUBgXH2y7E5ZKf_DTOvh5_7sg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=t5ffa6) | |
| 5| 29/03/25 | Juan Hernandez | Etiquetas y organización por temas| Funcional | Positivo| Crear etiquetas y asignarlas a una nueva publicación | [Video](https://github.com/user-attachments/assets/a12da35b-49c5-4de4-89e2-30b5bb724897) | [Issue 5](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/5) , [Issue 2](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/2)|
| 6| 29/03/25 | Juan Hernandez | Etiquetas y organización por temas| Funcional | Positivo| Filtrar publicaciones por etiqueta | [Video](https://github.com/user-attachments/assets/a760cec1-fd02-4999-96e0-814a671bbb2d) | [Issue 7](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/7)|
| 7| 29/03/25 | Juan Hernandez | Creacion y gestion de miembros| No funcional| Positivo| Crear un usuario de tipo miembro y eliminarlo| [Video](https://github.com/user-attachments/assets/adb5f7ba-bd68-42e8-b973-6f2c95675891) | |
| 8| 29/03/25 | Juan Hernandez | Creacion y gestion de miembros| No funcional| Positivo| Acceder al perfil de usuario de tipo miembro | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/jp_hernandezr1_uniandes_edu_co/EYqox6QldMpInDtj_fbQNKUBq1mrgzRt4P1Nl053HH4lag?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fXQrRP) | |
| 9| 29/03/25 | Juan Hernandez | Programar y usar borradores | Funcional | Positivo| Programar la publicación de un borrador para una fecha futura | [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/jp_hernandezr1_uniandes_edu_co/EZ9aeyDwCHdMg-02z4a2kE4BUTkaBnaA5BLGyE1UIsVysw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=us9FUP) | [Issue 6](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/6) |
| 10 | 29/03/25 | Juan Hernandez | Programar y usar borradores | No funcional| Positivo| Convertir un post a borrador | [Video](https://github.com/user-attachments/assets/efb491b3-f88d-4fe0-8980-7dc2c0413e72) | |
| 11 | 29/03/25 | Juan Hernandez | Exportar miembros | No funcional| Positivo| Exportar lista de miembros registrados | [Video](https://github.com/user-attachments/assets/38c83398-e0b2-418b-852b-a251fdc8e160) | |
| 12 | 29/03/25 | Juan Hernandez | Exportar miembros | No funcional| Negativo| Verificar que el archivo exportado sea correcto| [Video](https://uniandes-my.sharepoint.com/:v:/g/personal/jp_hernandezr1_uniandes_edu_co/EYfXp9wsMNZBgtnqMKVi02EBOXhEflukWnc0LriU6WQuLA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=uLR0UA) | |
| 13 | 30/03/25 | Oscar Saraza | Importar miembros | Funcional | Positivo | La importación de miembros genera un error cuando se selecciona un tipo de archivo para importar no compatible | [Video](https://github.com/user-attachments/assets/6bd5afa3-3fb7-407a-8678-ff641402165a) |  |
| 14 | 30/03/25 | Oscar Saraza | Importar miembros | Funcional | Negativo | La importación de miembros no funciona si el envío de correos no se encuentra configurado | [Video](https://github.com/user-attachments/assets/2b9e42e8-a782-4370-b283-e2a52afb29e9) | [Issue 1](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/1) |
| 15 | 30/03/25 | Oscar Saraza | Crear etiquetas | Funcional | Positivo| Creación de una etiqueta | [Video](https://github.com/user-attachments/assets/ca3154da-ac23-4b6c-aac1-b60bd0ade76b) | [Issue 2](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/2) [Issue 3](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/3)  |
| 16 | 30/03/25 | Oscar Saraza | Crear etiquetas | Funcional | Negativo | No es posible crear una etiqueta sin nombre | [Video](https://github.com/user-attachments/assets/eeb70f0f-4c0c-4bdc-a522-32df6c8a4877) |  |
| 17 | 30/03/25 | Oscar Saraza | Editar etiquetas | Funcional | Positivo| Modificación de nombre de una etiqueta | [Video](https://github.com/user-attachments/assets/26b3bb39-67ed-4c5f-93db-a21ab53bf402) | [Issue 10](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/10) |
| 18 | 30/03/25 | Oscar Saraza | Editar etiquetas | Funcional | Positivo| Modificación de color de una etiqueta | [Video](https://github.com/user-attachments/assets/c5d7619a-9e0e-4a81-9009-eba9c9b56aec) |  |
| 19 | 30/03/25 | Oscar Saraza | Crear página | Funcional | Positivo| Creación de nueva página | [Video](https://github.com/user-attachments/assets/8317d374-3145-4bd1-b3df-f5fd53687cb2) |  |
| 20 | 30/03/25 | Oscar Saraza | Crear página | Funcional | Positivo| Previsualización de nueva página durante su creación | [Video](https://github.com/user-attachments/assets/7fa4fc91-8d90-4f61-a2b0-257bd7e2f945) |  |
| 21 | 30/03/25 | Oscar Saraza | Editar página | Funcional | Positivo| Modificar el título de una página | [Video](https://github.com/user-attachments/assets/e620f1bf-8751-40f0-bcc6-fac380461020) |  |
| 22 | 30/03/25 | Oscar Saraza | Editar página | Funcional | Positivo| Modificar el contenido de una página | [Video](https://github.com/user-attachments/assets/5cd4c321-6ddf-47fb-a9e9-8f20ade2efcb) |  |
| 23 | 30/03/25 | Alejandro Gonzalez | Dark Mode (Modo Oscuro) | Funcional | Positivo | Modificar el color la interfaz | [Video](https://github.com/user-attachments/assets/4dc0fda1-c6e9-4ace-b5b6-2f965391fa1d) | [Issue 4](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/4) |
| 24 | 30/03/25 | Alejandro Gonzalez | Crear publicación (post) | Funcional | Positivo | Creación de una nueva publicación | [Video](https://github.com/user-attachments/assets/5e2c46ba-9720-4033-b74e-aa3bac2e7fb9) | [Issue 6](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/6) [Issue 5](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/5)|
| 25 | 30/03/25 | Alejandro Gonzalez | Crear publicación (post) | Funcional | Positivo | Es posible crear una publicación sin nombre | [Video](https://github.com/user-attachments/assets/45a2055f-3da2-4134-afe9-d2418e283284) | [Issue 6](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/6) [Issue 5](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/5)|
| 26 | 30/03/25 | Alejandro Gonzalez | Editar publicación (post) | Funcional | Positivo | Modificar el nombre de una publicación | [Video](https://github.com/user-attachments/assets/ddf1ebaf-ad4a-4cc2-abb2-14dc7a0f616c) | [Issue 6](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/6) [Issue 5](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/5) |
| 27 | 30/03/25 | Alejandro Gonzalez | Editar publicación (post) | Funcional | Positivo | Modificar el contenido de una publicación| [Video](https://github.com/user-attachments/assets/a2f98ceb-3f7c-4221-a5a9-2cf3b363e7fb) |[Issue 6](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/6) [Issue 5](https://github.com/jphernandezr1/MISW-4103-PRUEBAS-AUTOMATIZADAS/issues/5) |
| 28 | 30/03/25 | Alejandro Gonzalez | Actualizar perfil de usuario (Staff) | Funcional | Positivo | Modificar el nombre de usuario| [Video](https://github.com/user-attachments/assets/a1db6d79-ee29-4309-98bb-b61fb7717c8d) |  |
| 29 | 30/03/25 | Alejandro Gonzalez | Actualizar perfil de usuario (Staff) | Funcional | Positivo | Modificar el email de usuario| [Video](https://github.com/user-attachments/assets/e1cbec81-a661-474f-bb4e-1619ec85c271) |  |
| 30 | 30/03/25 | Alejandro Gonzalez | Actualizar perfil de miembro (Member) | Funcional | Positivo | Modificar el nombre de un miembro | [Video](https://github.com/user-attachments/assets/80bc9d87-48fe-4a8f-b57c-c6797952b475) |  |








