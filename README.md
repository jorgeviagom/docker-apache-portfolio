# 🌐 Portfolio Web con Docker y Apache

Portfolio personal desplegado utilizando Apache HTTP Server
dentro de un contenedor Docker.

## 🚀 Características

- Servidor web Apache containerizado
- Página web estática HTML
- Despliegue mediante Docker
- Acceso vía navegador

## 🛠️ Tecnologías utilizadas

- Docker
- Apache HTTP Server (httpd)
- HTML
- Linux

## ▶️ Cómo ejecutar

```bash
docker build -t portfolio .
docker run -d -p 8080:80 portfolio
