# Hasnain Ayaz – Portfolio (Docker + Nginx)

## Ubuntu par Docker install (sirf pehli baar)
    sudo apt update
    sudo apt install -y docker.io docker-compose-v2
    sudo systemctl enable --now docker
    sudo usermod -aG docker $USER   # phir logout/login karein

## Chalane ka tareeqa
    cd hasnain-portfolio-docker
    docker compose up -d --build

Browser mein kholein: http://localhost:8080

## Useful commands
    docker compose logs -f      # logs dekhein
    docker compose down         # band karein
    docker compose up -d --build  # index.html badalne ke baad dobara build

## Website edit karna
`site/index.html` badlein, phir `docker compose up -d --build` chalayein.

## Note
Fonts (Google Fonts) aur 3D laptop (three.js, cdnjs) internet se load hote hain,
isliye browser ko internet chahiye.
