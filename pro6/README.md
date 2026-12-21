docker build -t pro6 .

docker tag pro6 prabha04/pro6:latest

docker login -u prabha04

docker push prabha04/pro6:latest

docker tag pro6 ghcr.io/PrabhaB1210/pro6:latest

export GITHUB_PAT=token

echo "$GITHUB_PAT" | docker login ghcr.io -u PrabhaB1210 --password-stdin

docker push ghcr.io/prabhab1210/pro6:latest

git init

git add .

git commit -m "Initial commit"

git branch -M main

git push -u origin main
