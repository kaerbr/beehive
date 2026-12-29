FROM alpine:3.25

ARG TALOS_VERSION=v1.15.0
ARG FLUX_VERSION=v2.10.2
ARG SOPS_VERSION=v3.13.3
ARG AGE_VERSION=v1.4.0
ARG AGE_SHA256=63d2f666efd5456eff86c956449ecb322f2b6eb6c5a5af4714ebb318650867cd

# Install packages and download tools with checksum verification
RUN apk add --no-cache bash grep yq-go nano git kustomize kubectl k9s helm \
    # talosctl with checksum
    && wget -q "https://github.com/siderolabs/talos/releases/download/${TALOS_VERSION}/sha256sum.txt" -O /tmp/talos-checksums.txt \
    && wget -q "https://github.com/siderolabs/talos/releases/download/${TALOS_VERSION}/talosctl-linux-amd64" -O /tmp/talosctl-linux-amd64 \
    && grep "talosctl-linux-amd64$" /tmp/talos-checksums.txt | (cd /tmp && sha256sum -c -) \
    && mv /tmp/talosctl-linux-amd64 /usr/local/bin/talosctl \
    && chmod +x /usr/local/bin/talosctl \
    && rm /tmp/talos-checksums.txt \
    # flux with checksum
    && FLUX_VERSION_NOV=${FLUX_VERSION#v} \
    && wget -q "https://github.com/fluxcd/flux2/releases/download/${FLUX_VERSION}/flux_${FLUX_VERSION_NOV}_checksums.txt" -O /tmp/flux-checksums.txt \
    && wget -q "https://github.com/fluxcd/flux2/releases/download/${FLUX_VERSION}/flux_${FLUX_VERSION_NOV}_linux_amd64.tar.gz" -O /tmp/flux_${FLUX_VERSION_NOV}_linux_amd64.tar.gz \
    && grep "flux_${FLUX_VERSION_NOV}_linux_amd64.tar.gz" /tmp/flux-checksums.txt | (cd /tmp && sha256sum -c -) \
    && tar -C /tmp -xzf /tmp/flux_${FLUX_VERSION_NOV}_linux_amd64.tar.gz \
    && mv /tmp/flux /usr/local/bin/flux \
    && chmod +x /usr/local/bin/flux \
    && rm /tmp/flux-checksums.txt /tmp/flux_${FLUX_VERSION_NOV}_linux_amd64.tar.gz \
    # sops with checksum
    && wget -q "https://github.com/getsops/sops/releases/download/${SOPS_VERSION}/sops-${SOPS_VERSION}.checksums.txt" -O /tmp/sops-checksums.txt \
    && wget -q "https://github.com/getsops/sops/releases/download/${SOPS_VERSION}/sops-${SOPS_VERSION}.linux.amd64" -O /tmp/sops-${SOPS_VERSION}.linux.amd64 \
    && grep "sops-${SOPS_VERSION}.linux.amd64$" /tmp/sops-checksums.txt | (cd /tmp && sha256sum -c -) \
    && mv /tmp/sops-${SOPS_VERSION}.linux.amd64 /usr/local/bin/sops \
    && chmod +x /usr/local/bin/sops \
    && rm /tmp/sops-checksums.txt \
    # age with pinned checksum (upstream publishes no checksums file)
    && wget -q "https://github.com/FiloSottile/age/releases/download/${AGE_VERSION}/age-${AGE_VERSION}-linux-amd64.tar.gz" -O /tmp/age.tar.gz \
    && echo "${AGE_SHA256}  /tmp/age.tar.gz" | sha256sum -c - \
    && tar -C /tmp -xzf /tmp/age.tar.gz \
    && mv /tmp/age/age /tmp/age/age-keygen /usr/local/bin/ \
    && chown root:root /usr/local/bin/age /usr/local/bin/age-keygen \
    && rm -r /tmp/age /tmp/age.tar.gz

ARG USERNAME=vscode
ARG USER_UID=1000
ARG USER_GID=${USER_UID}

RUN addgroup -g ${USER_GID} ${USERNAME} && adduser -u ${USER_UID} -G ${USERNAME} -s /bin/bash -D ${USERNAME}

USER ${USERNAME}
WORKDIR /home/${USERNAME}

ENV EDITOR="code --wait"
