# syntax=docker/dockerfile:1
FROM golang:latest as builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -o /cert-management-backend .

FROM alpine:latest

WORKDIR /app

COPY --from=builder /cert-management-backend .

# Expose port for the Go application
EXPOSE 8080

CMD ["./cert-management-backend"]
