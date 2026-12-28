# 컨테이너 안에 파이썬 3.12가 설치된 리눅스 환경을 준비
FROM python:3.12

# 그래프에서 한글이 깨지지 않도록 나눔 폰트 설치
RUN apt-get update && apt-get install -y fonts-nanum && rm -rf /var/lib/apt/lists/*

# 앞으로 작업할 폴더
WORKDIR /workspace

# 1~2일차에 필요한 라이브러리
RUN pip install --no-cache-dir jupyter numpy tiktoken chromadb pymupdf4llm google-genai anthropic python-dotenv scikit-learn matplotlib

EXPOSE 3333

CMD ["jupyter", "notebook", "--ip=0.0.0.0", "--port=3333", "--allow-root"]
