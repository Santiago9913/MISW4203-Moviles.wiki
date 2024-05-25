## Weekly
[Semana 7](https://uniandes-my.sharepoint.com/:v:/r/personal/cc_pinzonh1_uniandes_edu_co/Documents/Grabaciones/Weekly%20Moviles-20240513_201616-Meeting%20Recording.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=0qDQiH)

[Semana 8](https://uniandes-my.sharepoint.com/:v:/r/personal/s_fajardot_uniandes_edu_co/Documents/Grabaciones/Weekly%20Moviles-20240520_202549-Meeting%20Recording.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=Lex0TG)
## Retrospectiva sprint 2
[Tablero](https://miro.com/app/board/uXjVKH366Os=/)
## Burndown Chart iteración 2
![image](https://github.com/Santiago9913/MISW4203-Moviles/assets/142235794/d2909207-0fa9-4c97-b90e-fb023cdf42a7)
## Reflexión de la estimación de la iteración 2
En la gráfica del burndown chart se evidencia que durante la mayor parte del sprint estuvimos por debajo de la línea estimada. Esto se debe a que como equipo nos propusimos terminar las historias de usuario del sprint para poder dedicar más tiempo a las tareas restantes (caché, perfilamiento, micro-optimizaciones, etc.). Aunque no se logró el resultado esperado en el producto final, concluimos que fue un sprint en el que se avanzó significativamente y en el que se cumplieron la mayoría de las metas propuestas.
## Micro optimizaciones
[Documento de resumen](https://uniandes-my.sharepoint.com/:w:/g/personal/df_hernandezp12_uniandes_edu_co/EZQf_x7S4ERGrAG98TZazHYBdMCVsfgqFOjNP4qJBYwrWw?email=j.castanov%40uniandes.edu.co&e=8r1aEM)

## Revisión de accesibilidad
[Documento de resumen](https://uniandes-my.sharepoint.com/:w:/g/personal/df_hernandezp12_uniandes_edu_co/EVRO2tRUaZNLgCHUuR4jDxMBiaCYFtjQtyeRMALuYuRBmQ?email=j.castanov%40uniandes.edu.co&e=FWngjK)

## Reporte de perfilamiento
[Documento de resumen](https://uniandes-my.sharepoint.com/:w:/g/personal/s_fajardot_uniandes_edu_co/EZoUOktOwrVIivqmwse3Dc0BWlG0gMh7lXW8dKM1kftjvg?e=G5tUyE)

## Inventario de incidencias
[Incidencias / Bugs](https://github.com/Santiago9913/MISW4203-Moviles/labels/bug)

## Estrategia de pruebas
[Documento de resumen](https://uniandes-my.sharepoint.com/:w:/g/personal/j_dejesus_uniandes_edu_co/Ed0ya_yHAc5DpUkbNjom1GUB8BugjgTAnHYO2igLr0roZA?email=j.castanov%40uniandes.edu.co&e=2aaWx1)

[Pruebas automatizadas aleatorias - monkeys - Testlab](https://github.com/Santiago9913/MISW4203-Moviles/wiki/Pruebas-automatizadas-aleatorias)

## Diseños
### Diagrama de contexto
![image](https://github.com/Santiago9913/MISW4203-Moviles/assets/142267769/925ef57f-b3eb-4e08-a83d-ccc36c2e729d)

### Diagrama de componentes 

![Component Diagram1](https://github.com/Santiago9913/MISW4203-Moviles/assets/142267769/d5da4684-0eff-4d5f-9708-587389bb4a98)


### Diagrama de paquetes

![image](https://github.com/Santiago9913/MISW4203-Moviles/assets/142267769/26ffc4db-a662-436a-9471-8f5490912f2a)


### Diagrama de clases

![Class Diagram vinilos](https://github.com/Santiago9913/MISW4203-Moviles/assets/142267769/96c8bc12-63a7-4dea-9aaa-ddfe1b85f93f)


## Deuda técnica
* **Cache**

Según comentarios de la entrega #2 se debe implementar cache para todas las historias de usuario.  

**Antes del ajuste:**

El componente Repository asociado a los componentes (Album, Artist y Collector) cada que eran invocados realizaban los llamados al backend. 

**Después de ajuste:**

Cada Repository implementa un cache en memoria. Dicho cache soporta las operaciones necesarias para cubrir las historias de usuario. 

* **ANRs y Memory Leaks**

Según comentarios de la entrega #2 se debe hacer un correcto uso de coroutinas, donde el viewmodel es el encargado de hacer el llamado de las suspend fuctions por medio del viewmodelscope. 

**Antes del ajuste:**

Cada vista del composable era en responsable de manejar el scope de los llamados a los repositorios.  

**Despues de los ajustes:**

Cada ViewModel de cada componente (Album, Artist y Collector) son los encargados de gestionar el viewModelScope con un thread IO. 

[PR relacionado](https://github.com/Santiago9913/MISW4203-Moviles/pull/84)