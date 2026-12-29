FROM registry.fedoraproject.org/fedora:45@sha256:6c31b01881a9df4df772618565cce0d229b7093a120b4d16d6ad809d29a13553

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
