FROM registry.fedoraproject.org/fedora:45@sha256:cb7fd37191c41f7585538a46eb16ebd54b22196bddc02c9820dbcc837578ffc9

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
