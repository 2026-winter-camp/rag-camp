# 1일차에 만든 이미지를 그대로 이어받기
FROM rag-jupyter

# torch는 용량이 큰 GPU용 대신 CPU용으로 설치
RUN pip install --no-cache-dir torch torchvision --index-url https://download.pytorch.org/whl/cpu
RUN pip install --no-cache-dir sentence-transformers==6.3.0 transformers==5.27.1 pillow pillow-heif

# 4교시 웹 화면용 (python-multipart: 폼과 사진 받기, jinja2: HTML 템플릿)
RUN pip install --no-cache-dir fastapi==0.128.0 uvicorn==0.40.0 python-multipart==0.0.20 jinja2

# 내려받은 모델을 볼륨(내 컴퓨터)에 저장 → 컨테이너를 지워도 다시 받지 않음
ENV HF_HOME=/workspace/hf_cache

EXPOSE 5001
