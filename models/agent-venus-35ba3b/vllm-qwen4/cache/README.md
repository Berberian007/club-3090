# vLLM compile/Triton caches (raw `docker compose` fallback)

The launchers mount these caches from `~/.cache/club-3090/<engine image>/`
(`CLUB3090_CACHE_DIR` moves it). This folder is only what a plain
`docker compose up` falls back to when nothing is set. Safe to delete.
