FROM registry.fedoraproject.org/fedora:45@sha256:fe6ef4b1c3ea4d14ef8e6c3ea7f37626a77929d2fd763bda45753361509823ef

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
