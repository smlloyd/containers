FROM registry.fedoraproject.org/fedora:45@sha256:9e74c1bcea5afb52fea10ec755be5bb08454d4bcd8df496df82789d59129d725

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
