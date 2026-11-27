# Lab 8 — RAG testing

Windows PowerShell; start Docker Desktop and use Node.js 24 LTS. If native Ollama is running on port 11434, quit it first. Check docker ps -a for an existing container named ollama; do not delete unrelated containers.

```powershell
docker --version
node -v
git --version
docker system df
docker run -d --name ollama -v ollama:/root/.ollama -p 127.0.0.1:11434:11434 --memory=2g --cpus=2 ollama/ollama:0.40.16
docker ps
docker exec ollama ollama --version
docker exec ollama ollama pull qwen3:0.6b
docker exec ollama ollama list
docker exec ollama ollama run qwen3:0.6b --think=false "Say hello"
npx --yes promptfoo@0.121.17 --version
New-Item -ItemType Directory -Force results
npx --yes promptfoo@0.121.17 eval --no-cache -j 1 -o results/run1.json
npx --yes promptfoo@0.121.17 eval --no-cache -j 1 -o results/run2.json
npx --yes promptfoo@0.121.17 view
```

13 cases × 2 prompts per run. TC-01–08 main assignment; TC-09–13 individual assignment (fictional library). No cloud judge. Capture actual output, including failed cases. If there are no failures, add harder cases. For optional cleanup, only if the container and volume belong to this lab: `docker stop ollama`, `docker rm ollama`, `docker volume rm ollama`, `docker rmi ollama/ollama:0.40.16`, then `docker ps -a` and `docker volume ls`. The volume removal deletes downloaded models.
