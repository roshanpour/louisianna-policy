# Louisianna — Privacy Policy

_Last updated: 2026-06-25_

Louisianna ("the app", "we") is a museum-visit tracker with a social
layer. This policy explains what data the app collects, where it's
stored, who can see it, and how you can delete it. We try to keep this
short and honest.

## 1. What we collect

When you use Louisianna, we store:

- **Account identity.** Louisianna uses **Sign In with Apple** as the
  only authentication method. Apple shares your Apple ID with us as an
  anonymous identifier, plus the name and email address you choose to
  share at sign-in time. You can pick "Hide My Email" and Apple will
  give us a private relay address instead. We never see your Apple
  password.
- **Profile information you provide.** Your username (required, must
  be unique), display name (optional), bio (optional), and avatar photo
  (optional).
- **Your visit log.** For each visit you log: the museum's name, city,
  country, category, the Google Places ID (when logged via search),
  the date you visited, your rating (1–5), your written review, an
  optional ticket-price amount, an optional list of friends you tagged,
  and any photos you attached.
- **Your exhibit reviews.** When you log an exhibit during a visit:
  the exhibit you picked (or created), your rating, and your review.
- **Your wishlist.** Places you've saved but not yet visited.
- **Your follow relationships.** The list of users you follow, and
  (derived from other users' follow lists) the list of users who
  follow you.

We do **not** collect: precise location, device identifiers beyond
what Apple provides for Sign In with Apple, contacts, calendar,
advertising IDs, analytics events, or crash telemetry.

## 2. What other users can see

Louisianna is built as a public, Letterboxd-style network. Once you
create an account, the following are visible to any other signed-in
Louisianna user:

- Your **profile** (username, display name, bio, avatar) and the fact
  that you exist (you'll appear in username search).
- Your **visits** (museum, date, rating, review, photos you attached).
- Your **wishlist** (museums you want to visit).
- Your **exhibit reviews** — these aggregate per exhibit, so a review
  you write of "Picasso retrospective at MoMA" appears on that
  exhibit's page alongside other users' reviews.
- The list of users you **follow** and who **follows you**, plus the
  follower/following counts on your profile.
- **Tags** on visits — if another user tags you, the tag is visible to
  anyone viewing that user's visit. You can untag yourself at any time
  from the visit's detail page.

What is **NOT** visible to other users:

- Your **email address** (whether real or Apple's private relay).
- Your **Apple ID identifier**.

## 3. Where the data lives

Louisianna stores your data with **Supabase Inc.**, a hosted Postgres
and object-storage provider, in the United States. Photos are stored
in private buckets and served over short-lived signed URLs; database
access is gated by row-level security policies on the server.
Supabase's privacy practices: https://supabase.com/privacy.

We use **Google Places API** to power the "Search a museum" feature.
When you type a query, the text of your query is sent to Google to
return matching places. Google's privacy policy:
https://policies.google.com/privacy.

We use **Wikipedia's REST API** to fetch thumbnail photos and short
descriptions for museums you search or view. When this happens, the
museum's name is sent to Wikipedia as part of an unauthenticated
request. Wikipedia's privacy policy:
https://foundation.wikimedia.org/wiki/Privacy_policy.

We do not sell, rent, or share your data with any other third party.

## 4. Account deletion

You can permanently delete your Louisianna account in-app at any time
from **Profile tab → "…" menu → Edit Profile → Delete Account**.

Deleting your account removes your profile, all your visits, all your
exhibit reviews, all the tags pointing at you, all your follow
relationships, all your wishlist items, and your authentication
identity from our servers. This is permanent and cannot be undone.
Photos you uploaded remain in storage briefly after deletion as
orphaned files; we sweep these periodically. Exhibit catalog entries
you originally created remain in the shared catalog (with your name
detached) so other users' reviews of those exhibits aren't broken.

## 5. Children

Louisianna is intended for users aged 13 and older. We do not
knowingly collect data from children under 13. If you believe we
have, contact us and we will delete the data.

## 6. Changes to this policy

We may update this policy as the app evolves. The "Last updated" date
at the top reflects the most recent change. Material changes will be
reflected in the app and on this page.

## 7. Contact

Questions about this policy, or about your data:

**roshan.pourghasemi13@gmail.com**

— Louisianna
