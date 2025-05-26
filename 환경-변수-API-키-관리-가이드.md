# 환경 변수 기반 API 키 관리 가이드

이 프로젝트는 외부 API(Gemini, OpenWeatherMap)와 통신하기 위해 **API 키**를 사용합니다.  
API 키는 코드에 직접 노출하지 않고, 환경 변수(Environment Variable)를 통해 안전하게 관리합니다.

---

## 코드 설명
```python3
import os

GEMINI_API_KEY = os.environ.get("GOOGLE_API_KEY")

OPEN_WEATHER_MAP_API_KEY = os.environ.get("OPEN_WEATHER_MAP_API_KEY")
```

- `os.environ.get("환경변수명")`은 시스템의 환경 변수에서 해당 이름의 값을 읽어옵니다.
- `GEMINI_API_KEY`에는 Google Gemini API 키가,  
  `OPEN_WEATHER_MAP_API_KEY`에는 OpenWeatherMap API 키가 각각 저장됩니다.
- 만약 환경 변수에 값이 없으면, 두 변수 모두 `None`이 됩니다.

---

## 환경 변수 설정 방법

### 1. Windows에서 환경 변수 설정 (시스템 환경 변수 편집)
- "내 PC" → "속성" → "고급 시스템 설정" → "환경 변수"에서  
  새 환경 변수로 각각 추가하세요

### 2. Windows PowerShell에서 Setx 명령어 사용
- `setx GOOGLE_API_KEY YOUR_GOOGLE_API_KEY`
: YOUR_GOOGLE_API_KEY에 **당신의 API키**를 넣으시면 됩니다.
