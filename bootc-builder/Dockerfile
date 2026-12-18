FROM registry.fedoraproject.org/fedora:45@sha256:ec61e465dfe1564a25464c78f4ab08deea77f1fb21081bc9ad3b2ec0b43e5db3

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
