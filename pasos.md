docker build -t mi-app-web:latest .
docker run -d -p 8080:80 -- name mi-contenedor mi-app-web:latest
docker stop mi-contenedor && docker rm mi-contenedor

docker tag mi-app-web:latest gos2000/mi-app-web:latest

1 docker login -u tuusuario
2 docker push tuusuario / mi - app - web : latest


docker push gos2000/mi-app-web:latest
