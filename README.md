[Apify Reddit API](https://apify.com/practicaltools/apify-reddit-api?fpr=data)

⚠️ Need Daily Alerts? If you are trying to monitor keywords for leads, this actor might fetch duplicates. For "Smart Monitoring" (New posts only + Negative Keywords), use our [Reddit Keyword Monitor](https://apify.com/practicaltools/reddit-keyword-monitor) instead.

### 🚀 Choose the Right Tool for Your Needs

| Feature | ⚡ Fast Reddit Scraper (API) | 🧠 Smart Lead Monitor |
| --- | --- | --- |
| **Best For** | Bulk Data / AI Training | Lead Gen / Brand Alerts |
| **Price** | **Lowest ($2/1k)** | Premium Logic |
| **Deduplication** | ❌ (Raw Dump) | ✅ **Auto-Deduplication** |
| **Filters** | Basic | **Advanced (Negative Keywords)** |
| **State** | Stateless | **Stateful (Remembers history)** |
| **Link** | Get Raw Data → | [Find Leads →](https://apify.com/practicaltools/reddit-keyword-monitor) |

# Reddit API Actor

This Apify Actor lets you extract data from Reddit using Reddit's official OAuth2 API (no end-user login required). It enables you to scrape posts, comments, and user info from Reddit communities, posts, and user profiles—without end-user authentication or API key setup.

## What does this Actor do?

- Scrape subreddits (communities) and get top/new/hot posts
- Extract Reddit posts with title, text, username, number of comments, votes, and media
- Get Reddit comments, timestamps, points, usernames, post and comment URLs
- Scrape user details, their most recent posts, and comments
- Sort scraped data by Relevance, Hot, Top, or New
- Scrape by specific Reddit URLs or by keyword search

## What data can you extract?

- Subreddit details: name, number of members, description, URL
- Reddit posts: title, text, username, votes, media, timestamps
- Reddit comments: body, username, upvotes, timestamps, parent/post info
- User details: profile info, karma, recent posts/comments

## Why Choose This Actor?

- **Half the price of competitors** – Only **$0.002 per result** ($2 per 1,000), compared to $4 per 1,000 elsewhere.
- **Fair billing** – Pay only for the actual results you receive. No per-run or start fees.
- **Official Reddit API** – 100% compliant, stable, and reliable.
- **Super fast** – Uses the API, not scraping, so you get results in seconds.
- **Transparent** – Costs scale linearly with data volume. Easy to predict, no surprises.
- **Developer-friendly** – Clean JSON output, well-structured schema, and easy integration.

# Pricing

Our pricing is simple, transparent, and **Minimum 4× cheaper than competitors**.

**Pay-As-You-Go:**

- $2.00 per 1,000 results stored (posts, comments, users, or communities)
- No per-run fees — you only pay for the data you actually get
- First 1,000 results per month free

**How it works:**

- You are charged for the number of items returned (posts, comments, users, communities) per run.
- At the end of each run, the actor counts the results and charges accordingly.
- Example: If your run returns 10,000 results, you pay $20 (first 1,000/month are free).

**Why this model?**

- Fair: You don't pay just to start an actor.
- Predictable: Costs scale linearly with results.
- Efficient: Built on Reddit's official API, not scraping, so you get reliable data.

**Competitor Comparison:**

- Most competitors charge $4.00+ per 1,000 results, plus per-run fees.
- Our actor: $2.00 per 1,000 results, no per-run fees.

## How it works

The actor has two modes that can be used independently or together:

### Mode 1: Start URLs (direct scraping)

Provide one or more Reddit URLs. The actor detects the URL type and acts accordingly:

| URL type | What you get |
| --- | --- |
| `reddit.com/r/python/` | Posts from the subreddit feed + optional community metadata |
| `reddit.com/r/python/comments/abc123/` | That specific post + its comments (with nested replies) |
| `reddit.com/user/someuser/` | User profile + their recent posts |

### Mode 2: Search Queries

Provide one or more search queries. Each runs independently and searches **all of Reddit** by default. Use the search type flags to control what kinds of results you get:

> **Tip:** wrap a query in quotes for exact phrase matching — `"web scraping"` only matches that exact phrase, while `web scraping` matches posts containing both words anywhere.

- **Search Posts** — posts whose title or body matches the keyword *(on by default)*
- **Search Comments** — comments whose body contains the keyword (works by finding relevant posts and then filtering their comments)
- **Search Communities** — subreddits matching the keyword
- **Search Users** — Reddit accounts matching the keyword

### Combining both

If you provide a **subreddit URL + a search query together**, the search is scoped to that subreddit instead of all of Reddit. This is equivalent to using Reddit's search-within-subreddit feature.

> Post and user URLs are always fetched directly, regardless of search queries.

### Getting comments alongside posts

By default, posts returned from a subreddit feed or keyword search include only metadata (title, upvote count, number of comments, etc.) — not the actual comments. To get comments embedded in each post result, enable **Fetch Comments for Each Post**. Note this makes one extra API call per post.

---

## How to use

1. Add Reddit URLs to **Start URLs** and/or keywords to **Search Queries**
2. Configure sort order, time filter, max items, and any skip/fetch options
3. Run the Actor on Apify or locally with `apify run`
4. Download results in JSON, CSV, XML, or Excel format

## Example inputs

**Scrape a subreddit feed:**

```
{
  "startUrls": [{ "url": "https://www.reddit.com/r/javascript/" }],
  "sort": "hot",
  "maxItems": 50,
  "skipCommunity": true
}
```

**Search for posts and their comments:**

```
{
  "searches": ["web scraping"],
  "searchPosts": true,
  "searchComments": true,
  "fetchPostComments": true,
  "sort": "relevance",
  "time": "month",
  "maxItems": 25
}
```

**Search within a specific subreddit:**

```
{
  "startUrls": [{ "url": "https://www.reddit.com/r/python/" }],
  "searches": ["web scraping"],
  "searchPosts": true,
  "sort": "relevance",
  "maxItems": 25
}
```

**Fetch a post with all its comments:**

```
{
  "startUrls": [{ "url": "https://www.reddit.com/r/python/comments/abc123/some_post/" }],
  "skipComments": false
}
```

**Scrape a user profile:**

```
{
  "startUrls": [{ "url": "https://www.reddit.com/user/someuser/" }],
  "skipUserPosts": false,
  "maxItems": 50
}
```

### A note on `maxItems`

`maxItems` is a **per-job** limit. Each URL and each search query is a separate job, so total output can be higher than `maxItems`. For example, two search queries with `maxItems: 25` can return up to 50 posts total.

## Example output

```
[
    {
        "id": "1o54rpqv4d",
        "url": "https://www.reddit.com/user/PlebbitOG/",
        "username": "PlebbitOG",
        "userIcon": "https://styles.redditmedia.com/t5_ear3qt/styles/profileIcon_5dyhmqzr8xye1.jpeg?width=256&height=256&crop=256:256,smart&s=b4bdf21a2c6e1a72c1b7792e7c81c398d80af011",
        "postKarma": 1669,
        "commentKarma": 274,
        "description": "\n\n",
        "over18": false,
        "createdAt": "2025-04-26T20:51:57.000Z",
        "scrapedAt": "2025-08-31T10:45:08.456Z",
        "dataType": "user"
    },
    {
        "id": "t3_abcdefg",
        "parsedId": "abcdefg",
        "url": "https://www.reddit.com/r/javascript/comments/abcdefg/example_post/",
        "username": "exampleuser",
        "title": "Example Post Title",
        "communityName": "r/javascript",
        "parsedCommunityName": "javascript",
        "body": "This is an example post body.",
        "html": null,
        "numberOfComments": 5,
        "upVotes": 42,
        "isVideo": false,
        "isAd": false,
        "over18": false,
        "createdAt": "2025-08-30T17:37:51.000Z",
        "scrapedAt": "2025-08-31T10:45:08.456Z",
        "dataType": "post"
    }
]
```

## Use cases

- Track discussions about your brand or product
- Research topics and gather opinions
- Monitor trends, news, and PR opportunities
- Perform sentiment analysis on Reddit comments

## FAQ

**Is Reddit scraping legal?**
Scraping public Reddit data is generally allowed, but always comply with Reddit's terms of service and use data responsibly.

**Do I need proxies?**
No.

**Can I export data?**
Yes, you can export results in JSON, CSV, XML, or Excel formats from the Apify platform or via API.

**Does this use the official Reddit API?**
Yes, this actor uses Reddit's official OAuth2 API for all data extraction. No end-user login or API key setup is required—API credentials are built in for seamless access.

---

For more details, see the Input Schema tab or the code comments.