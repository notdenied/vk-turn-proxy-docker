# Use the official Golang alpine image as the builder stage
FROM golang:1.25.5-alpine AS builder

# Install git to clone the repository
RUN apk add --no-cache git

# Set the working directory inside the container
WORKDIR /app

# Clone the repository directly from GitHub
RUN git clone https://github.com/cacggghp/vk-turn-proxy.git .

# Download dependencies
RUN go mod download

# Build the client and server binaries
# CGO_ENABLED=0 is used to create a statically linked binary
RUN CGO_ENABLED=0 GOOS=linux go build -o /vtp-client ./client/main.go
RUN CGO_ENABLED=0 GOOS=linux go build -o /vtp-server ./server/main.go

# Use a minimal Alpine image for the runner stage
FROM alpine:latest

# Install runtime dependencies: 
# - ca-certificates for secure connections (HTTPS)
# - iproute2 for routing capabilities (if needed inside the container)
RUN apk --no-cache add ca-certificates iproute2

# Copy the compiled binaries from the builder stage
COPY --from=builder /vtp-client /usr/local/bin/vtp-client
COPY --from=builder /vtp-server /usr/local/bin/vtp-server

# Ensure binaries are executable
RUN chmod +x /usr/local/bin/vtp-client /usr/local/bin/vtp-server

# Default working directory for the application
WORKDIR /app

# By default, we point to the server binary. 
# This can be overridden in docker-compose.yml or at runtime.
ENTRYPOINT ["vtp-server"]
