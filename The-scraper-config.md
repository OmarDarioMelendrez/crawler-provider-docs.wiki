<h2 id="scraper-structure">Scraper structure</h2>

The scraperConfig object exported by your config file consists of different configurations. 

We could separate those in 3 sections:


- [General configuration](#general-configuration)
- [Variants extractor Strategy](#variants-strategy)
- [Extractors](#extractors)

<h3 id="general-configuration"> General configuration </h3>

This are configs related to the whole scraper.

`sectionSelector`:  

Selector of context in which all the other extractors will be executed. You should add here the minimum selector that wraps all the other info that you will collect later. If the provider's page includes a comments section, or related products for example, you should avoid adding it. 

Type: String.

Optional: true.

Example:  

```ts
sectionSelector: ".product-container"
```

`postNavigateFns`:

Array of functions to be executed right after navigating to the url to be scraped.
Use this to manipulate the DOM before extracting any data, check if the page is available, or even to send custom data to the extractors to be consumed later.

Type: ({ fnName: string, fnParams: object } | string)[].

Optional: true.

Example: 

```ts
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

Array of functions to be executed right after all the extractors extract the information from the Url.
We can't use custom functions, but we have a set of functions of which some can be configured with extra options.

Example:

```ts
  postProcessFns: [
    'generateDescriptionFromMainDescription', // generate the plain text description from the main description outerHTML
    'extractImagesFromAdditionalSections', // extact images from the descriptions
    'extractVideosFromAdditionalSections', // extact videos from the descriptions
    '    {
      fnName: 'populateSizeAndColor',
      fnParams: { sizeKeys: ['Size', 'size', 'SIZE'], colorKeys: ['color', 'Color', 'Colour'] },
    }, // populate color and size from the options
    {
      fnName: 'extractBulletsFromAdditionalSections',
      fnParams: {
        maxLength: 1000,
      },
    }, // extract bullets from the descriptions
    {
      fnName: 'extractKeyValuePairsFromAdditionalSections',
      fnParams: {
        filterKeys: ['https'],
        maxLength: 1000,
      },
    }, // extract key value pairs from the descriptions
    'normalizeProduct', // remove duplacated images and videos etc..
  ],
```

<h3 id="variants-strategy">Variants Extractor</h3>

This is where we will define the strategy which we are going to extract our variables from the provider to be worked on.
If we aren't working in a generic platform like (shopify,bigcommerce,wix...) we will need to create a new variant extractor strategy.
In this variant extractor we will develop the logic to extract each variant for the product and returns the specific information for each variant.

```ts
  variantsExtractor: {
    strategy: 'bigcommerce',
  },
```
After we define the strategy, we are available to define the extractor for each attribute from the Product class.

<h3 id="extractors">Extractors</h3>
