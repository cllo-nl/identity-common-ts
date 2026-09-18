---
"@owf/eudi-wrprc": minor
---

`createWRPRCPayload` now defaults the payload `iat` to the current time when it is not provided.

The function is documented as "Create a WRPRC with automatic timestamp", but it only validated and returned its argument. Since `iat` became a required payload field, calling it without one threw instead of producing a timestamp.

It now takes the new `WRPRCPayloadInput` type, in which `iat` is optional, and returns a `WRPRCPayload` with `iat` set to the current time if not provided.
