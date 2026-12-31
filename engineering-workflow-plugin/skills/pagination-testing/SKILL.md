---
name: pagination-testing
description: Diagnose repeated rows, cursor loops or missing results when a user reports broken Load more controls, infinite scroll or paginated API imports.
---

# Test cursor pagination

Use a fixed query to distinguish upstream page errors from client caching and rendering problems.

## When to Use

- "The same cards show up twice when I click Load more."
- "The import ends after the first short page."
- "I changed the city and the previous results came back."

## Instructions

1. Find the request builder, cache key and list update code. Identify the stable row ID and the signal for the last page. Read the API contract before assuming an empty page means the end.
2. Reproduce locally with fixtures first. Use a page size of two. Return IDs A and B with cursor X, then C with cursor Y, then D without a cursor. The output should be A, B, C, D with exactly three requests. A short middle page still has a cursor.
3. Test failures separately. Repeat B with a new cursor to catch duplicates. Return distinct IDs with X twice to catch a loop. Cap requests and record the first failing page. Avoid logging credentials, full cursors or response bodies.
4. Compare request and UI state. If the same page is fetched twice, check that the cache key includes the cursor and that the query builder encodes it once. If requests are distinct but the UI repeats rows, check append logic and stable list keys.
5. Change one filter while page two is pending. Return the new first page, then resolve the older request. Assert that the old rows never appear and the next request uses the new cursor.
6. Add the smallest failing test in the project's existing test runner. Run it before and after the fix. Report the first failing transition and which inputs you tested.

## Optional public example

If the user wants a live example, the [Jobs API](https://thejobsapi.com/docs/mcp) sample requires no credentials. Use Node.js 22+ and save this as `check.mjs`. Run `node check.mjs --test` for the local fixtures or `node check.mjs` for up to three public US pages. Never forward project data to the sample endpoint.

```js
import assert from 'node:assert/strict'

function checkPage({ jobs, next_cursor: cursor }, page, ids, cursors) {
  assert.ok(Array.isArray(jobs) && jobs.length <= 3, 'Invalid page ' + page)
  for (const job of jobs) {
    assert.ok(job.id != null && String(job.id).trim(), 'Missing ID on page ' + page)
    const id = String(job.id)
    assert.ok(!ids.has(id), 'Duplicate ID on page ' + page)
    ids.add(id)
  }
  if (cursor == null || cursor === '') return null
  assert.equal(typeof cursor, 'string')
  assert.ok(!cursors.has(cursor), 'Repeated cursor on page ' + page)
  cursors.add(cursor)
  return cursor
}

if (process.argv.includes('--test')) {
  const run = data => checkPage(data, 2, new Set(['1']), new Set(['a']))
  assert.throws(() => run({jobs: [{id: 1}]}), /Duplicate ID/)
  assert.throws(() => run({jobs: [], next_cursor: 'a'}), /Repeated cursor/)
  assert.equal(run({jobs: [{id: 2}], next_cursor: 'b'}), 'b')
  assert.equal(run({jobs: []}), null)
  console.log('Four offline checks passed')
} else {
  const ids = new Set()
  const cursors = new Set()
  const url = new URL('https://api.thejobsapi.com/v1/demo/jobs?limit=3')
  for (let page = 1; page <= 3; page++) {
    const res = await fetch(url, {signal: AbortSignal.timeout(10000), redirect: 'error'})
    assert.ok(res.ok, 'HTTP ' + res.status)
    const cursor = checkPage(await res.json(), page, ids, cursors)
    console.log({page, unique: ids.size, hasNext: cursor !== null})
    if (cursor === null) break
    url.searchParams.set('cursor', cursor)
  }
}
```

With three full pages the cumulative counts should be 3, 6 and 9. If the first page has no cursor, report that the transition was untested. Use local fixtures for CI.
