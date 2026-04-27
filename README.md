#  Práctica 1: Servidores Web con Nginx y Docker

##  Datos del estudiante
- Nombre: Carlos Joel Benavides Quintuña
- Carrera: Desarrollo de Software
- Ciudad: Cuenca

---

##  Objetivo
Crear y personalizar dos servidores web usando contenedores Docker con Nginx.

---

##  Herramientas utilizadas
- Docker Desktop
- Nginx
- Visual Studio Code
- Sistema operativo: Windows

---

##  Procedimiento

### 🔹 1. Creación de contenedores

```bash
docker run -d --name nginx1 -p 8089:80 nginx
docker run -d --name nginx2 -p 8090:80 nginx

docker cp nginx1:/usr/share/nginx/html/index.html ./index1.html
docker cp nginx2:/usr/share/nginx/html/index.html ./index2.html

Servidor 1 Información institucional
Edición de archivos

<h1>Servidor N1</h1>
<p>Instituto: Instituto Superior Tecnologico Particular Sudamericano</p>
<p>Carrera: Desarrollo de Software</p>
<p>Materia: Tendencias Tecnologicas</p>


Servidor 2 (Información personal)

<h1>Servidor N2</h1>
<p>Nombre: Carlos Joel Benavides</p>
<p>Ciudad: Cuenca</p>
<p>Carrera: Desarrollo de Software</p>

docker cp index1.html nginx1:/usr/share/nginx/html/index.html
docker cp index2.html nginx2:/usr/share/nginx/html/index.html

Resultados
Servidor 1: http://localhost:8089
Servidor 2: http://localhost:8090

Ambos servidores muestran contenido personalizado correctamente.