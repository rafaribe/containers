ARG VERSION
FROM docker.io/onerahmet/openai-whisper-asr-webservice:${VERSION}

USER root

ENV HOME=/home/whisper \
    XDG_CACHE_HOME=/home/whisper/.cache \
    HF_HOME=/home/whisper/.cache/huggingface

RUN mkdir -p /home/whisper/.cache && \
    chown -R 1000:1000 /home/whisper

USER 1000:1000

LABEL org.opencontainers.image.source="https://github.com/rafaribe/containers"
# Keep the upstream webservice entrypoint so HTTP smoke tests exercise startup.
