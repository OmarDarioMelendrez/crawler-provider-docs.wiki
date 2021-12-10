<h2 id="scraper-structure">Scraper structure</h2>

The scraperConfig object exported by your config file consists of different configurations. 

We could separate those in 3 sections:

- [Variants extractor Strategy](#variants-strategy)
- [General configuration](#general-configuration)
- [Extractors](#extractors)

<h3 id="general-configuration"> General configuration </h3>

This are configs related to the whole scraper.

`sectionSelector`:  

Selector of context in which all the other extractors will be executed. You should add here the minimum selector that wraps all the other info that you will collect later. If the provider's page includes a comments section, or related products for example, you should avoid adding it. 

Type: String.

Optional: true.

Example:  

```jsx
sectionSelector: ".product-container"
```

`postNavigateFns`:

Array of functions to be executed right after navigating to the url to be scraped.
Use this to manipulate the DOM before extracting any data, check if the page is available, or even to send custom data to the extractors to be consumed later.

Type: ({ fnName: string, fnParams: object } | string)[].

Optional: true.

Example: 

```jsx
  postNavigateFns: [
    // check for status code 400 to define the 404 page
    {
      fnName: 'checkNotFound',
      fnParams: {
        strategy: 'statusCode',
      },
    },
    // remove all the images for the container .product__description
    {
      fnName: 'customFunction',
      fnParams: {
        fnCode: async (_fnParams, page, extractorsDataObj) => {
          await page.evaluate(() => {
            return document.querySelectorAll('.product__description img').forEach(e => e.remove())
          })
        },
      },
    },
  ],
```

`postProcessFns`:

Example:

```jsx
postProcessFns: [
  {
     fnName: 'extractBulletsFromAdditionalSections',
     fnParams: {maxLength: 1000, filterRegexp: '[*]'}
  },
  'generateDescriptionFromMainDescription',
  'populateSizeAndColor',
  'deduplicateImages',
  'deduplicateVideos',
]
```

<h3 id="variants-strategy">Variants strategy</h3>
<h3 id="extractors">Extractors</h3>
