# FAQ

Common questions and errors when working with the Clans API.

---

### `IllegalStateException: The Clans API is not loaded yet`

`ClansAPI.get()` was called before the Clans plugin registered the API. Fix one of:

- Add `depend: [Clans]` (or `softdepend: [Clans]`) to your `plugin.yml` so Clans loads
  first.
- Don't call the API in static initializers or constructors — wait until at least your
  `onEnable()`.
- If using `softdepend`, guard with `ClansProvider.isAvailable()` before calling `get()`.

---

### Should I use `compileOnly` or `implementation`?

**Always `compileOnly`** (Gradle) / `provided` (Maven). The API classes are supplied by
the Clans plugin at runtime. If you use `implementation`, you bundle a second copy of the
classes into your jar, which can cause `LinkageError` / `ClassCastException` from
duplicate classes across classloaders.

---

### Do I need to shade/relocate the API?

No. Never shade it. It is provided at runtime — shading defeats the entire point and
breaks things.

---

### A lookup returns `null` — why?

That's expected when there's no match:
- `getClanByPlayer` → the player isn't in a clan.
- `getClanByTag` / `getClanByName` → no clan with that tag/name.
- `getUser` → the player is offline and not cached.

Always null-check lookup results.

---

### My role comparison logic is backwards

Roles use **inverted priority**: a *lower* number is a *higher* rank
(Leader = -1 … Member = 3). Use `RoleProfile#isHigherThan` /
`isHigherOrEqual` instead of comparing `getPriority()` by hand. See [Models](Models).

---

### Which versions / tags can I depend on?

Any released tag (e.g. `1.0.0`), a commit hash, or `main-SNAPSHOT` for the latest build.
Pin a specific tag in production. The API follows semantic versioning — added methods are
a minor bump; changed/removed methods are a major bump.

---

### Does the API work on Folia?

Yes. The plugin is Folia-compatible. Reading via the API is safe from async contexts, but
your own code must still respect Folia threading rules when touching Bukkit objects
(teleport, inventories, messages).

---

### Can I modify clans through the API?

The API is primarily **read + event** oriented. Some mutating helpers exist on
`ClanProfile` (e.g. `setHome`, `setOpen`, `deposit`, `withdraw`), and they enforce the
plugin's own rules (permissions, perks, economy) — so they can return `false` or no-op.
For everything else, react via [Events](Events).

---

### The JitPack badge says the build failed / is pending

The first time anyone requests a new version, JitPack builds it on demand — give it a
minute. If a build genuinely failed, check the log at
`https://jitpack.io/#Ravi-DevX/Clans-API`.

---

### How do I report a bug or request an API method?

Open an issue at
[github.com/Ravi-DevX/Clans-API/issues](https://github.com/Ravi-DevX/Clans-API/issues).

See also: **[Getting Started](Getting-Started)** · **[API Reference](API-Reference)**
