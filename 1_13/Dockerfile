FROM golang:1.16

WORKDIR /teht13

EXPOSE 8080

COPY . .

RUN go build -o server

CMD ["./server"]
