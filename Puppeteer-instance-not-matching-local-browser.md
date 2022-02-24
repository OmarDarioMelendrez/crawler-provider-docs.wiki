### Problem
Running the scraper you see a different page that you would in your browser. 

### Proposed solution
When the scraper is executed it runs a Puppeteer instance with a custom user agent probably different than yours in your browser. You can try setting a different user agent with the following snippet.

```js
 preProcessFn: async (request, page, config) => {
    await page.setUserAgent (
      'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/84.0.4147.125 Safari/537.36 (compatible: Remo/0.1; +https://www.remotasks.com/en/info.txt)'
    )
  }
```
### User Agents allowed to use

```ts
'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/84.0.4147.125 Safari/537.36 (compatible: Remo/0.1; +https://www.remotasks.com/en/info.txt)'

'Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X...AppleWebKit/537.36 (KHTML, like Gecko) Chrome/41.0.2272.96 Mobile Safari/537.36 (compatible; Remo/0.1; +https://www.remotasks.com/en/info.txt)'
```