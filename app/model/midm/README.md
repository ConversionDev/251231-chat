# Midm 모델 사용 가이드

## 개요

Midm 모델을 LLMFactory에 등록하여 사용할 수 있습니다.

## 모델 파일 위치

모델 파일들은 `api/app/model/midm/` 디렉토리에 있어야 합니다:
- `config.json`
- `model.safetensors`
- `tokenizer.json`
- `tokenizer_config.json`
- 기타 필요한 파일들

## 사용 방법

### 1. 모델 로드 및 등록

`api_server.py`의 `startup_event`에서 모델을 로드하고 등록합니다:

```python
from app.model.midm import load_midm_model

@app.on_event("startup")
async def startup_event():
    # Midm 모델 로드 및 등록
    load_midm_model(
        model_path=None,  # None이면 현재 디렉토리(midm/) 사용
        register=True,   # LLMFactory에 등록
        is_default=True  # 기본 모델로 설정
    )

    # 나머지 초기화...
```

### 2. 환경 변수로 설정

`.env` 파일에서 기본 모델을 설정:

```env
DEFAULT_LLM_MODEL=midm
```

### 3. 직접 사용

```python
from app.model.midm import MidmLLM

# 모델 생성
model = MidmLLM(
    model_path="path/to/midm",  # 또는 None (현재 디렉토리 사용)
    device_map="auto",
    torch_dtype="auto",
)

# 텍스트 생성
response = model.invoke("안녕하세요!")
print(response)

# LangChain 모델로 사용
langchain_model = model.get_langchain_model()
```

## 주의사항

1. **trust_remote_code=True**: Midm 모델은 `trust_remote_code=True`가 필수입니다.
2. **메모리**: 모델이 크므로 충분한 메모리가 필요합니다.
3. **디바이스**: GPU가 있으면 자동으로 사용됩니다 (`device_map="auto"`).

## 문제 해결

- 모델 로드 실패: 모델 파일이 `midm/` 디렉토리에 있는지 확인
- 메모리 부족: `device_map="cpu"`로 변경하거나 모델을 양자화
- LangChain 호환성: `langchain-community` 패키지 설치 필요
