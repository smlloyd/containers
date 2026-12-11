FROM registry.fedoraproject.org/fedora:45@sha256:b3b438b89e562a9a3a9b4fb0fc3ad011a9e251dc9d4212d4bc0f0d18ec407fc7

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
