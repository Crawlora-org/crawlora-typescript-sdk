# Crawlora JavaScript SDK Recipes

## Authentication

```js
const crawlora = new CrawloraClient({ apiKey: process.env.CRAWLORA_API_KEY });
```

Self-service account endpoints can use JWT auth:

```js
const crawlora = new CrawloraClient({ jwtToken: process.env.CRAWLORA_JWT_TOKEN });
```

## Typed Endpoints

```ts
const result = await crawlora.bing.search({ q: "coffee shops", count: 10 });
result.data?.results?.[0]?.title;
```

## Typed Dynamic Operations

```ts
const result = await crawlora.request("bing-search", { q: "coffee shops" });
result.data?.results?.[0]?.title;
```

Literal operation ids infer parameter and response types in TypeScript. Use the
grouped endpoint methods when you want the shortest call shape, and dynamic
operation calls when you store operation ids in app-level routing or jobs.

## Reddit And Brand

Newer platforms are grouped like every other endpoint:

```ts
const posts = await crawlora.reddit.search({ q: "typescript", subreddit: "programming" });
const postWithMetrics = await crawlora.reddit.post({ id: "1v8hy3q", include_metrics: true });
const commentsWithMetrics = await crawlora.reddit.comments({ id: "1v8hy3q", include_metrics: true, limit: 25 });
const brand = await crawlora.brand.retrieve({ domain: "stripe.com" });
```

Omit `include_metrics` for the 1-credit feed mode. Set it to `true` for the
3-credit anonymous HTML mode with public post and comment engagement metrics.

## Formula 1, BoardGameGeek, and Cricbuzz

The 1.51.0 contract adds these public platform groups. The full generated
reference is in [`operations.md`](operations.md).

```js
const seasons = await crawlora.request("formula1-seasons", {});
const taxonomy = await crawlora.request("boardgamegeek-taxonomy", {});
const navigation = await crawlora.request("cricbuzz-navigation", {});
```

## Epic Games, Hearthstone, NHL, and Serebii

The contract now includes free-game promotions, card filters, NHL season discovery,
and Pokémon GO event listings. See [`operations.md`](operations.md) for the full
operation reference.

```js
const promotions = await crawlora.request("epicgames-free-promotions", {});
const filters = await crawlora.request("hearthstone-filters", {});
const seasons = await crawlora.request("nhl-seasons", {});
const events = await crawlora.request("serebii-pokemongo-events", { category: "events.shtml" });
```

## NBA and HLTV

Use the new basketball catalog/standings endpoints alongside competitive Counter-Strike rankings.

```js
const enums = await crawlora.request("nba-enums", {});
const standings = await crawlora.request("nba-standings", {});
const rankings = await crawlora.request("hltv-rankings", {});
```

## Company Job Searches

Search public job listings directly from employer career sites:

```ts
const amazon = await crawlora.amazonJobs.search({ q: "software engineer", country: "US" });
const apple = await crawlora.appleJobs.search({ q: "machine learning", location: "United States" });
const google = await crawlora.googleJobs.search({ q: "data scientist", location: "Singapore" });
const meta = await crawlora.metaJobs.search({ q: "product manager", is_remote_only: true });
const tesla = await crawlora.teslaJobs.list({ query: "manufacturing", location: "Texas" });
```

## Threads Public Lookups

```ts
const profile = await crawlora.threads.profile({ username: "zuck" });
const post = await crawlora.threads.post({ username: "zuck", code: "DakyAavlKLZ" });
const results = await crawlora.threads.search({ q: "openai" });
const posts = await crawlora.threads.profilePosts({ username: "zuck" });
const replies = await crawlora.threads.postReplies({ username: "zuck", code: "DakyAavlKLZ" });
```

## Box Office Mojo Dataset

Search theatrical box-office records, fetch one title, and facet the same filter set.

```ts
const titles = await crawlora.datasets.boxofficemojoSearch({ q: "avatar", sort: "worldwide_desc" });
const avatar = await crawlora.datasets.boxofficemojoItem({ title_id: "tt0499549" });
const years = await crawlora.datasets.boxofficemojoFacets({ facet: "years_active", gross_band: "over_1b" });
```

## Software, Reviews, And Market Datasets

Build a Chrome extension competitive-intelligence view without downloading the
whole catalog: create a high-adoption shortlist, load chart-ready market
metrics, watch movers, and audit permission changes or one item's history.

```ts
const extensions = await crawlora.datasets.chromeExtensionsSearch({ q: "productivity", min_users: 10000, sort: "users_desc", page_size: 20 });
const metrics = await crawlora.datasets.chromeExtensionsMetrics({ days: 30, limit: 10 });
const movers = await crawlora.datasets.chromeExtensionsTrending({ item_type: "extension", page_size: 20 });
const permissionChanges = await crawlora.datasets.chromeExtensionsChanges({ change_type: "permissions", limit: 25 });
const history = await crawlora.datasets.chromeExtensionsHistory({ id: "fjgncogppolhfdpijihbpfmeohpaadpc", limit: 90 });

const cities = await crawlora.datasets.numbeoCitiesSearch({ country: "Portugal", sort: "quality_of_life_desc" });
const software = await crawlora.capterra.search({ q: "project management" });
const games = await crawlora.metacritic.browse({ type: "game", sort: "score" });
```

## Airbnb Host Profiles

Look up a public Airbnb host, then page through their listings and guest reviews.

```ts
const host = await crawlora.airbnb.host({ id: "65056940" });
const listings = await crawlora.airbnb.hostListings({ id: "65056940", page: 1 });
const reviews = await crawlora.airbnb.hostReviews({ id: "65056940", page: 1 });
```



## Airbnb Markets Dataset

Aggregate Airbnb short-term-rental market data — listing supply, ratings and nightly-price bands rolled up by country, metro and geo cell. Aggregate-only.

```ts
const markets = await crawlora.datasets.airbnbMarketsSearch({ group_by: "country", sort: "listings_desc" });
const fr = await crawlora.datasets.airbnbMarketsItem({ country: "FR" });
const density = await crawlora.datasets.airbnbMarketsNearby({ lat: 48.86, lon: 2.35, radius_m: 5000 });
```

## Airbnb Markets Dataset

Aggregate Airbnb short-term-rental market data — listing supply, ratings and nightly-price bands rolled up by country, metro and geo cell. Aggregate-only.

```ts
const markets = await client.datasets.airbnbMarketsSearch({ group_by: "country", sort: "listings_desc" });
const fr = await client.datasets.airbnbMarketsItem({ country: "FR" });
const density = await client.datasets.airbnbMarketsNearby({ lat: 48.86, lon: 2.35, radius_m: 5000 });
```

## TrustMRR Verified Startup Revenues

Browse verified startup revenues and the acquisition marketplace on TrustMRR: the marketplace snapshot, the revenue leaderboard, startup detail, and categories.

```ts
const deals = await client.trustMrr.trustmrrMarketplace();
const board = await client.trustMrr.trustmrrLeaderboard({ metric: "mrr" });
const startup = await client.trustMrr.trustmrrStartup({ slug: "stan" });
const cats = await client.trustMrr.trustmrrCategories();
const saas = await client.trustMrr.trustmrrCategory({ slug: "saas" });
```

## Film, TV, Music, And Books

Query four credential-free media catalogs — Discogs (music releases, artists and
labels), Letterboxd (films, ratings and members), TMDB (movies, TV and people),
and Goodreads (books, authors and lists):

```ts
// Discogs — the music database
const release = await client.discogs.release({ id: "249504" });
const artist = await client.discogs.artist({ id: "1289" });
const discogsHits = await client.discogs.search({ q: "daft punk", type: "artist" });

// Letterboxd — films, ratings and members
const film = await client.letterboxd.film({ slug: "parasite-2019" });
const histogram = await client.letterboxd.filmRatingHistogram({ slug: "parasite-2019" });
const popular = await client.letterboxd.popular({ period: "week" });

// TMDB — The Movie Database
const movie = await client.tmdb.movie({ id: "27205" });
const topRated = await client.tmdb.movieList({ category: "top_rated" });
const tmdbHits = await client.tmdb.search({ query: "inception", type: "movie" });

// Goodreads — books, authors and lists
const book = await client.goodreads.book({ id: "2767052" });
const reviews = await client.goodreads.bookReviews({ id: "2767052" });
const authorBooks = await client.goodreads.authorBooks({ id: "153394" });
```

## Retries, Timeouts, Headers, And Abort Signals

```js
const controller = new AbortController();
const crawlora = new CrawloraClient({
  apiKey: process.env.CRAWLORA_API_KEY,
  retries: 2,
  retryDelay: 250,
  headers: { "x-client": "example" }
});

const result = await crawlora.bing.search(
  { q: "coffee shops" },
  { timeout: 10000, signal: controller.signal }
);
```

Request headers override default auth, user-agent, and content headers
case-insensitively. Retryable API responses honor positive `Retry-After`
headers, capped at 30 seconds. Externally aborted requests are not retried.

## Text Responses

`responseType` must be `auto`, `json`, or `text`.

```js
const text = await crawlora.youtube.transcript(
  { id: "VIDEO_ID", format: "text" },
  { responseType: "text" }
);
```

## Errors

```js
try {
  await crawlora.bing.search({ q: "coffee shops" });
} catch (error) {
  if (error instanceof CrawloraError) {
    console.log(error.status, error.code, error.body, error.headers);
  }
}
```

## Custom Retries And Observability

```js
const crawlora = new CrawloraClient({
  retries: 3,
  maxRetryDelay: 10000,
  retryStatuses: [429, 503],                       // or:
  isRetryable: (status, error) => status >= 500,
  onRetry: (attempt, error, delay) => console.warn(`retry ${attempt} after ${delay}ms`, error.status),
  requestId: true,                                  // sets x-request-id; available as error.requestId
  logger: (event) => console.debug(event)
});
```

Branch on `CrawloraClientError` (4xx), `CrawloraServerError` (5xx), and
`CrawloraNetworkError` (transport).

## Pagination

```js
// page/offset (auto-detected)
for await (const page of crawlora.paginate("ebay-seller-feedback", { seller: "acme" })) { /* ... */ }

// per-item iteration
for await (const item of crawlora.paginateItems("ebay-seller-feedback", { seller: "acme" })) { /* ... */ }

// cursor/token pagination
for await (const page of crawlora.paginate("producthunt-leaderboard", {}, {
  cursorParam: "cursor",
  nextCursor: (p) => p.next_cursor
})) { /* ... */ }
```

## Streaming Responses

```js
const res = await crawlora.request("bing-search", { q: "coffee" }, { responseType: "stream" });
for await (const chunk of res.body) { /* ... */ }
```

## Environment Variables

`CRAWLORA_API_KEY` and `CRAWLORA_BASE_URL` are used when not set explicitly
(precedence: option > env > default).

## Middleware

```js
const crawlora = new CrawloraClient({
  beforeRequest: (ctx) => { ctx.headers["x-signature"] = sign(ctx); },
  afterResponse: (operationId, status, headers, body) => body // return a value to transform
});
```

## Idempotency And Per-Request Retries

```js
const crawlora = new CrawloraClient({ idempotencyKeys: true }); // stable key on POST/PATCH retries

await crawlora.request("bing-search", { q: "coffee" }, {
  retries: 5,
  isRetryable: (status) => status >= 500
});
```

## Rate Limiting

```js
const crawlora = new CrawloraClient({ rateLimit: 10, maxConcurrency: 4 });
```

## Ticketmaster, MLB, And Target

```js
const events = await crawlora.request("ticketmaster-search-events", { keyword: "jazz", page: 1 });
const schedule = await crawlora.request("mlb-schedule", { date: "2026-08-01" });
const filters = await crawlora.request("target-filter-options", { category_id: "5xt1a" });
```

## Optional Live Smoke Tests

```sh
CRAWLORA_API_KEY=... npm run example:bing-search
CRAWLORA_API_KEY=... CRAWLORA_YOUTUBE_VIDEO_ID=... npm run example:youtube-transcript
```

## Etsy

```js
const results = await crawlora.request("etsy-search", { q: "handmade mug" });
const listing = await crawlora.request("etsy-listing", { id: "4474501681" });
const shop = await crawlora.request("etsy-shop", { id: "gaguatelier" });
```

## Twitch And SoundCloud

```js
const channel = await crawlora.request("twitch-channel", { login: "caedrel" });
const streams = await crawlora.request("twitch-streams", { game: "league-of-legends", limit: 20 });
const track = await crawlora.request("soundcloud-track", { url: "https://soundcloud.com/artist/track-name" });
```

## News Publishers And Sports

```ts
const news = await crawlora.alCom.alcomNews();
const sports = await crawlora.sportskeeda.news();
```

## Recipe Search in v1.53.0

Search AllRecipes through the generated client; the full endpoint contract is in [`operations.md`](operations.md).

```js
const recipes = await crawlora.request("allrecipes-search", { q: "vegetarian pasta" });
```

## Racing, Golf, and Tennis in v1.53.0

The current contract includes NASCAR race schedules, PGA Tour player records, MotoGP riders, and WTA player and tournament data. See [`operations.md`](operations.md) for every operation.

```js
const tracks = await crawlora.request("nascar-tracks", {});
const players = await crawlora.request("wta-player-search", { q: "Iga Swiatek" });
```


## Additional Platform Catalogs

Yahoo Flea catalog relation lookup:

```ts
const related = await crawlora.request("yahooflea-catalog-related-catalogs", { catalog_id: "catalog-id" });
```


```ts
const arenaClub = await crawlora.request("arenaclub-auction-wins", {});
const refurbished = await crawlora.request("backmarket-categories", { market: "us" });
const beckett = await crawlora.request("beckett-pop-report-card", { master_item_id: 12345, grade_value: "10" });
const bunjang = await crawlora.request("bunjang-categories", {});
const cardTrader = await crawlora.request("cardtrader-blueprint", { id: 123, game: "magic" });
const collectr = await crawlora.request("collectr-filters", { kind: "categories" });
const dlsite = await crawlora.request("dlsite-genres", { site: "maniax" });
const kream = await crawlora.request("kream-brand-products", { slug: "brand-slug" });
const vividSeats = await crawlora.request("vividseats-categories", { category_id: "2" });
const auctions = await crawlora.request("yahooauctions-categories", {});
const flea = await crawlora.request("yahooflea-barter-fan-favorites", { q: "cards" });
const yuyutei = await crawlora.request("yuyutei-card", { game: "ws", set: "set-id", card_id: "card-id" });
```

```ts
const crunchbase = await crawlora.request("crunchbase-filters", {});
const hackernews = await crawlora.request("hackernews-maxitem", {});
const kworb = await crawlora.request("kworb-radio", {});
const linkme = await crawlora.request("linkme-page", {});
const pillar = await crawlora.request("pillar-page", {});
const stan = await crawlora.request("stan-page", {});
const steamcharts = await crawlora.request("steamcharts-search", {"q": "dota 2"});
const taplink = await crawlora.request("taplink-page", {});
const tcdb = await crawlora.request("tcdb-card-of-the-day", {});
```
