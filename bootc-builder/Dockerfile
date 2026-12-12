FROM registry.fedoraproject.org/fedora:45@sha256:880882b72a8a2cb0ea385a00e5082b19b3310777157c335e3817c31ac9ae76e3

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
