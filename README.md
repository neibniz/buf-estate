# buf-neibniz

Minimal example of a team-owned Protobuf schema repository managed by Buf.

## Layout

```text
.
├── .github/workflows/buf-ci.yaml
├── .gitignore
├── buf.gen.yaml
├── buf.yaml
└── proto/neibniz/user/v1/user.proto
```

## Configure

1. Create a module in the Buf Schema Registry.
2. Replace `buf.build/example/neibniz` in `buf.yaml` with your real module name, for example `buf.build/acme/neibniz`.
3. Replace `github.com/example/buf-neibniz/gen/go` in `buf.gen.yaml` with your real Go import prefix.
4. Add a GitHub Actions secret named `BUF_TOKEN`.

## Local Checks

```sh
buf format -w
buf lint
buf breaking --against '.git#branch=main'
buf build
```

## Generate Go And C++

```sh
buf generate
```

Generated files are written under `gen/`, which is ignored by this example because the schema repository should keep Protobuf source as the source of truth. Publish generated SDKs separately if your team needs checked-in artifacts.

Configured generators:

- Go protobuf messages: `buf.build/protocolbuffers/go:v1.36.11`
- Go gRPC stubs: `buf.build/grpc/go:v1.5.1`
- C++ protobuf messages: `buf.build/protocolbuffers/cpp:v35.0`
- C++ gRPC stubs: `buf.build/grpc/cpp:v1.81.1`

Keep plugin versions pinned so generated code is reproducible in local development and CI.

Managed mode is enabled so language-specific file options, such as Go import paths, live in `buf.gen.yaml` instead of the `.proto` files.

## CI Behavior

The workflow uses `bufbuild/buf-action@v1`.

- Pull requests run build, lint, format, and breaking-change checks.
- Pull requests also run `buf generate` to validate the Go/C++ generation config.
- Pushes publish the named module to the BSR with Git metadata.
- Deleted branches or tags archive matching BSR labels.
