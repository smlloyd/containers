FROM registry.fedoraproject.org/fedora:45@sha256:057c0e26676a9ce3e3ecea57357758139647878d2b4f76152988bd4d06362feb

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
