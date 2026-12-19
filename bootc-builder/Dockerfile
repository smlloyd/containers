FROM registry.fedoraproject.org/fedora:45@sha256:16145613663a5e031a1c63d18496399a5a3479833d306c039d8f8c337cae66e3

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
