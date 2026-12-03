# Image for the local-patches branch: the official jumpserver/chen image with
# /usr/local/bin/chen-go replaced by this branch's build. The build stage is the
# one of the repository's own Dockerfile (same base image and flags); wisp, the
# entrypoint and the rest stay as released.

ARG JMS_VERSION
ARG CHEN_BASE_IMAGE=jumpserver/chen-base:20261117_081404

FROM ${CHEN_BASE_IMAGE} AS build
ARG TARGETARCH
ARG JMS_VERSION
WORKDIR /opt/chen
COPY go.mod go.sum ./
COPY third_party/ ./third_party/
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY cmd/ ./cmd/
COPY internal/ ./internal/
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build,id=chen-go-${TARGETARCH} \
    GOMAXPROCS=2 GOMEMLIMIT=1GiB CGO_ENABLED=1 go build -p=2 -trimpath \
      -ldflags="-s -w -X main.version=${JMS_VERSION}-patched" -o /out/chen-go ./cmd/chen-go

FROM jumpserver/chen:${JMS_VERSION}-ce
COPY --from=build /out/chen-go /usr/local/bin/chen-go
