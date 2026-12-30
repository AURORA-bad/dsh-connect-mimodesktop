# Changelog

## 1.0.2

- Declare `engines.dsh` (`>=0.2.1-rc.2 <0.5.0-0`) and widen `@deepseek-ai/dsh-*` peer ranges to cover DSH `0.3.x` and `0.4.0-rc.2`. Previously `^0.2.1-rc.2` (`<0.3.0`) made DSH 0.3/0.4 reject the plugin at startup as `incompatible-version`.
- Widen `@deepseek-ai/cordis`, `@deepseek-ai/schemastery`, and `@earendil-works/pi-ai` peer ranges to explicit upper bounds compatible with host-bundled versions (`cordis 4.3.x`, `schemastery 3.21.x`, `pi-ai 1.11.x`).
- Guard `models.directoryFor(sessionId)` in the quota pill `inject` callbacks so an unattached session scope returns no directory instead of throwing into the slot error boundary.
- Verified against DSH `0.4.0-rc.2` runtime modules (`@deepseek-ai/dsh-llm@0.4.0-rc.2`, `@deepseek-ai/dsh-llm-pi-ai@0.4.0-rc.2`, `@deepseek-ai/cordis@4.3.0`, `@earendil-works/pi-ai@1.11.0`) and `dsh-app-boot` `evaluatePluginCompatibility`.

## 1.0.1

- Quota wording is neutral (`MiMo 额度 {percent}%` / `MiMo quota {percent}%`) because the `/api/user/usage` figure direction is not proven to be remaining allowance.
- `cli verify` uses `FALLBACK_MIMO_MODELS[0].id` instead of a hard-coded model id.
- Lowercase repository name (`dsh-connect-mimodesktop`).

## 1.0.0

- Initial public release: MiMo desktop cookie / own sign-in credentials, model catalog, streaming adapter, quota pill, settings page, account pool, diagnostics.
