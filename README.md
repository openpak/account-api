# Account API Library

OpenPak's Account API Library.

| | |
| --- | --- |
| Network | Console-neutral |
| Language | Go module `github.com/openpak/account-api` |
| Used by | [`account`](https://github.com/openpak/account), [`chat`](https://github.com/openpak/chat) |
| Licence | AGPL-3.0-only |

## Packages

| Package | What |
| --- | --- |
| `openpak/account/v1` | Generated gRPC and protobuf code for the account core: accounts, registration, social graph, sessions and invitations, events, media, moderation and federation |

The `.proto` files sit next to the generated code in `openpak/account/v1/` and are the single source of truth for the account core's API.

## Use

```go
import accountv1 "github.com/openpak/account-api/openpak/account/v1"
```

```sh
go get github.com/openpak/account-api@latest
```

## Regenerate

`scripts/generate.sh` runs `protoc` with `protoc-gen-go` and `protoc-gen-go-grpc` (both on `PATH`) and rewrites the `*.pb.go` files in place.

## Docs

- [Protocol](docs/protocol.md)
- [Deploy](docs/deploy.md)

## Local testing and contributing

Run the clean-checkout check without owner credentials or production access:

```sh
GOWORK=off go vet ./... && GOWORK=off go test -race ./...
```

Shared Go contract module; builds standalone without credentials.

- **Quickstart & starter tasks:** [Repository quickstarts](https://docs.openpak.org/contributors/quickstarts/) · [Contributor backlog](https://docs.openpak.org/contributors/backlog/) · [Ports](https://docs.openpak.org/contributors/ports/)
- **Owner & triage:** `core` team · [Issues](https://github.com/openpak/account-api/issues) · [CONTRIBUTING.md](https://github.com/openpak/.github/blob/main/CONTRIBUTING.md) · [SECURITY.md](https://github.com/openpak/.github/blob/main/SECURITY.md)

## Licence

AGPL-3.0-only. See [LICENSE](LICENSE).
