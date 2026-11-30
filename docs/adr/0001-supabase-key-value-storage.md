# 0001. Data in Supabase: a single key–value table

Date: 2026-10-02 · Status: accepted

## Context

The specification (#1) assumed separate Supabase tables for folders, modules, cards, progress and settings.
By the time Supabase was connected (#12, #13), the learning core (`core.js`) already worked through a pluggable storage
with a synchronous `get(key) / set(key, value)` interface and kept its data in several JSON records:
`own` (your own folders, modules and cards), `progress` (Leitner boxes), `hidden`, `recent` and settings.
There is one user: the site owner.

## Decision

Supabase has one table, `kv (user_id, key, value jsonb, updated_at)`, with owner-only policies.
The Supabase storage for the core uses the same keys: on sign-in all records are read into memory, the core works with memory
synchronously, and every `set` is sent to Supabase. Schema: [`supabase/schema.sql`](../../supabase/schema.sql).

## Consequences

- The core and its tests do not change; the Supabase storage is just another implementation of the same interface.
- Changing one card rewrites the whole `own` record (tens to hundreds of KB), which is acceptable for one person.
- Editing on two devices at once: the last write of a key wins completely. For one person this is rare;
  if it becomes a problem, split `own` into per-module records without changing the schema.
- Viewing the data in the Supabase dashboard is less convenient, because it is JSON.
