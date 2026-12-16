FROM registry.fedoraproject.org/fedora:45@sha256:0005c3654f184a2d37d45c1e9d9ab9e036b810af02b02d689aef0949bcf73b4a

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
