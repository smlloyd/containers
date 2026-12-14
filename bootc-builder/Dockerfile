FROM registry.fedoraproject.org/fedora:45@sha256:39f697f9b73c464b15200cc4bdd541440724a4c7b9b4322df337a9d6e6f51f91

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
