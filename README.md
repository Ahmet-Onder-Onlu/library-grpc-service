# University Library gRPC Service

A gRPC service and client in Python for a university library. The API is defined in Protocol Buffers and covers books, students and loans.

| Service | Methods |
|---|---|
| `BookService` | Get, list, create, update and delete books |
| `StudentService` | Get, list, create, update and delete students |
| `LoanService` | Get, list and create loans; return a book |

Data is kept in memory with sample records and resets when the server restarts.

## Getting started

```bash
python -m venv venv
source venv/bin/activate         # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Generate the Python code from the contract for both the server and the client:

```bash
python -m grpc_tools.protoc -I. --python_out=src/server --grpc_python_out=src/server university.proto
python -m grpc_tools.protoc -I. --python_out=src/client --grpc_python_out=src/client university.proto
```

Start the server, then run the client in a second terminal:

```bash
python src/server/server.py      # listens on port 50051
python src/client/client.py
```

## Testing with grpcurl

Server reflection is not enabled, so pass the contract file explicitly:

```bash
grpcurl -plaintext -proto university.proto \
  -d '{"page_size": 10, "page_number": 1}' \
  localhost:50051 university.BookService/ListBooks
```

More examples are in [grpcurl-test.md](grpcurl-test.md) (Turkish). Add `-proto university.proto` to those commands as well.

A REST design for the same domain is available in [library-openapi-spec](https://github.com/Ahmet-Onder-Onlu/library-openapi-spec).
