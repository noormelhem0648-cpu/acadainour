# Hugging Face Space for the Noura AI backend.
# The Space holds only this file and README.md; the code (including the
# book indexes) is pulled from the public GitHub repo at build time.
# To deploy a new version: Space Settings -> Factory rebuild.
FROM python:3.11-slim

RUN apt-get update && apt-get install -y --no-install-recommends git && rm -rf /var/lib/apt/lists/*

RUN useradd -m -u 1000 user
USER user
ENV PATH=/home/user/.local/bin:$PATH
WORKDIR /home/user

RUN git clone --depth 1 https://github.com/noormelhem0648-cpu/acadainour.git app

WORKDIR /home/user/app/backend
RUN pip install --no-cache-dir --user -r requirements.txt

EXPOSE 7860
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "7860"]
