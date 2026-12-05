FROM --platform=linux/amd64 ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates curl python3 && rm -rf /var/lib/apt/lists/*
ARG WISE_VERSION=1.0.6-beta.6
RUN curl -fL "https://github.com/WISE-Developers/WISE_Application/releases/download/${WISE_VERSION}/wise-ubuntu2204-${WISE_VERSION}.deb" -o /tmp/wise.deb && apt-get update && apt-get install -y /tmp/wise.deb && sha256sum /tmp/wise.deb > /wise-package.sha256 && dpkg-query -W > /installed-packages.txt && rm -rf /var/lib/apt/lists/* /tmp/wise.deb
RUN apt-get update && apt-get install -y --no-install-recommends git libgomp1 && rm -rf /var/lib/apt/lists/*
WORKDIR /run
CMD ["wise", "--help"]
