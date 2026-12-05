# Question (Or focus area for an interview question)

Design a web news feed application that lets users browse a feed of posts, react to posts, and create new posts.

# Requirements

- Browse news feed containing posts by the user and their friends.

- Liking and reacting to feed posts.

- Creating and publishing new posts.

Commenting, sharing, and opening a single post surface to read replies or comments can be discussed further down but are not included in the core scope.

##### What kind of posts are supported? - Primarily text and image-based posts.

##### What pagination UX should be used for the feed? - Infinite scrolling. It is also worth discussing how newer posts are surfaced at the top without silently disrupting what the user is reading.

##### Will the application be used on mobile devices? - Not a priority, but a good mobile experience would be nice.

## Functional Requirements

- Users should be able to browse news feed containing posts by the user and their friends.

- Users should be able to like and react to feed posts.

- Users should be able to create and publish new posts.

## Non Functional Requirements

- Infinite Scrolling
- Jank free scrolling
- Support text and images
- Low latency
- Responsive Design (low priority)

# Architecture / high-level design

## Rendering approach

For a personalized signed-in feed, the main benefit of rendering on the server is performance, not SEO. The content is already personalized, so search indexing is much less important than keeping the session interactive and responsive.

That makes CSR the best default answer for the home feed. The feed is highly interactive, heavily personalized, and benefits from keeping state alive in the browser over a long-lived session. This is a long-session state-management tradeoff, not a claim that CSR has the fastest cold start. **To keep LCP competitive, the CSR shell still needs tight budgets for app-shell bytes, initial feed data, and critical JavaScript. SSR or hybrid rendering can still be good choices for public post pages, marketing surfaces, or logged-out experiences, but the signed-in home feed should default to CSR**.

    Default to CSR for the signed-in home feed

    If you need to pick a rendering strategy quickly in an interview, that's the safe answer. Mention SSR or hybrid rendering for public post pages, logged-out surfaces, or routes where SEO and cold-start content matter more.

### My opinion

In practice, frameworks like Next.js and TanStack Start let products mix rendering strategies by route or surface when needed. So in modern frontend development and in all practicality the answer is not purely CSR or SSR but hybrid only with the feed data/state living in browser for

- long-lived session
- heavily personalized
- interaction heavy

## Navigation approach

Website navigation usually follows either a single-page application (SPA) or multi-page application (MPA) model.

- Single-page application (SPA): The app loads once, then uses JavaScript to update the URL, fetch data, and update the DOM without a full page reload.
- Multi-page application (MPA): Each route is a separate HTML page, and navigation triggers a full page reload.

**For a feed product, SPA is the stronger default. The biggest reason is shared client state. Most users open a post from the feed itself. In an SPA, the main post details such as text, media, and author data may already be in the store, so navigation to the post detail page can feel nearly instant, and only replies or comments need to be fetched after navigation**.

**In an MPA, navigation tears down the current page state and rebuilds it from scratch. That makes transitions feel slower and discards useful in-memory state such as cached entities, optimistic updates, composer drafts, and scroll position.**

## Architecture layers

![alt text](assets/feed_high_level_architecture.png)

But Note -

For a news feed built with React Query, the flow is:

View ← React Query (cache/selectors) ← Data Access (fetchers) ← Server

No intermediate client-store hop is needed for server-originated data. The GreatFrontEnd diagram's "Client store" step is a generic abstraction that assumes a Redux-style architecture; if you're using React Query, you can (and should) treat React Query's cache as your server-state store and keep Redux/Zustand for client-only state.

**Data access**: This layer abstracts communication with the backend APIs. It handles network requests, response parsing, caching policy, pagination, retries, and transformations that convert raw API responses into structures that are easy for the store to consume.

# Data model / entities

The `User` entity represents authors and other participants that appear throughout the feed.

```
type PostBody = {
  text: string;
  // UTF-16 code-unit offsets into NFC-normalized text.
  entities: Array<{
    type: 'mention' | 'hashtag' | 'link';
    start: number;
    end: number;
    userId?: string;
    url?: string;
  }>;
};

type ReactionType = 'like' | 'love' | 'haha' | 'wow' | 'sad' | 'angry';

type EngagementSummary = {
  reactions: Record<ReactionType, number>;
  totalReactions: number;
  commentCount: number;
  shareCount: number;
};

type Post = {
  id: string;
  authorId: string;
  body: PostBody;
  mediaIds: string[];
  engagementSummary: EngagementSummary;
  viewerReaction: ReactionType | null;
  viewerHasShared: boolean;
  createdAt: string; // ISO 8601
};

type RelationshipToViewer = {
  isFriend?: boolean;
  isFollowing?: boolean;
  isMuted?: boolean;
  isBlocked?: boolean;
};

type User = {
  id: string;
  name: string;
  handle: string;
  profilePhotoUrl: string;
  isVerified: boolean;
  relationshipToViewer: RelationshipToViewer;
};

```

## Feed Entity

The `Feed` entity represents the ordered feed itself. It should be thought of as a list of post IDs annotated with pagination and freshness metadata rather than as a list of fully nested post objects.

```
type Feed = {
  id: string;
  generation: string;
  postIds: string[];
  olderCursor: string | null;
  newerCursor: string | null;
  hasOlder: boolean;
  hasNewer: boolean;
  lastFetchedAt: number | null;
};
```

## Normalized store structure

These entities should live in a normalized client store where each unique entity is stored exactly once and relationships are represented by IDs rather than nested copies. This mirrors relational database design, but applied inside the browser.

```
type Media = {
  id: string;
  src: string;
  previewSrc?: string;
  alt: string;
  width: number;
  height: number;
};

type ComposerDraft = {
  body: PostBody;
  mediaIds: string[];
  uploadState: 'idle' | 'uploading' | 'failed';
  submitState: 'idle' | 'submitting' | 'submitted' | 'failed';
};

type Store = {
  feedsById: Record<string, Feed>;
  postsById: Record<string, Post>;
  usersById: Record<string, User>;
  mediaById: Record<string, Media>;
  composerDraft: ComposerDraft;
};

```

![[assets/Normalization Architecture.png]]

### Why normalization is important

Same user can appear as the author of one post, the resharer of another, and the author of a reply elsewhere. A single profile update then has to be found and rewritten in every embedded copy. Normalization sidesteps this: a change to `usersById[id]` is reflected everywhere that entity is referenced by ID, reactions and shares update one canonical `Post` record, and loading more posts becomes a merge of IDs and entities instead of an append of nested blobs.

Data fetched from the server does not need to arrive normalized. Either the server returns a compact normalized payload, or the data access layer normalizes nested responses before writing them into the store. API simplicity favors the nested-then-client-normalize shape; serving weak client devices favors pushing normalization to the server. Large production feed products typically do the latter.

### Data Normalization is important for apps like

- Feed apps (Facebook, X, Reddit, Instagram, Pintrest)
- Real Messaging Apps (Slack, WhatsApp, Discord)
- Video Streaming Apps for actors info
- Music Streaming Apps for artists info
- For restaurants in swiggy or zomato

# Interface definition (API)

GET /feed?count={val}&cursor={val}

POST /posts

## Pagination

**Cursor vs Offset based pagination**

**Why cursor-based pagination is better than offset-based pagination for continuously growing data**

- **Consistency during inserts and deletes:** Offset pagination slices rows by position (`OFFSET`). When new items are inserted or old ones are deleted, row positions shift—causing duplicate items or skipped items between pages. Cursor pagination points to a specific boundary using an opaque cursor based on a deterministic sort order and unique key (often a compound key like `(timestamp, id)`), keeping pages stable as data changes.

- **Performance at depth:** `OFFSET N LIMIT M` forces the database to scan and discard `N` rows before returning `M` rows, getting slower as `N` grows. Cursor pagination filters directly with a `WHERE` clause on an indexed sort key plus `LIMIT`, letting the database seek to the right spot and read only the needed rows.

  **For dynamic feeds, reach for cursor-based pagination by default**

  Offset pagination is mainly a better fit for relatively static, page-numbered lists such as classic search results or admin tables.

## Dynamic loading count

- If the first feed request is initiated on the client in a CSR flow, the app can read `window.innerHeight` before requesting data and size the initial page more accurately.
- If the initial feed response is rendered on the server, the server does not know the viewport height ahead of time, so it usually overfetches slightly.
- Subsequent fetches can then adapt based on the measured viewport height.

## HTTP caching, deduplication, and idempotency

- **Idempotent writes across retries:** Generate an idempotency key (like a UUID) when the user first submits a post, reaction, or share—not on each retry. That way, retries from the app, Service Worker, or network proxies replay the same key and the server safely returns the original result instead of duplicating the action.
- **Smart caching and account isolation:** Cached feed data speeds up loads, while normalized stores keep shared entities (like posts and authors) consistent across screens.
- **Coalescing and cancelling reads:** Coalescing merges identical in-flight reads into one request, while `AbortController` cancels outdated reads when filters or views change. Keep reaction mutations separate—order or version them per post, ignore out-of-order stale replies, and sync with the latest server state.

## Post Creation

- If the post has media attachments, the typical flow is to initiate the upload first via a separate endpoint such as `POST /media/uploads`, receive a media ID or presigned upload URL in the response, and then include that media ID in the post creation payload.
-  In many production systems, the upload endpoint usually returns a presigned URL so the client can upload directly to blob storage.

  Upload media binaries first, then create the post by `mediaId`

  For posts with attachments, upload the binary first, get a `mediaId` back, then include that ID when creating the post. In production, the upload step often involves getting a presigned URL so the client uploads directly to blob storage, keeping large uploads off the application server and letting post creation stay a small JSON request.

![[/assets/Post creation flow.png]]

# Optimizations (focus on scroll performance, write reliability, and long-running sessions)

## Feed list

The feed list refers to the container element that contains the feed post items. Once the pagination contract is decided at the API layer, the main frontend concerns here are rendering long lists efficiently and keeping scrolling smooth.

### Virtualized lists

With infinite scrolling, the feed lives in one long-lived scroll container. As the user scrolls further down, more posts are appended to the DOM, and with feed posts having complex DOM structure (lots of details to render), the DOM size rapidly increases. As social media websites are long-lived applications (especially if they are single-page apps) and the feed items list can easily grow very long quickly, the number of feed items can cause performance issues in terms of DOM size, rendering, and browser memory usage.

A virtualized list renders only the posts in the viewport plus a small overscan window. In practice, Facebook replaces the contents of off-screen feed posts with spacer `<div>`s whose inline height (e.g. `style="height: 300px"`) matches the measured height of the real content, so scroll position is preserved while the heavy subtree is removed from the DOM. This improves rendering performance in terms of:

- **Browser painting**: Fewer DOM nodes to render and fewer layout computations to be made.
- **Virtual DOM reconciliation**: In frameworks that use a virtual DOM (e.g. React, which Facebook uses to render the feed), a simpler empty subtree makes diffing against the previous tree cheaper and produces a smaller set of real DOM mutations.

Both Facebook and Twitter websites use virtualized lists.

Virtualization works best when each item has a stable key and the client keeps track of measured heights carefully. Feed items can be tricky because text wraps differently across layouts and media loads asynchronously, so the virtualization layer may need spacer elements, measurement caches, and recomputation when image dimensions become known. The payoff is not just fewer DOM nodes; it is also less layout thrashing and more predictable scroll performance in long sessions.

Virtualization affects keyboard focus and browser find-in-page. First, a focused element that scrolls out of the window gets unmounted, which loses focus. When a user opens a reaction menu and then scrolls, the virtualization layer needs to either keep recently focused items mounted or restore focus programmatically when they remount. Second, browser find-in-page (`Ctrl/Cmd+F`) only searches DOM that is present, so content outside the window is invisible to it; products sometimes add an in-app search or widen the overscan window when find-in-page is invoked via a keydown hint.

### Infinite scrolling

An infinite scrolling feed works by fetching the next set of posts when the user has scrolled to the end of their current loaded feed. This results in the user seeing a loading indicator and a short delay where the user has to wait for the new posts to be fetched and displayed.

A way to reduce or entirely eliminate the waiting time is to load the next set of feed posts before the user hits the bottom of the page so that the user never has to see any loading indicators.

A trigger distance of around one viewport height should be sufficient for most cases. The ideal distance is short enough to avoid false positives and wasted bandwidth but also wide enough to load the rest of the contents before the user scrolls to the bottom of the page. A dynamic distance can be calculated based on the network connection speed and how fast the user is scrolling through the feed.

There are two popular ways to implement infinite scroll. Both involve rendering a marker element at the bottom of the feed:

1. **Listen for the `scroll` event**: Add a `scroll` event listener (ideally throttled) to the page or a timer (via `setInterval`) that checks whether the position of the marker element is within a certain threshold from the bottom of the page. The position of the marker element can be obtained using [`Element.getBoundingClientRect`](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect).
2. **Intersection Observer API**: Use the [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) to monitor when the marker element is entering or exiting another element or intersecting by a specified amount.

The Intersection Observer API is a native browser API and is preferred over `Element.getBoundingClientRect()`.

> The Intersection Observer API lets code register a callback that runs when a watched element enters or exits another element or the viewport. This avoids hand-rolled scroll polling and lets the browser optimize intersection tracking.

This same infrastructure can also be used to prefetch the next page slightly before the user reaches the boundary, reducing the chance that they ever see a loading state at all.

### Loading indicators

For users who scroll really fast, even though the browser kicks off the request for the next set of posts before the user reaches the bottom of the page, the request might not have returned yet and a loading indicator should be shown to reflect the request status.

Rather than showing a spinner, the better default is a skeleton placeholder that resembles the structure of a post. A lightweight [shimmer loading effect](https://docs.flutter.dev/cookbook/effects/shimmer-loading) can be layered on top, but the important part is reserving the expected layout so the real content can swap in with minimal visual jump.

### Preserving scroll position on remounting

Feed scroll positions should be preserved if users navigate to another page and back to the feed. This can be achieved in single-page applications if the feed list data is cached within the client store along with the scroll position. When the user goes back to the feed page, since the data is already on the client, the feed list can be read from the client store and immediately presented on the screen with the previous scroll position; no server round-trip is needed.

This is even more important when the product supports navigating from the feed into a single post page and back. If the client already has the feed entities and scroll position cached, the round-trip back to the feed can feel instantaneous.

For a dynamic feed, persist a stable anchor post ID, its within-post offset, and the feed generation instead of relying only on a raw pixel position. Restore after item measurements stabilize; keep the pixel offset only as a fallback. Races between restoration and item remeasurement only need discussion if the interviewer asks about this edge case.

### Stale feeds

It's not uncommon for users to leave their news feed application open as a browser tab and not refresh it at all. It'd be a good idea to prompt the user to refresh or refetch the feed if the last fetched timestamp is more than a few hours old, as there can be new posts and the loaded feed is considered stale. When a new feed is refetched, the current feed can be entirely removed from memory to free up memory space.

Another approach is to automatically append new feed posts to the top of the feed, but that might not be desired and extra care has to be taken in order not to affect the scroll position.

As of writing, Facebook forces a feed refresh and scrolls to the top if the tab has been left open for a certain duration.

A middle-ground approach, which many feed products use, is to fetch newer posts in the background and show a "New posts available" banner at the top of the feed. That preserves the user's reading position and gives them control over when those newer posts should be merged into the visible list.

## Networking, resilience, offline, and retries
