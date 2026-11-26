# Relai libp2p
Ce code vous permet de lancer votre propre nœud de relai libp2p pour vos applications basées sur SFIP ou OrbitDB.

[![Tests](https://github.com/reseau-constellation/relai-libp2p/actions/workflows/test.yml/badge.svg)](https://github.com/reseau-constellation/relai-libp2p/actions/workflows/test.yml)

## Installation
En premier lieu, fourchez ce projet et installez-le localement :

```sh
pnpm install
```

## Déploiement
Pour déployer votre propre serveur relai, suivre les instructions suivantes :

### Choisissez un fournisseur
Vous devrez choisir un fournisseur d'hébergement. [Back4App Containers](https://www.back4app.com/docs-containers) offre des options gratuites qui sont suffisamment puissantes pour ce relai. [Heroku](https://devcenter.heroku.com/articles/github-integration) offre également des options payantes.

Créez votre compte sur le site de votre fournisseur, puis choisissez de créer une nouvelle application avec l'addresse GitHub de la fourche de ce projet que vous avez créée ci-dessus.

### Génération de la clef secrète
1. Exécutez `pnpm lancer`.
2. Ouvrez le fichier `.env` qui vient d'être généré et copiez la valeur **secrète** dans les variables d'environnement ([Back4App](https://www.back4app.com/docs-containers/prepare-your-deployment), [Heroku](https://devcenter.heroku.com/articles/config-vars)) de votre fournisseur d'hébergement.

### Configuration du domaine
1. Choisissez un nom de domaine pour votre serveur relai. Ceci peut être un nom par défaut de votre fournisseur (p. ex., monprojet.b4a.run ou monprojet.herokuapp.com) ou bien votre propre domaine.
2. Copiez ce nom de domaine dans une variable d'environnement nommée `DOMAINE` sur votre fournisseur d'hébergement.

## Crédits
Beaucoup du code provient originalement de https://github.com/libp2p/js-libp2p-example-circuit-relay.

# 
https://docs.digitalocean.com/products/droplets/getting-started/recommended-droplet-setup/

https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-20-04

https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04#step-5-%E2%80%93-setting-up-server-blocks-(recommended)

https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-20-04

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-20-04



sudo mkdir -p /var/www/relai-ws-libp2p.xn--rseau-constellation-bzb.ca/html
sudo chown -R $USER:$USER /var/www/relai-ws-libp2p.xn--rseau-constellation-bzb.ca/html
sudo chmod -R 755 /var/www/relai-ws-libp2p.xn--rseau-constellation-bzb.ca

/etc/nginx/sites-available/relai-ws-libp2p.xn--rseau-constellation-bzb.ca
```
server {
        server_name relai-ws-libp2p.xn--rseau-constellation-bzb.ca;
        location / {
                proxy_pass http://localhost:12345;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
       }
        location /info/ {
                proxy_pass http://localhost:/;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }
        location /adresses/ {
                proxy_pass http://localhost:8000;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/relai-ws-libp2p.xn--rseau-constellation-bzb.ca/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/relai-ws-libp2p.xn--rseau-constellation-bzb.ca/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
    if ($host = relai-ws-libp2p.xn--rseau-constellation-bzb.ca) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


        listen 80;
        listen [::]:80;

        server_name relai-ws-libp2p.xn--rseau-constellation-bzb.ca;
    return 404; # managed by Certbot


}

```

sudo ln -s /etc/nginx/sites-available/xn--rseau-constellation-bzb.ca /etc/nginx/sites-enabled/

sudo nano /etc/nginx/nginx.conf
 -> server_names_hash_bucket_size 64;

sudo nginx -t

sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d relai-ws-libp2p.xn--rseau-constellation-bzb.ca


cd ~
curl -sL https://deb.nodesource.com/setup_26.x -o nodesource_setup.sh
sudo bash nodesource_setup.sh
sudo apt install nodejs
node -v
npm -v
sudo apt install build-essential

curl -fsSL https://get.pnpm.io | sh -
source /home/jma/.bashrc

git clone https://github.com/reseau-constellation/relai-libp2p.git
cd relai-libp2p
pnpm i

sudo npm install -g pm2
pm2 start pnpm --name "relai" -- lancer

pm2 startup systemd
pm2 save

systemctl status pm2-jma



// pm2 start pnpm --name serveur  -- lancer

```lancer.sh
#!/bin/bash

cd ~/relai-libp2p
pnpm lancer
```
nvm use stable

pm2 start lancer.sh --name serveur
pm2 monit

pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M

```.env
DOMAINE = mon.domaine.ca
```