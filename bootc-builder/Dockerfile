FROM registry.fedoraproject.org/fedora:45@sha256:d43052516a129d5623a3d294272a4af345b33fa6668d28e59be16eefde1bed5c

RUN dnf -y install podman buildah skopeo subscription-manager && \
    dnf clean all
