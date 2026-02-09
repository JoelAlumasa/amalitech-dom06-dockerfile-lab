# DOM06 - Dockerfile Lab (Flask)

<!-- PR review test -->

## Build
docker build -t flask-app .

## Run
docker run -d -p 5000:5000 --name flask-app-container flask-app

## Test
curl http://localhost:5000/

## Stop / Remove
docker stop flask-app-container
docker rm flask-app-container
