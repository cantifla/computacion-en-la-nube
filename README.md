# computacion-en-la-nube
"Este repositorio contiene la documentación y ejecución práctica de un laboratorio avanzado de infraestructura y contenedores. A lo largo del proyecto, se despliega un servidor web NGINX utilizando volúmenes persistentes para alojar contenido HTML estático. Además, se implementa Portainer CE, conectándolo al socket local para habilitarlo.
GITHUB_USER="PON_TU_USUARIO_AQUI"
GITHUB_EMAIL="tu_correo@unphu.edu.do"

mkdir -p ~/laboratorio_docker_pepe && cd ~/laboratorio_docker_pepe

git config --global user.name "Pepe (20240318)"
git config --global user.email "$GITHUB_EMAIL"

cat << 'EOF' > README.md
# Laboratorio de Infraestructura y Contenedores con Docker 🐳

Este repositorio contiene la documentación y comandos utilizados para el despliegue de infraestructura basada en contenedores.

## Práctica 1: Servidor Web NGINX con Volumen Persistente
```bash
sudo apt update && sudo apt install docker.io -y
sudo docker pull nginx
sudo mkdir -p /home/website
sudo chmod -R 755 /home/website
sudo bash -c 'echo "<h1>Hola, soy Pepe. Matricula: 20240318</h1>" > /home/website/index.html'
sudo docker run -d --name mi_web -p 8888:80 -v /home/website:/usr/share/nginx/html nginx
```

## Práctica 2: Administración Gráfica con Portainer
```bash
sudo docker volume create portainer_data
sudo docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```

## Práctica 3: Orquestación de WordPress con Docker-Compose
```bash
sudo apt install docker-compose -y
# Se utiliza un archivo docker-compose.yml con los servicios de MySQL y WordPress.
sudo docker-compose up -d
```
EOF

git init
git add README.md
git commit -m "feat: despliegue de Docker, NGINX, Portainer y WordPress"
git branch -M main
git remote add origin https://${GITHUB_USER}@[github.com/$](https://github.com/$){GITHUB_USER}/laboratorio-docker.git

echo -e "\n\033[1;32m[✓] ¡CÓDIGO GENERADO Y GIT CONFIGURADO!\033[0m"
echo -e "\033[1;33m[!] Para enviar esto a tu GitHub, ejecuta:\033[0m"
echo -e "git push -u origin main\n"
