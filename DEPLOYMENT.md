##  `DEPLOYMENT.md`
```markdown
# Deployment Guide

##  Backend (AWS EC2)
1. Connect to EC2 instance:
   ```bash
   ssh ubuntu@<EC2-IP>

cd ~/farm-backend
pm2 start server.js --name backend
pm2 save
pm2 startup

##  setup nginx reverse proxy

server {
    server_name api.myfarmstead.link;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
## enable ssl with certtbot
sudo certbot --nginx -d api.myfarmstead.link
