# FastAPI - Módulo 1
 
Este es mi primer proyecto con **FastAPI**, donde construí un CRUD sencillo para manejar productos.  
Se pueden crear, listar, actualizar y borrar registros usando endpoints REST.
 
## Cómo correrlo
 
1. Activa el entorno virtual:
   ```bash
   .\venv\Scripts\Activate.ps1
   ```
 
2. Inicia el servidor:
   ```bash
   uvicorn app.main:app --reload
   ```
 
3. Abre el navegador en:
   ```
   http://127.0.0.1:8000/docs
   ```
 
## Endpoints principales
 
| Método   | Ruta               | Descripción                  |
|----------|--------------------|------------------------------|
| `POST`   | `/products`        | Crear producto               |
| `GET`    | `/products`        | Listar productos             |
| `GET`    | `/products/{id}`   | Consultar producto por ID    |
| `PUT`    | `/products/{id}`   | Actualizar producto          |
| `DELETE` | `/products/{id}`   | Borrar producto              |
 
## Capturas

<img width="1918" height="1199" alt="Actualizar producto (PUT1)" src="https://github.com/user-attachments/assets/784cdbff-1507-43c9-b3d5-9be7e86eb577" />
<img width="1919" height="1195" alt="Actualizar producto (PUT)" src="https://github.com/user-attachments/assets/7e681ea7-9021-4e3e-b36d-c3e69e01a75b" />
<img width="1919" height="1191" alt="producto por ID (GET)" src="https://github.com/user-attachments/assets/6e6d0a5c-59d7-4dc7-83a9-8b3890ebc541" />
<img width="1919" height="1199" alt="Producto con ID" src="https://github.com/user-attachments/assets/cdb347d9-5e42-4ed4-8e46-33b4cb0ff90f" />
<img width="1908" height="1190" alt="Producto (POST)" src="https://github.com/user-attachments/assets/c090eadd-656a-4b86-a208-455991c29d0d" />
<img width="1917" height="1192" alt="DELETE" src="https://github.com/user-attachments/assets/bd1f8115-f04f-4bfc-962d-fc013249a59d" />
<img width="1918" height="1199" alt="Codigo" src="https://github.com/user-attachments/assets/3614acc1-09e8-43ac-ab74-d4b689e151fc" />

---
##   Autor

**Julian Esneyder Machado Garzón**
Aprendiz — Análisis y Desarrollo de Software · SENA

---

##   Instructor

**JEYSSON CONTRERAS**
SENA — Servicio Nacional de Aprendizaje


