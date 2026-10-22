# Community

**Status:** planning · **Updated:** 2026-10-07 · **Owner area:** C — Backend & Community

GitHub-style community tab: structured, copyable grow guides ranked by stars, with Grow this, Remix, and Report. This doc owns the guide model, feed ranking, editor rules, auth flow, moderation, and the Supabase schema.

Related docs: [Master plan](00-master-plan) · [Layout plan](01-layout-plan) · [Recommendations](04-recommendations) · [Garden and care](05-garden-and-care) · [Local tab](08-local-tab) · [Architecture](09-architecture) · [Team and timeline](10-team-and-timeline)

## Concepts

Guides work like GitHub repos: structured content that anyone can copy into their own garden.

|Geaux Farm|GitHub analogy|Notes|
|---|---|---|
|Guide|Repo|Structured: materials + steps + plants|
|Star|Star|Requires sign-in; stars are public|
|Grow this|Clone into your garden|Works without an account; counted only when signed in|
|Remix|Fork|Creates your own editable draft|
|Remixed from|Fork parent link|Shown when `forked_from` is set|

Guide comments are not in MVP (see the backlog in [00](00-master-plan)).

### Guide content shape

Stored as JSONB / arrays on `guides`:

|Field|Shape|Count|
|---|---|---|
|`materials`|`[{name, qty (string), estCostUsd (int\|null), url (string\|null)}]`|1–30 items|
|`steps`|`[{title, body (≤1000 chars), imagePath (string\|null)}]`|1–20 items|
|`plant_ids`|catalog ids ([03](03-plant-catalog))|0–10|
|`space_types`|subset of `SpaceType` names ([02](02-onboarding))|at least 1|
|`tags`|from the fixed list: `vertical, containers, raised-bed, hydroponic, budget, kids, pollinators, upcycled, indoor, louisiana`|0–5|

## Feed and ranking

All tabs query the view `guide_feed` (see [Supabase schema](#supabase-schema)). Pages of 20 via `.range()`, infinite scroll.

|Tab|Order|
|---|---|
|Top (default)|`star_count desc, published_at desc`|
|Trending|`stars_7d desc, star_count desc`|
|New|`published_at desc`|

Filters (one chip row + sheet):

|Filter|Operator|
|---|---|
|Space type|`contains` on `space_types`|
|Difficulty|`eq`|
|Tag|`contains` on `tags`|
|Search|`ilike` on `title`|

Query examples (`supabase_flutter`, `from` = page offset):

```dart
// Top
supabase.from('guide_feed').select()
    .order('star_count', ascending: false)
    .order('published_at', ascending: false)
    .range(from, from + 19);

// Trending
supabase.from('guide_feed').select()
    .order('stars_7d', ascending: false)
    .order('star_count', ascending: false)
    .range(from, from + 19);

// New
supabase.from('guide_feed').select()
    .order('published_at', ascending: false)
    .range(from, from + 19);

// Filters are applied before ordering, e.g.
supabase.from('guide_feed').select()
    .contains('space_types', ['balcony'])
    .eq('difficulty', 1)
    .contains('tags', ['budget'])
    .ilike('title', '%$query%')
    .order('star_count', ascending: false)
    .order('published_at', ascending: false)
    .range(from, from + 19);
```

- "Starred by me" = a one-time fetch of the user's `guide_stars.guide_id` set, cached in a provider.
- Home "Top guide this week" = first row of Trending.

## Guide detail

`CM-02` ([01](01-layout-plan)), top to bottom:

- Cover, title, "@{author_username}".
- 3 `StatButton`s: Star {star_count}, Grow this {grow_count} growing, Remix {remix_count}.
- Row: cost, setup time, difficulty.
- Materials list, numbered steps.
- "Plants in this guide", each with the user's `CompatBadge` from `scorePlant` ([04](04-recommendations#scoring)).
- "Remixed from {title} by @{user}" link when `forked_from` is set.
- Overflow menu: Report (others' guides) / Edit + Delete (own).

## Star

- Signed out → sign-in sheet ([Auth](#auth)).
- Optimistic toggle: insert/delete a `guide_stars` row; on error, roll back and show a snackbar.
- `star_count` is maintained by trigger, never written by the client.

## Grow this

Works without an account.

1. Create a Drift `guide_projects` row ([09](09-architecture#drift-schema)): snapshot of title, cover URL, materials with `checked:false`, steps with `done:false`.
2. Create a `planned` planting for each `plant_id` found in the catalog; unknown ids are skipped. Default setup comes from the primary space ([05](05-garden-and-care#plantings)).
3. If signed in, also insert `guide_grows`; an existing row (unique violation) is ignored.
4. The button then reads "Growing" and opens `GD-03`.

## Remix

- Sign-in required.
- Inserts a `draft` with `forked_from = original.id`, copying:
  - title as "Remix of {title}" (truncated to 80)
  - summary, difficulty, space_types, est_cost_usd, setup_minutes
  - materials
  - steps, with `imagePath` set to null
  - plant_ids, tags
- The cover is not copied.
- Opens the editor.
- `remix_count` on the original increments when the remix is first published (trigger `bump_remix_count`).

## Editor

`CM-03a–e`:

|Step|Contents|
|---|---|
|Basics|title, summary, cover, difficulty, space types, cost, setup minutes, tags|
|Materials|materials list|
|Steps|steps list|
|Plants|catalog search picker|
|Preview|"Publish" / "Save draft"|

- "Save draft" is allowed once a title exists. Because of the table constraints, every draft save needs a title of 5–80 characters (the check applies to updates too), and the first insert also needs a difficulty; an empty summary is stored as `''`.
- "Publish" requires: title 5–80, summary 1–280, difficulty, ≥1 space type, ≥1 material, ≥1 step.
- Authors can edit their published guides in place: the editor opens the author's own row from `guides` (drafts included), keeps `status = 'published'`, and offers only "Publish" for a published guide, never "Save draft".
- Opening the editor signed out shows the sign-in sheet first; dismissing it leaves the editor. A refused update (hidden guide) shows "This guide can no longer be edited" and keeps the local edits.
- Delete (CM-02 overflow, own guide) asks "Delete this guide?" / "It will be removed from the community for everyone. This can't be undone." with Cancel / Delete, then returns to the feed with "Guide deleted".
- Field errors (shown inline per field and listed on Preview under "Fix these first", each with an Edit link to its step): "Add a title", "Use at least 5 characters", "Use at most 80 characters", "Add a summary", "Use at most 280 characters", "Pick a difficulty", "Pick at least one space", "Add at least one material", "Every material needs a name", "Add at least one step", "Every step needs a title", "Keep each step to 1000 characters", "Pick at most 10 plants", "Pick at most 5 tags".
- Images: `image_picker` with maxWidth 1600 and imageQuality 80, uploaded to the public bucket `guide-images` at `{uid}/{guideId}/{uuid}.jpg`. Guide ids are server-generated (clients have no insert grant on `id`), so the editor inserts the draft row first (`insert(...).select('id')`) and only then uploads images under that id.

## My profile

`CM-05` at `/community/me`, opened from the CM-01 header. Two lists behind a "My guides" / "Starred" switch:

- **My guides:** the signed-in author's own rows from `guides` (not `guide_feed`), filtered on `author_id = auth.uid()` because `guides_read` also returns everyone's published guides. All statuses, newest `updated_at` first. A draft is labeled "Draft" and opens the editor (`/community/editor/:id`); the list reloads when the editor closes. A hidden guide is labeled "Hidden pending review" and opens `CM-02`, like a published one.
- **Starred:** the published guides in the cached "Starred by me" set (§ Feed and ranking), newest star first (`guide_stars.created_at` desc). Opening `CM-05` does not fetch the set again; a star change on `CM-02` refreshes the set and the list follows.
- Empty states: "No guides yet. Guides you write show up here, drafts included." and "No starred guides yet. Star a guide to keep it here."
- Loading and error reuse `CM-01`'s skeleton cards and "Couldn't load guides." with Retry.
- Opening `CM-05` signed out shows the sign-in sheet first; dismissing it goes back.

## Auth

Sign-in is asked for only on the first community action (`CM-04` sheet: email → 6-digit code → username).

- Supabase email OTP: `signInWithOtp(email)` then `verifyOTP(type: OtpType.email, email, token)` (6-digit code).
- The project's "Magic Link" email template must contain `{{ .Token }}` so it sends a code.
- Built-in Supabase email sending is heavily rate-limited (check current limit in dashboard). Before Gate 2 ([10](10-team-and-timeline#milestones-and-gates)), configure custom SMTP, or pre-create demo accounts.
- After first verify with no `profiles` row: username screen, regex `^[a-z0-9_]{3,20}$`, uniqueness error "That name is taken".
- Session is persisted by `supabase_flutter`.

## Moderation

- Report reasons: `spam`, `unsafe`, `offensive`, `other` (+ note ≤200).
- One report per user per guide.
- The 3rd distinct report sets `status = 'hidden'`. The author sees "Hidden pending review".

Runbook (a team member, in the Supabase dashboard):

1. Review the hidden guide and its `guide_reports` rows.
2. To restore: set status `published`, delete that guide's reports, set `report_count = 0`.

## Supabase schema

Migration `geaux_farm/supabase/migrations/0001_init.sql`:

```sql
create table public.profiles (
  id uuid primary key references auth.users on delete cascade,
  username text unique not null check (username ~ '^[a-z0-9_]{3,20}$'),
  display_name text,
  city text,
  zone text,
  created_at timestamptz not null default now()
);

create table public.guides (
  id uuid primary key default gen_random_uuid(),
  author_id uuid not null references public.profiles(id) on delete cascade,
  title text not null check (char_length(title) between 5 and 80),
  summary text not null check (char_length(summary) <= 280),
  cover_path text,
  difficulty smallint not null check (difficulty between 1 and 3),
  space_types text[] not null default '{}',
  est_cost_usd int check (est_cost_usd >= 0),
  setup_minutes int check (setup_minutes >= 0),
  materials jsonb not null default '[]',
  steps jsonb not null default '[]',
  plant_ids text[] not null default '{}',
  tags text[] not null default '{}',
  forked_from uuid references public.guides(id) on delete set null,
  status text not null default 'draft' check (status in ('draft','published','hidden')),
  star_count int not null default 0,
  grow_count int not null default 0,
  remix_count int not null default 0,
  report_count int not null default 0,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  published_at timestamptz
);

create table public.guide_stars (
  user_id uuid not null references public.profiles(id) on delete cascade,
  guide_id uuid not null references public.guides(id) on delete cascade,
  created_at timestamptz not null default now(),
  primary key (user_id, guide_id)
);

create table public.guide_grows (
  user_id uuid not null references public.profiles(id) on delete cascade,
  guide_id uuid not null references public.guides(id) on delete cascade,
  created_at timestamptz not null default now(),
  primary key (user_id, guide_id)
);

create table public.guide_reports (
  guide_id uuid not null references public.guides(id) on delete cascade,
  reporter_id uuid not null references public.profiles(id) on delete cascade,
  reason text not null check (reason in ('spam','unsafe','offensive','other')),
  note text check (char_length(note) <= 200),
  created_at timestamptz not null default now(),
  primary key (guide_id, reporter_id)
);

create table public.attribution_responses (
  id bigint generated always as identity primary key,
  source text not null,
  other_text text check (char_length(other_text) <= 60),
  created_at timestamptz not null default now()
);

-- timestamps
create function public.guides_before_update() returns trigger
language plpgsql as $$
begin
  new.updated_at := now();
  if new.status = 'published' and old.published_at is null then
    new.published_at := now();
  end if;
  return new;
end $$;
create trigger guides_before_update
  before update of title, summary, cover_path, difficulty, space_types, est_cost_usd,
                   setup_minutes, materials, steps, plant_ids, tags, status
  on public.guides
  for each row execute function public.guides_before_update();

create function public.guides_before_insert() returns trigger
language plpgsql as $$
begin
  if new.status = 'published' then new.published_at := now(); end if;
  return new;
end $$;
create trigger guides_before_insert before insert on public.guides
  for each row execute function public.guides_before_insert();

-- counters (security definer: bypass RLS on guides)
create function public.bump_guide_counter() returns trigger
language plpgsql security definer set search_path = public as $$
declare delta int;
        gid uuid;
begin
  if tg_op = 'INSERT' then
    delta := 1;  gid := new.guide_id;
  else
    delta := -1; gid := old.guide_id;
  end if;
  if tg_table_name = 'guide_stars' then
    update guides set star_count = star_count + delta where id = gid;
  else
    update guides set grow_count = grow_count + delta where id = gid;
  end if;
  return null;
end $$;
create trigger guide_stars_count after insert or delete on public.guide_stars
  for each row execute function public.bump_guide_counter();
create trigger guide_grows_count after insert or delete on public.guide_grows
  for each row execute function public.bump_guide_counter();

create function public.bump_remix_count() returns trigger
language plpgsql security definer set search_path = public as $$
begin
  if new.forked_from is null or new.status <> 'published' then
    return null;
  end if;
  if tg_op = 'UPDATE' then
    if old.published_at is not null then return null; end if;
  end if;
  update guides set remix_count = remix_count + 1 where id = new.forked_from;
  return null;
end $$;
create trigger guides_remix_count after insert or update of status on public.guides
  for each row execute function public.bump_remix_count();

create function public.apply_report() returns trigger
language plpgsql security definer set search_path = public as $$
begin
  update guides
     set report_count = report_count + 1,
         status = case when report_count + 1 >= 3 then 'hidden' else status end
   where id = new.guide_id;
  return null;
end $$;
create trigger guide_reports_apply after insert on public.guide_reports
  for each row execute function public.apply_report();

-- feed view (stars are public, like GitHub stargazers)
create view public.guide_feed with (security_invoker = true) as
select g.*,
       p.username as author_username,
       p.display_name as author_display_name,
       (select count(*) from public.guide_stars s
         where s.guide_id = g.id and s.created_at > now() - interval '7 days')::int as stars_7d
from public.guides g
join public.profiles p on p.id = g.author_id
where g.status = 'published';

-- column privileges: clients can never write counters, status 'hidden', or timestamps
revoke insert, update on public.guides from anon, authenticated;
grant insert (author_id, title, summary, cover_path, difficulty, space_types, est_cost_usd,
              setup_minutes, materials, steps, plant_ids, tags, forked_from, status)
  on public.guides to authenticated;
grant update (title, summary, cover_path, difficulty, space_types, est_cost_usd,
              setup_minutes, materials, steps, plant_ids, tags, status)
  on public.guides to authenticated;

-- RLS
alter table public.profiles enable row level security;
alter table public.guides enable row level security;
alter table public.guide_stars enable row level security;
alter table public.guide_grows enable row level security;
alter table public.guide_reports enable row level security;
alter table public.attribution_responses enable row level security;

create policy profiles_read on public.profiles for select using (true);
create policy profiles_insert on public.profiles for insert to authenticated with check (id = auth.uid());
create policy profiles_update on public.profiles for update to authenticated using (id = auth.uid());

create policy guides_read on public.guides for select
  using (status = 'published' or author_id = auth.uid());
create policy guides_insert on public.guides for insert to authenticated
  with check (author_id = auth.uid() and status in ('draft','published'));
create policy guides_update on public.guides for update to authenticated
  using (author_id = auth.uid() and status <> 'hidden')
  with check (author_id = auth.uid() and status in ('draft','published'));
create policy guides_delete on public.guides for delete to authenticated
  using (author_id = auth.uid());

create policy stars_read on public.guide_stars for select using (true);
create policy stars_insert on public.guide_stars for insert to authenticated with check (user_id = auth.uid());
create policy stars_delete on public.guide_stars for delete to authenticated using (user_id = auth.uid());

create policy grows_read on public.guide_grows for select using (true);
create policy grows_insert on public.guide_grows for insert to authenticated with check (user_id = auth.uid());
create policy grows_delete on public.guide_grows for delete to authenticated using (user_id = auth.uid());

create policy reports_insert on public.guide_reports for insert to authenticated with check (reporter_id = auth.uid());

create policy attribution_insert on public.attribution_responses for insert to anon, authenticated with check (true);

-- storage
insert into storage.buckets (id, name, public) values ('guide-images', 'guide-images', true);
create policy guide_images_insert on storage.objects for insert to authenticated
  with check (bucket_id = 'guide-images' and (storage.foldername(name))[1] = auth.uid()::text);
create policy guide_images_delete on storage.objects for delete to authenticated
  using (bucket_id = 'guide-images' and (storage.foldername(name))[1] = auth.uid()::text);
```

Migration `geaux_farm/supabase/migrations/0003_guide_images_select.sql` adds the storage policy 0001 left out ([#143](https://github.com/isaachumphries/geaux-farm/issues/143)). The Storage API's `remove()` runs `delete ... where bucket_id = ... and name = any(...) returning *`, and Postgres applies SELECT policies to a DELETE that reads columns, so without a SELECT policy `guide_images_delete` never matches and an author's image stays:

```sql
create policy guide_images_select on storage.objects for select to authenticated
  using (bucket_id = 'guide-images' and (storage.foldername(name))[1] = auth.uid()::text);
```

It is scoped to the author's own `{uid}/` folder on purpose. The bucket is public, so images load by URL without a policy, and a bucket-wide SELECT would only let any client list every author's folder, including the image names of unpublished drafts.

## Seed guides

Ten guides by team account `@geauxfarm`, written in `geaux_farm/supabase/seed.sql`:

|#|Title|Plant ids|
|---|---|---|
|1|5-gallon bucket cherry tomatoes|cherry-tomato, sweet-basil|
|2|Pallet vertical herb wall|sweet-basil, thyme, oregano, parsley, mint|
|3|Balcony salad box|lettuce, spinach, radish, green-onion|
|4|Windowsill microgreens tray|microgreens|
|5|4×4 square-foot raised bed|cherry-tomato, bell-pepper, bush-bean, marigold, carrot|
|6|Pollinator patch for small yards|zinnia, cosmos, purple-coneflower, black-eyed-susan|
|7|Kratky hydroponic lettuce (no pump)|lettuce|
|8|Self-watering bottle planters|sweet-basil, strawberry|
|9|Fall greens for Louisiana|kale, collard-greens, swiss-chard, spinach|
|10|Compost bin from a storage tote|none|

## Tests

pgTAP files in `geaux_farm/supabase/tests/`, run with `supabase test db`:

- anon cannot insert guides
- user B cannot update or delete user A's guide or star
- a client cannot update `star_count`
- star insert/delete moves `star_count` by ±1
- 3 reports → `hidden`, and the author cannot set it back to `published`
- `guide_feed` excludes drafts and hidden guides

Dart unit tests cover the publish validation rules in [Editor](#editor).
