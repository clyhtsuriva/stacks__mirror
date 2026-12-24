FROM ghcr.io/void-linux/void-glibc@sha256:29553a65c00385e351b6cf4991a59f5197294f5729b87395ac122614626828b0

LABEL xyz.adjutor.keep="true"

RUN xbps-install -Suy xbps && \
    xbps-install -Sy age-1.4.0_1 && \
    xbps-remove -O && \
    rm -rf /var/cache/xbps/*

USER 65534:65534

ENTRYPOINT ["/usr/bin/age"]
