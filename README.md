# JSON Response Normalizer

A simple JavaScript project for normalizing an API response into a smaller list of published article summaries.
##How It Works
getPublishedArticles() filters the response data
toArticleSummary() transforms one full article into a smaller summary
normalizeArticles() combines both helper functions

## Features

- Filter only published articles
- Convert full article objects into smaller summary objects
- Extract nested values like author name and views
- Keep the original API response unchanged
- Reuse helper functions for cleaner code

## Functions

### `getPublishedArticles(response)`
Returns only articles where `status` is `"published"`.

### `toArticleSummary(article)`
Returns a smaller object with:
- `id`
- `title`
- `authorName`
- `views`

### `normalizeArticles(response)`
Returns summaries for published articles only.
