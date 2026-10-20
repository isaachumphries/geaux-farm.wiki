# Local Tab (Stretch)

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** C — Backend & Community

Stretch feature: nearby farmers markets plus a neighborhood board for seed swaps, questions, and local tips. Built only if its gate holds.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Community](07-community) · [Architecture](09-architecture) · [Team and timeline](10-team-and-timeline)

## Gate

Build only if Gate 2 passed by Day 14 and no P0 bug is open on Day 16 ([10](10-team-and-timeline#milestones-and-gates)). When it ships, the bottom nav goes from 4 to 5 tabs. It is first in the [cut order](10-team-and-timeline#cut-order).

## Markets

1. Spend one spike day confirming the USDA Local Food Portal API (`usdalocalfoodportal.com`, requires registering for an API key). The endpoint and params are **unverified — confirm first**, because the data-sharing page returned 403 during planning.
2. If confirmed within that day, use it. Otherwise use OpenStreetMap Overpass:

```
POST https://overpass-api.de/api/interpreter

[out:json][timeout:25];nwr["amenity"="marketplace"](around:40000,{lat},{lon});out center 50;
```

- Each row: name, distance (haversine from the profile lat/lon, in mi), opening hours / website if present.
- Sorted by distance. Cached in memory for 24 h.
- Tap opens maps via `url_launcher`:

|Platform|URL|
|---|---|
|Android|`geo:{lat},{lon}?q={name}`|
|iOS|`https://maps.apple.com/?q={name}&ll={lat},{lon}`|

- Empty state: "No markets found nearby. Know one? Add it to OpenStreetMap."

## Seed and tip board

|Kind|Label|
|---|---|
|`offer_seeds`|Offering seeds|
|`want_seeds`|Looking for seeds|
|`question`|Question|
|`tip`|Local tip|

- Fields: title 3–80, body ≤1000, optional catalog plant ids, area label = city.
- Posts expire after 30 days. The author can mark one closed.
- Public replies only (≤500 chars).
- Feed = open, unexpired posts within ±0.5° lat and ±0.6° lon of the user (~35 mi), newest first.
- Distance shown bucketed: "under 10 mi", "10–25 mi", "25+ mi".
- Sign-in is required to post or reply ([07](07-community#auth)); reading does not need it.

## Safety and privacy

- Location is stored rounded to 0.1° (~11 km).
- No direct messages.
- Compose screen note: "Don't share your home address. Swap in public — a farmers market or library seed library."
- Report flow and 3-report auto-hide work the same as guides ([07](07-community#moderation)).

## Extension office card

|Condition|Card|Link|
|---|---|---|
|`admin1 == "Louisiana"`|"LSU AgCenter — free local gardening help"|`https://www.lsuagcenter.com/`|
|Otherwise|"Find your Cooperative Extension office"|URL **unverified — confirm first**|

If the generic link can't be confirmed, omit it and show only the LSU AgCenter card for Louisiana users.

## Schema

Migration `geaux_farm/supabase/migrations/0002_local.sql`. Follows the patterns in [07](07-community#supabase-schema): security-definer report trigger, column grants that exclude counters and `hidden`, RLS on every table.

```sql
create table public.local_posts (
  id uuid primary key default gen_random_uuid(),
  author_id uuid not null references public.profiles(id) on delete cascade,
  kind text not null check (kind in ('offer_seeds','want_seeds','question','tip')),
  title text not null check (char_length(title) between 3 and 80),
  body text not null check (char_length(body) <= 1000),
  plant_ids text[] not null default '{}',
  lat_round numeric(4,1) not null,
  lon_round numeric(4,1) not null,
  area_label text not null,
  status text not null default 'open' check (status in ('open','closed','hidden')),
  report_count int not null default 0,
  created_at timestamptz not null default now(),
  expires_at timestamptz not null default now() + interval '30 days'
);

create table public.local_replies (
  id uuid primary key default gen_random_uuid(),
  post_id uuid not null references public.local_posts(id) on delete cascade,
  author_id uuid not null references public.profiles(id) on delete cascade,
  body text not null check (char_length(body) <= 500),
  created_at timestamptz not null default now()
);

create table public.local_reports (
  post_id uuid not null references public.local_posts(id) on delete cascade,
  reporter_id uuid not null references public.profiles(id) on delete cascade,
  reason text not null check (reason in ('spam','unsafe','offensive','other')),
  created_at timestamptz not null default now(),
  primary key (post_id, reporter_id)
);

-- reports (security definer: bypass RLS on local_posts)
create function public.apply_local_report() returns trigger
language plpgsql security definer set search_path = public as $$
begin
  update local_posts
     set report_count = report_count + 1,
         status = case when report_count + 1 >= 3 then 'hidden' else status end
   where id = new.post_id;
  return null;
end $$;
create trigger local_reports_apply after insert on public.local_reports
  for each row execute function public.apply_local_report();

-- column privileges: clients can never write report_count, ids, or timestamps
revoke insert, update on public.local_posts from anon, authenticated;
grant insert (author_id, kind, title, body, plant_ids, lat_round, lon_round, area_label, status)
  on public.local_posts to authenticated;
grant update (title, body, plant_ids, status)
  on public.local_posts to authenticated;

-- RLS
alter table public.local_posts enable row level security;
alter table public.local_replies enable row level security;
alter table public.local_reports enable row level security;

create policy local_posts_read on public.local_posts for select
  using (status = 'open' or author_id = auth.uid());
create policy local_posts_insert on public.local_posts for insert to authenticated
  with check (author_id = auth.uid() and status in ('open','closed'));
create policy local_posts_update on public.local_posts for update to authenticated
  using (author_id = auth.uid() and status <> 'hidden')
  with check (author_id = auth.uid() and status in ('open','closed'));
create policy local_posts_delete on public.local_posts for delete to authenticated
  using (author_id = auth.uid());

create policy local_replies_read on public.local_replies for select using (true);
create policy local_replies_insert on public.local_replies for insert to authenticated
  with check (author_id = auth.uid());
create policy local_replies_delete on public.local_replies for delete to authenticated
  using (author_id = auth.uid());

create policy local_reports_insert on public.local_reports for insert to authenticated
  with check (reporter_id = auth.uid());
```

Expiry is enforced by the feed query (`expires_at > now()`), not by a policy.

## Screens

|Frame|Contents|
|---|---|
|LC-01 Local hub|Segmented Markets / Board; extension card at top|
|LC-02 Board post|Post, replies, reply box, overflow Report / Close|
|LC-03 New board post|Kind picker, title, body, plants, safety note, Post|

Frame specs: [01](01-layout-plan).
