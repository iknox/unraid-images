# clef-flash-llama
#
# Cloudflare clef-flash (9B decision model) served via llama.cpp on AMD Strix
# Halo (gfx1151) with ROCm 10.0. Exposes /v1/systemone on :8080 and a static
# System One tester UI on :8081.
#
# Base: kyuz0 Strix Halo toolbox (ROCm 10.0). llama-server is provided by the
# base image; this wrapper adds the tester UI and a configurable start script.

FROM docker.io/kyuz0/amd-strix-halo-toolboxes:rocm-10.0

LABEL org.opencontainers.image.source="https://github.com/iknox/unraid-images" \
      org.opencontainers.image.description="Cloudflare clef-flash decision model (llama.cpp /v1/systemone) for AMD Strix Halo" \
      org.opencontainers.image.licenses="MIT"

# python3 serves the static tester UI on :8081. Install only if missing.
RUN if ! command -v python3 >/dev/null 2>&1; then \
      dnf install -y --setopt=install_weak_deps=False python3 && dnf clean all; \
    fi

COPY start.sh /app/start.sh
COPY tester /app/tester
RUN chmod +x /app/start.sh

EXPOSE 8080 8081
ENTRYPOINT ["/bin/bash", "/app/start.sh"]
CMD []
