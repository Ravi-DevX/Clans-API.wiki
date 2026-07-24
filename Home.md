# Clans API Wiki

Developer documentation for the **Clans** Minecraft plugin API (Paper / Folia, 1.21+).

The current public API contract version is **1.1.0**, exposed as
`com.shyamstudio.clans.api.ApiVersion.CURRENT`.

This repository ships the public API only: interfaces, events, enums, and result types.
The implementation lives inside the Clans plugin and is registered at runtime, so you
compile against these classes with `compileOnly` / `provided` scope and never bundle them
into your jar.

## What is in 1.1.0

Version 1.1.0 keeps full binary compatibility with 1.0.0 while adding:

- Three services reached from `ClansAPI`: `ClanService`, `ChatService`, and
  `PendingRequestService`.
- A validated result model: `OperationResult` and `OperationStatus`.
- New chat, pending-lifecycle, settings, ownership, teleport, and notification events.
- New option enums: `ChatChannel`, `ChatMessageSource`, `ChatModeChangeCause`,
  `ClanFeature`, `PendingAction`, and `StatisticChangeCause`.
- Deprecation of the direct model setters in favor of the services.

See [Migration 1.0.0 to 1.1.0](Migration-1.0.0-to-1.1.0.md) for the full delta.

## Pages

- [Getting Started](Getting-Started.md) - dependency setup, plugin.yml, obtaining the API.
- [Chat API](Chat-API.md) - chat channels, chat events, and moderation integration.
- [Events](Events.md) - every event grouped, with cancellable vs notification-only and
  mutable fields.
- [Services](Services.md) - `ClanService`, `ChatService`, `PendingRequestService`, and the
  `OperationResult` / `OperationStatus` contract.
- [Models and Threading](Models-and-Threading.md) - the read model, deprecated mutators,
  and Folia threading rules.
- [Migration 1.0.0 to 1.1.0](Migration-1.0.0-to-1.1.0.md) - upgrade guide.

## Key facts

- `ClanProfile#getClanId()` returns a stable, immutable clan identifier. It is **not**
  necessarily the owner's UUID and is preserved across ownership transfers.
- Roles use inverted priority: a lower priority number is a higher rank (Leader = -1).
  Compare with `RoleProfile#isHigherThan` rather than by hand.
- Not every event is cancellable. `ClanScoreChangeEvent` and
  `ClanFeatureStateChangeEvent` are notification-only.
- Prefer the services over the deprecated model setters so validation, permission, event,
  and persistence rules are applied.
- Events may be asynchronous on Folia and Paper. Check `isAsynchronous()` and call
  services from the main / owning thread.
