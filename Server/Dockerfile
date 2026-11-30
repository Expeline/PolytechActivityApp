# Build stage: compiles PolyServer together with the shared PolytechCore package.
FROM swift:6.2-noble AS build
WORKDIR /src
COPY Package.swift ./
COPY Shared ./Shared
COPY Tests ./Tests
COPY Server/Package.swift Server/Package.resolved ./Server/
RUN cd Server && swift package resolve
COPY Server ./Server
RUN cd Server && swift build -c release --static-swift-stdlib \
    && mkdir /out && cp "$(swift build -c release --show-bin-path)/PolyServer" /out/

# Test stage: used by `docker compose run --rm tests`.
FROM build AS test
WORKDIR /src
CMD ["sh", "-c", "swift test && cd Server && swift test"]

# Runtime stage: small image with only the binary.
FROM ubuntu:noble AS run
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates tzdata curl \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --system --home /app vapor
WORKDIR /app
COPY --from=build /out/PolyServer ./
USER vapor
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --retries=5 CMD curl -fs http://localhost:8080/v1/health || exit 1
CMD ["sh", "-c", "./PolyServer migrate --yes && ./PolyServer serve --env production"]
