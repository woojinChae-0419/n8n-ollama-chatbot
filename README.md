# n8n + Ollama Local Chatbot

n8n과 Ollama를 Docker로 연동하여 로컬 LLM 챗봇을 구현하는 프로젝트입니다.

## 구성

| 서비스 | 포트 | 역할 |
|--------|------|------|
| n8n | 5678 | 워크플로우 자동화 (Webhook → Ollama) |
| Ollama | 11434 | 로컬 LLM 실행 (llama3.2:1b) |

## 실행 방법

```bash
# Ollama 시작
docker-compose up -d

# 모델 pull (최초 1회)
docker exec ollama ollama pull llama3.2:1b
```

## 챗봇 사용

```bash
curl -X POST http://localhost:5678/webhook/chat \
  -H "Content-Type: application/json" \
  -d '{"prompt": "안녕! 자기소개 해줘"}'
```

## Workflow 구조

```
Webhook (POST /webhook/chat)
    ↓
HTTP Request → Ollama API (llama3.2:1b)
    ↓
응답 반환
```
