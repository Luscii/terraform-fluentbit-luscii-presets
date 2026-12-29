---
name: luscii-luscii-presets
description: Gives ready-made Fluent Bit rules (parsers and filters) for the logs of PHP, Nginx, Envoy, .NET, Node.js and Datadog containers in an ECS Fargate task, to pass to Luscii's Datadog container definitions module. Use it when logs of such a container must be parsed or made less noisy before they go to Datadog, when adding a container or your own rule, when log lines are missing or keep the wrong time, or when reviewing such a configuration. It creates no resources.
license: MIT
---

# Using the Fluent Bit presets module

You name the containers and what runs in them. The module returns two lists, one with
parsers and one with filters. It creates nothing in AWS. The Datadog container
definitions module turns the lists into files for the log router.

## Example

```hcl
module "presets" {
  source  = "registry.connectstudios.com/luscii/luscii-presets/fluentbit"
  version = "~> 0.2.3"

  name = "orders"

  log_sources = [
    { name = "nodejs", container = "app" },
    { name = "nginx", container = "web" },
  ]

  custom_filters = [
    {
      name       = "modify"
      match      = "app-firelens-*"
      add_fields = { team = "orders" }
    },
  ]
}

module "datadog" {
  source  = "registry.connectstudios.com/luscii/ecs-fargate-datadog-container-definitions/aws"
  version = "~> 0.1.20"

  # ... the service, the cluster, the API key and log_collection

  s3_config_bucket       = { name = var.fluentbit_config_bucket }
  log_config_file_format = "conf"
  log_config_parsers     = module.presets.log_config_parsers
  log_config_filters     = module.presets.log_config_filters
}
```

Pass on **both** outputs. The Datadog module's own skill explains its inputs, and why
the format should be `conf`.

It needs Terraform 1.3 or later, and no provider.

## Inputs

| Input | What it does |
|---|---|
| `name` (required) | A name for the label. Nothing in the outputs depends on it. |
| `log_sources` | A list of `{ name, container }`. `name` is `php`, `nginx`, `envoy`, `dotnet`, `nodejs` or `datadog`. The same pair twice is refused. |
| `custom_parsers`, `custom_filters` | Your own rules. They come after the presets. |
| `context` | A CloudPosse label context. Nothing in the outputs depends on it. |

Outputs: `log_config_parsers` and `log_config_filters`.

## What each preset does

| Name | Reads | Leaves out |
|---|---|---|
| `php` | Monolog JSON, and PHP's own error lines | Access-log lines of `index.php`, deprecation notices, and Laravel's lines about the schedule and jobs that succeeded |
| `nginx` | JSON with the time in `time_local` | Nothing |
| `envoy` | JSON access logs | Requests with `/health`, `/ready`, `/livez` or `/readyz` **anywhere** in the path, so also `/healthcare` |
| `nodejs` | Pino's JSON, with an ISO 8601 time | Health checks, static files and debug lines, but see point 4 |
| `dotnet` | See point 1 | See point 1 |
| `datadog` | JSON | **Everything**, except plain text lines with `Luscii APM`. JSON lines are always dropped, see point 4 |

Each preset also adds `log_source`, for example `log_source: php`. Twelve parsers for
JSON with an ISO 8601 time in `time`, `datetime` or `time_local` are always there, for
every container, even without `log_sources`.

## Mistakes to look for

1. **`dotnet` drops every line without a matching `level`.** Its last filter only keeps
   lines with a field `level` that contains `info`, `warn`, `error` or `critical`.
   - The preset's own parsers have no `filter`, so the Datadog module never applies
     them. Plain text lines therefore get no `level` and are dropped.
   - JSON lines need that exact field, in lowercase. .NET's own JSON writes `LogLevel`,
     and Serilog's writes `Level` or `@l`.
   - .NET's console calls an error `fail` and `crit`, which don't match either.

   So check that errors really arrive in Datadog. If they don't, leave `dotnet` out and
   write your own rules.
2. **No `container`, or `"*"`.** The preset's filters then apply to **every** container
   in the task. With `dotnet` and `datadog` that drops the other containers' logs.
   Always name the container.
3. **`container` isn't the name in the task definition.** The rules match
   `<container>-firelens-*`. With another name nothing fails, but the preset does
   nothing for that container. The twelve standard parsers still read its JSON lines, so
   logs that look parsed don't prove that the preset works. Look for `log_source`.
4. **A filter on `log` after a parser.** A parser that reads a line removes its `log`
   field, so a later filter on `log` doesn't see it. That is also why the `nodejs` and
   `php` filters only work on lines that aren't JSON, and why `datadog` drops every JSON
   line, even one with `Luscii APM`. For JSON, filter on a parsed field:
   `{ name = "grep", match = "app-firelens-*", exclude = "level ^(10|20)$" }`.
5. **Pino with its default time.** Fluent Bit can't read milliseconds since 1970. Use
   `pino({ timestamp: pino.stdTimeFunctions.isoTime })`.
6. **A `custom_filters` entry of type `grep` with `regex`.** It keeps only lines that
   match, and drops lines without that field. Use `exclude` to leave something out.
7. **A `custom_parsers` entry without `filter`.** It is defined, but never applied. Give
   it `filter = { match = "app-firelens-*", key_name = "log", reserve_data = true }`.
   Without `reserve_data`, the other fields of the line are lost.
