# sprout

> **Deprecated**: `lin-community/sprout` has been renamed to [**`lin-community/web-kit`**](https://github.com/lin-community/web-kit) (with cleaner prefix-free names `App`, `AppErrorKind`, `RouteHandler`, `RouteModule`, and built-in `BootSecurityOptions.trustProxyHeaders: Bool = false`). Existing `sprout@0.1.0` stays frozen for compatibility; please migrate new and active projects to `web-kit`.

Pure-Lin, zero-reflection, white-box scan-resistant enterprise application framework layered over [`lin-community/grove`](https://github.com/lin-community/grove) (`grove.web`).

- **Zero reflection & zero dynamic `eval`**: explicit static route composition and optional `std.gen` compile-time route code generation — immune to SpEL/OGNL/reflection-gadget RCE classes.
- **Fail-closed defaults (Kerckhoffs white-box security)**: every route defaults to `AuthPolicy.Unspecified` (refused by `Build()`), production startup enforces strict JWT secret / CORS / error-redaction / docs gates, and JSON request schemas fail closed against Mass Assignment (`"additionalProperties": false`).
- **Dual-track cryptographic IDs**: RFC 9562 monotonic CSPRNG-UUIDv7 (`SystemTime.Now().UnixMillis()` + `std.rand.RandomBytes` + clock-rollback monotonicity) for business IDs and `X-Request-Id`, plus 256-bit zero-timestamp `SecureToken256()` for sessions/CSRF/JWT `jti`.
- **Startup precompilation**: JSON Schemas, OpenAPI 3.1.0 JSON, and Lin Cyan Editorial Swagger UI HTML are compiled and frozen once during `Build()` for lock-free request-time reads.
- **100% pure Lin**: zero `unsafe`, zero FFI, and pure registry dependencies only.

## Installation

Requires [Lin](https://github.com/linlang-dev/lin) `>= 0.20.0` (verified on `Lin 0.20.2`):

```toml
[dependencies]
"lin-community/sprout" = ">=0.1.0"
```

Then fetch dependencies:

```bash
lin fetch .
```

## Quick Start

```lin
import grove.web
import sprout

const CREATE_USER_SCHEMA: String = "{\"type\":\"object\",\"required\":[\"name\"],\"properties\":{\"name\":{\"type\":\"string\",\"minLength\":1}},\"additionalProperties\":false}"

fun DemoAuth(ctx: ^web.Context) -> ?sprout.Principal {
	match ctx.Header("Authorization") {
		.Some(v) => {
			if v == "Bearer demo-admin" {
				return .Some(sprout.Principal{
					subject: "u-admin"
					roles: ["admin"]
					perms: ["sys:user:write"]
				})
			}
			.None
		}
		.None => .None
	}
}

pub fun BuildDemoApp() -> sprout.SproutApp ! sprout.AppError {
	var app = sprout.SproutApp.New(sprout.BootSecurityOptions{
		env: .Prod
		jwtSecret: "K9v#2mP8qL4xR7wZ1nF6cT3bY5jH0dS9"
		rateLimitPerMinute: 120
		maxRateLimitKeys: 65536
	}, .StandardRest)

	app.SetOpenApiMeta("Orders Service", "1.0.0")
	app.SetAuthenticator(DemoAuth)

	try app.AddRoute(sprout.RouteSpec{
		method: "GET"
		path: "/health"
		summary: "Liveness probe"
		auth: .Public
	}, (ctx: ^web.Context, _: ?sprout.Principal) => {
		ctx.JsonRaw(200, "{\"status\":\"ok\"}")
		.Ok(.())
	})

	try app.AddRoute(sprout.RouteSpec{
		method: "POST"
		path: "/users"
		summary: "Create user"
		tag: "users"
		auth: .RequirePerms(["sys:user:write"])
		bodySchemaJson: CREATE_USER_SCHEMA
		audit: true
	}, (ctx: ^web.Context, p: ?sprout.Principal) => {
		let actor = match p {
			.Some(pr) => pr.subject
			.None => ""
		}
		ctx.JsonRaw(200, "{\"createdBy\":\"" + actor + "\"}")
		.Ok(.())
	})

	try app.Build()
	.Ok(app)
}
```

### Zero-Port Testing with `TestClient`

```lin
let client = sprout.TestClient.New(app).AsPrincipal(sprout.Principal{
	subject: "u-admin"
	roles: ["admin"]
	perms: ["sys:user:write"]
})
let resp = client.Send(web.TestRequest{ method: "GET"; path: "/health" })
```

`TestClient.AsPrincipal` uses an in-memory one-time slot strictly inside `DispatchWithPrincipal`. Live servers created with `app.Start(addr)` never read test principal slots or spoofable identity headers.

## Core Security Defenses

1. **Deny-by-default routes**: `RouteSpec.auth` defaults to `.Unspecified`; `Build()` returns `.SecurityPolicyViolation` if any route omits an explicit policy.
2. **Zero reflection / zero `eval`**: direct static handler dispatch plus `ValidateOrderBy(raw, allowedCols)` strict SQL column whitelist validation.
3. **Production boot gates**: in `EnvMode.Prod`, `Build()` enforces `jwtSecret.Len() >= 32` without weak placeholders, forbids `corsAllowCredentials = true` with `"*"`, forbids `exposeInternalErrors = true`, and disables `/openapi.json` & `/docs` by default (or requires admin privileges when `exposeDocsInProd = true`).
4. **Mass Assignment protection**: when `RouteSpec.allowExtraFields == false` (default), `Build()` verifies object schemas declare `"additionalProperties": false` and rejects extra fields and duplicate JSON keys with `400 ValidationFailed`.
5. **Dual-track IDs & Principal isolation**: `UuidV7Generator` (real UTC epoch ms + `std.rand.RandomBytes` + rollback monotonicity) and `SecureToken256()` (256-bit Base64URL without timestamps).
6. **Upload isolation**: `DetectUploadMagic` inspects binary headers (blocking ELF/PE/PHP/HTML/script spoofing), `SafeUploadFilename` strips path traversal (`../`) and NUL bytes (`\0`), and `MountStaticSpa` delegates to `grove.web.StaticSpa` (`fs.Lstat` symlink blocking).
7. **Bounded rate limiting & security headers**: dual-dimension IP + account `resilience.KeyedLimiter` capped at `maxRateLimitKeys`, `grove.web.SecurityHeadersMiddleware()`, and `Server`/`X-Powered-By` stripping.
8. **Redacted audit trail**: `RedactSensitiveMap` masks sensitive keys (`password`, `secret`, `token`, `authorization`, `cookie`, `session`, `apikey`, `phone`, `idcard`, etc.) case-insensitively with `"[REDACTED]"`.

## Performance Baselines

Measured with isolated `Lin 0.20.2` (`aarch64-macos`, `lin bench . --samples 5 --time 200ms`):

| Benchmark | Median | Mean | B/op | allocs/op | Notes |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `BenchUuidV7Generate` | 1.3 µs | 1.3 µs | 58 B | 1 | Real UTC ms + `std.rand.RandomBytes` + `Channel[Bool]` lock + stack `Array[U8, 36]` |
| `BenchBareGroveWebDispatchJson` | 26.0 µs | 30.9 µs | 3.6 KB | 32 | Baseline bare `grove.web.App.Dispatch` (0 middleware) |
| `BenchSproutDispatchAuthJson` | 54.7 µs | 56.7 µs | 5.0 KB | 49 | Includes UUIDv7 `X-Request-Id`, `SecurityHeadersMiddleware`, auth, and perm check |
| `BenchSproutDispatchValidatedBody` | 58.0 µs | 60.0 µs | 5.3 KB | 48 | Precompiled read-only `json_schema.CompiledSchema` strict validation |
| `BenchSproutRateLimitAndAudit` | 72.7 µs | 74.1 µs | 6.6 KB | 59 | Auth + dual-dimension bounded `KeyedLimiter` + redacted audit record |

> **Bottleneck note**: On `Lin 0.20.2`, `Channel[Bool]` lock/unlock accounts for ~0.8 µs inside `UuidV7Generator.Next()`, and `grove.web@0.3.1` composes per-request middleware closures when `appMws` is non-empty, which explains the delta between bare 0-middleware `grove.web` and full-middleware `SproutApp`. No security checks were bypassed to tune these numbers.

## Known Limitations

- Rate limiting (`resilience.KeyedLimiter`) is single-process in-memory; multi-instance deployments should integrate a distributed store (e.g., Redis) at the application layer.
- `GenerateRoutesFromSnapshot` is an optional compile-time `std.gen` helper; generated registration code still passes through the same `SproutApp.Build()` security gates as manual `AddRoute` calls.
- Error envelopes support `ErrorEnvelopeStyle.StandardRest` and `ErrorEnvelopeStyle.RuoYi`; custom response wrappers can be built directly on `grove.web.Context`.

## License

Apache-2.0 — see [LICENSE](LICENSE).
