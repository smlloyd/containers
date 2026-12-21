FROM registry.fedoraproject.org/fedora:45@sha256:074216df519cc535eb1e659be3c9a3f9286f5d178c87bc28f2e366de364261aa

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
