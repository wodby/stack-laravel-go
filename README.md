# Laravel Go application stack for Kubernetes on Wodby

Deploy [Laravel Go](https://laravel.com/go/docs) applications on Kubernetes with Wodby.

This repository defines the Wodby stack manifest and default service composition for Laravel Go. It is a variant
of the [Laravel stack](https://github.com/wodby/stack-laravel), together with Laravel
Rust ([stack](https://github.com/wodby/stack-laravel-rust)).

<!-- wodby:generated:start -->

## Stack contract

- [Laravel Go stack on Wodby](https://wodby.com/stacks/laravel-go)
- [Browse Wodby application stacks](https://wodby.com/stacks)
- [Laravel Go stack guide](https://wodby.com/docs/2.0/stacks/catalog/laravel-go/)
- [Wodby stack documentation](https://wodby.com/docs/2.0/stacks/)
- [Stack manifest reference](https://wodby.com/docs/2.0/stacks/template/)

## Start from a boilerplate

Use one of the compatible boilerplates exposed by this stack's services to
start with Wodby CI build configuration:

- [Laravel Go boilerplate](https://github.com/wodby/laravel-go-boilerplate)

## Service definitions

- [Laravel Go service](https://github.com/wodby/service-laravel-go)
- [PostgreSQL service](https://github.com/wodby/service-postgres)
- [Valkey service](https://github.com/wodby/service-valkey)
- [Cloud PostgreSQL service](https://github.com/wodby/service-cloud-postgres)
- [Gotenberg service](https://github.com/wodby/service-gotenberg)
- [OpenTelemetry Collector service](https://github.com/wodby/service-opentelemetry-collector)

## What's included

| Component / service | Default configuration |
| --- | --- |
| Laravel Go<br>`go` | required; enabled by default; derivatives: `queue`, `scheduler`; links: `db` → `postgres`, `redis` → `valkey`, `otel` → `otel-collector` |
| PostgreSQL<br>`postgres` | optional; enabled by default; volumes: `data` 10 GB |
| Valkey<br>`valkey` | optional; disabled by default |
| Cloud PostgreSQL<br>`cloud-postgres` | optional; disabled by default |
| Gotenberg<br>`gotenberg` | optional; disabled by default |
| OpenTelemetry Collector<br>`otel-collector` | optional; disabled by default |

Enabled optional services are selected by default but can be excluded when an
app is created. Disabled optional services are available but not selected by
default. Required services cannot be excluded.

## Validate the stack manifest

```bash
wodby stack validate-manifest stack.yml --org <org-id>
```

<!-- wodby:generated:end -->

## Deploy this stack

Start from the [Laravel Go boilerplate](https://github.com/wodby/laravel-go-boilerplate), or connect your own
Laravel Go application. An application that isn't based on the boilerplate must trust Wodby's hosts and ingress
the way the boilerplate does; see its README.

## Maintain a custom version

1. Fork this repository.
2. Edit the stack manifest.
3. Import the repository as a [Git-backed stack](https://wodby.com/docs/2.0/stacks/create/#create-a-git-backed-stack).

When replacing or renaming a stack service, update every related link target
and derivative reference. Stack-local names and referenced service names are
distinct identifiers.
