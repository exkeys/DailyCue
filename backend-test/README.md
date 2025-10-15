# AI Chat App Backend - Test Version

이 폴더는 새로운 AI 모델을 테스트하기 위한 백엔드 서버입니다.

## 주요 변경사항

- **포트**: 5002 (기존: 5001)
- **Swagger URL**: http://localhost:5002/api-docs
- **API 제목**: "AI Chat App API (TEST)"
- **버전**: 2.0.0
- **AI 모델 설정**: 
  - max_tokens: 350 (기존: 280)
  - temperature: 0.7 (기존: 0.6)

## 실행 방법

```bash
cd backend-test
npm install
npm start
```

## Render 배포

새로운 Render 서비스로 배포:
- 서비스명: emotions-test-ai
- URL: https://emotions-test-ai.onrender.com

## AI 모델 변경

`services/chatService.js`에서 모델을 변경할 수 있습니다:

```javascript
model: 'gpt-4o-mini', // 다른 모델로 변경 가능
```

사용 가능한 모델:
- gpt-4o-mini (현재)
- gpt-4o
- gpt-3.5-turbo
- 기타 OpenAI 모델

## 기존 서버와의 차이점

1. **독립적인 포트**: 기존 서버(5001)와 충돌하지 않음
2. **별도 Swagger 문서**: 테스트 전용 API 문서
3. **수정 가능한 AI 설정**: 모델, 토큰 수, 창의성 등 조정 가능
4. **별도 Render 배포**: 기존 프로덕션 서버와 독립적
