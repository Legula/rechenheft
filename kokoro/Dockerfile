# Kokoro-Martin: deutsche Stimme "Martin" (Kokoro-82M als ONNX) mit OpenAI-kompatiblem /v1/audio/speech.
# Baut den Server aus dem Hugging-Face-Repo Godelaune/Kokoro-82M-ONNX-German-Martin (Apache 2.0).
# Modell und Serverdateien werden beim Bauen direkt geladen (ca. 330 MB), Git LFS ist nicht nötig.
FROM python:3.11-slim-bookworm

ARG HF_REPO=Godelaune/Kokoro-82M-ONNX-German-Martin
# Fester Stand: hier eine Commit-Kennung eintragen, wenn der Server später nicht mehr mit main bauen soll
ARG HF_REV=main

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl espeak-ng libsndfile1 \
 && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir fastapi "uvicorn[standard]" numpy kokoro-onnx==0.5.0

WORKDIR /app
RUN set -e; for f in kokoro-martin.onnx voices-martin.npz onnx-docker/main.py onnx-docker/tts_normalizer.py german_text_rules.py; do \
      curl -fSL --retry 3 -o "/app/$(basename "$f")" "https://huggingface.co/${HF_REPO}/resolve/${HF_REV}/${f}"; \
    done; \
    test "$(stat -c %s /app/kokoro-martin.onnx)" -gt 100000000

EXPOSE 8881
HEALTHCHECK --interval=60s --timeout=5s --start-period=120s CMD curl -fsS http://127.0.0.1:8881/v1/audio/voices || exit 1
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8881", "--loop", "uvloop", "--http", "httptools"]
