# Manual installation
- install node locally
- clone repo
- install dependecies(npm i)
-  start DB
    -  Docker run  -e POSTGRES_PASSWORD="mysecretpassword" -d -p 5432:5432 postgres
    -  go to neon.tech to get db url
- change .env and update url
- npx prisma migrate dev
- npx prisma generate 
- npm run build
- npm run start

# docker installation


# docker compose
