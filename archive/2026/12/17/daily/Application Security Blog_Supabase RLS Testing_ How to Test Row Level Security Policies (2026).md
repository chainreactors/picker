---
title: Supabase RLS Testing: How to Test Row Level Security Policies (2026)
url: https://appsec-labs.com/supabase-rls-testing/
source: Application Security Blog
date: 2026-12-17
fetch_date: 2026-12-18T07:27:08.422608
---

# Supabase RLS Testing: How to Test Row Level Security Policies (2026)

[Skip to content](#hv3-main)

[![AppSec Labs](https://appsec-labs.com/wp-content/uploads/2026/08/appsec-logo-2026-ondark.png)](https://appsec-labs.com/)
☰

* [Penetration Testing Services](/our-services/)
  + [Web Applications](/web-application-penetration-testing/)
  + [APIs](/api-penetration-testing/)
  + [AI & LLM](/ai-llm-penetration-testing/)
  + [Mobile Apps](/mobile-application-penetration-testing/)
  + [Cloud](/cloud-penetration-testing/)
  + [SaaS & Multi-Tenant](/saas-penetration-testing/)
  + [Medical](/medical-device-penetration-testing/)
* [CybeRapid](/cyberapid/)
  + [The platform](/cyberapid/)
  + [Inside a test](/cyberapid/inside-a-test/)
  + [Your workspace](/cyberapid/your-workspace/)
  + [Customer login](https://portal.cyberapid.com/)
* Knowledge
  + [Attacks & Tests](/attack-and-tests/)
  + [Coverage matrix](/attack-and-tests/coverage/)
  + [Testing modes](/testing-modes/)
  + [Research](/research/)
  + [Blog](/blog/)
  + [FAQ](/faq/)
* [About](/about/)
  + [Trust & data handling](/trust/)
  + [Testimonials](/testimonials/)
  + [The Book](/managed-code-rootkits/)
  + [Alumni](/alumni/)
* [Careers](/careers/)
* [Pricing](/pricing/)
* [Contact](/contact_us/)
* EN
  + [עברית](/he/)
[Book a call](/book-a-call/)

[Home](https://appsec-labs.com/)
/ [Blog](https://appsec-labs.com/blog/)
/ Supabase RLS Testing: How to Test Row…

Authorization and Access Control

# Supabase RLS Testing: How to Test Row Level Security Policies (2026)

Call the Supabase API directly as a stranger and as a second user, confirm in SQL with the role and JWT claims set, then fix policies, columns, functions and storage.

December 17, 2026
·15 min read

Supabase RLS testing checks that the row-level security policies on every table, function and storage bucket let each user reach only their own data. The public key ships with the front end, so anyone can call the database API directly. The one-line test: sign in as user B and read, change and delete user A's rows with curl. The one-line fix: enable RLS on every exposed table, with a policy per action that compares the row's owner to `auth.uid()`.

**Contents**

* [What Supabase row-level security is](#what-it-is)
* [Where RLS gaps hide](#where-it-hides)
* [How to test Supabase RLS, step by step](#how-to-test)
* [Real issue or false positive?](#real-or-false-positive)
* [How to fix Supabase RLS, storage and functions](#how-to-fix)
* [A regression test for CI](#regression-test)
* [Tools](#tools)
* [Mistakes that keep RLS gaps open](#mistakes)
* [What scanners miss](#what-scanners-miss)
* [Questions](#questions)

## What Supabase row-level security is

A Supabase project puts a REST API in front of PostgreSQL. Every table in an exposed schema, usually `public`, can be read and written through that API by anyone who holds the project's public key, and that key is in the JavaScript of every page. The only thing between a stranger and your data is PostgreSQL row-level security (RLS): the policies that decide, row by row, what the `anon` role and each signed-in user may select, insert, update and delete.

Two mistakes cover most of what goes wrong. The table was created without RLS, or RLS is on with a policy that allows everything:

```
-- created in the SQL editor: exposed through the API, and RLS is off
create table public.notes (
  id bigint generated always as identity primary key,
  user_id uuid not null default auth.uid() references auth.users (id),
  body text not null,
  archived boolean not null default false
);

-- a later "fix" that turns RLS on, then lets every signed-in user read and write every row
alter table public.notes enable row level security;
create policy "signed in users" on public.notes for all to authenticated using (true);
```

In the first state the public key alone reads and writes every row. In the second any signed-in user does, and sign-up is usually open to anyone. Both are broken access control, the first entry of the [OWASP Top 10](https://owasp.org/Top10/A01_2021-Broken_Access_Control/), and MITRE files the missing check as [CWE-862, missing authorization](https://cwe.mitre.org/data/definitions/862.html). The screens look correct in both states, because the front end only asks for the current user's rows.

## Where RLS gaps hide

* **Tables created in SQL**: a table made in the dashboard's table editor gets RLS switched on by default; one made by a migration or the SQL editor does not.
* **Policies that say `true`**: `using (true)` for `authenticated` means every user, not the right user.
* **A missing action**: a careful `select` policy next to an `insert` policy with `with check (true)`, so any user can create rows in someone else's name.
* **A second, looser policy**: permissive policies on the same table and action are combined with OR, so one broad policy cancels every strict one.
* **Columns the user should not change**: an owner may update their own profile row, including its `role`, `plan` or `credits` column.
* **user\_metadata in a policy**: the user can rewrite it, so a policy that trusts a role or an organisation from it trusts the attacker.
* **Views and functions**: a view runs with its owner's rights by default, and a `security definer` function runs as its owner. Both skip the caller's policies.
* **Storage**: a public bucket, or a policy that forgets the folder.
* **Keys**: a service role or secret key in the front end, or in an edge function that never checks its caller.

## How to test Supabase RLS, step by step

You need the project URL, the public key and two test users you created (A and B). Test your own project only, at a gentle request rate.

### 1. Find the URL, the key and what the app calls

Everything the front end knows is in its JavaScript. Pull it, note the key type, and list the tables and functions it names:

```
# the project URL and the public key are in the JavaScript the browser loads (root-relative /assets/... paths)
curl -s https://app.example.com/ | grep -oE 'src="/[^"]+\.js"' | cut -d'"' -f2 | sort -u > bundles.txt
while read -r js; do curl -s "https://app.example.com$js"; done < bundles.txt > bundle.js
grep -oE 'https://[a-z0-9]{20}\.supabase\.co' bundle.js | sort -u
grep -oE 'sb_publishable_[A-Za-z0-9_-]+|eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+' bundle.js | sort -u
# keys that must never be here: a secret key, or a legacy key whose role is service_role
grep -c 'sb_secret_' bundle.js
for k in $(grep -oE 'eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+' bundle.js | sort -u); do
  cut -d. -f2 <<< "$k" | tr '_-' '/+' | base64 -d 2>/dev/null; echo     # "role":"anon" is fine
done
grep -oE "(from|rpc)\(['\"][a-z_]+['\"]" bundle.js | sort -u
```

A secret key, or a legacy key whose payload says `service_role`, is a critical issue on its own: it ignores every policy.

### 2. What the public key alone can read

Ask each table for a row count with no user signed in:

```
export SB="https://<project-ref>.supabase.co"
export KEY="<the public key from the bundle>"
# anonymous headers: a publishable key (sb_publishable_...) goes in apikey alone,
# a legacy anon key (eyJ...) is also sent as the bearer token
ANON=(-H "apikey: $KEY"); [[ $KEY == eyJ* ]] && ANON+=(-H "Authorization: Bearer $KEY")

for t in profiles notes orders messages; do
  printf '%-10s ' "$t"
  curl -s -o /dev/null -D - "${ANON[@]}" -H 'Prefer: count=exact' -H 'Range: 0-0' \
       "$SB/rest/v1/$t?select=*" | grep -i '^content-range' || echo "(refused)"
done
# content-range: 0-0/1342 = the public key alone can see 1342 rows; */0 = nothing visible
```

Any count above zero on a table that is not meant to be public is a finding. A refusal or `*/0` is the answer you want.

### 3. Two accounts: read the other user's rows

Sign in as both users through the Auth API and keep each token in a variable:

```
# two test users you created: A owns the data, B plays the attacker
login() {
  curl -s -H "apikey: $KEY" -H 'Content-Type: application/json' \
       -d "{\"email\": \"$1\...