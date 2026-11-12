# syntax=docker/dockerfile:1
#
# File Browser — development image (Go + Air; Vite runs on the host).
# Source code is bind-mounted at runtime; use docker/dev/compose.yaml.

ARG GO_VERSION=1.27

FROM golang:${GO_VERSION}-alpine

ENV GOPATH=/go \
    CGO_ENABLED=0 \
    GOFLAGS=-buildvcs=false

RUN apk add --no-cache git && \
    go install github.com/air-verse/air@latest && \
    mkdir -p /srv /database

WORKDIR /app
