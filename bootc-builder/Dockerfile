FROM registry.fedoraproject.org/fedora:45@sha256:d6fed9d867dfa666f09fb8b1a2447b8e80bc63fefd59c6b2e1860232f19605e3

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
