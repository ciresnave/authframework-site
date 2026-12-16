# authant.net one-page brand site (ROADMAP row 4 of the foundation site, decision 251 B)

Status: built as `/authant`. PM ready word 2026-12-16 (authframework.dev live).
Decision 251 (CireSnave 2026-10-22): "A for now and B when each project becomes ready." A is the 301 from
`authant.net` to `authframework.dev` (row 2, still waiting on PM brand-zones, then CireSnave's NS change).

## What the page is

One static page at `authant.net` (and `www`), no JavaScript needed. It says only what the sources below support:

| Element | Claim | Source |
|---|---|---|
| Name | "AuthAnt" as the brand for the auth-framework crate | `authframework-site` `docs/DESIGN.md` "Naming": rename approved 2026-10-21, pending. See fork 1 |
| One sentence | An authentication and authorization framework for Rust; currently a release-candidate line | the same sentence authframework.dev already renders from its sourced table |
| Links | authframework.dev (the site), `ciresnave/auth-framework` (source), crates.io, docs.rs | link targets only; the site checks them at build |
| Footer | Thinker's Foundation credit and licence line | this repo's existing footer |

Excluded, as on authframework.dev: no hosted-service, sandbox, performance, compliance or adoption claim; no version
number typed by hand (a version, if shown, is read from crates.io at build, and the build fails if it cannot be read).

## Decisions (pm-web 2026-12-16)

1. Name: the page says "AuthAnt is published today as the `auth-framework` crate", true before and after the rename.
2. Hosting: a route (`/authant`) in this site, reusing `claims.ts` and the build-time crates.io read; no second copy elsewhere.
3. The page reads right on authframework.dev until `authant.net` is bound. Binding (zones, nameservers, Worker custom domain)
   is the PM's `plan.mjs` and CireSnave's dashboard, never run from here. Open for that step: a custom domain serves `/`, so
   `authant.net/` would show the crate home until a host-to-path rule maps it to `/authant`; that rule is the PM's.
