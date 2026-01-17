FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# Install Go 1.24
RUN curl -LO https://go.dev/dl/go1.24.4.linux-amd64.tar.gz \
    && tar -C /usr/local -xzf go1.24.4.linux-amd64.tar.gz \
    && rm go1.24.4.linux-amd64.tar.gz

ENV PATH="/usr/local/go/bin:${PATH}"
