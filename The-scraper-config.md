# Scraper structure

The scraperConfig object exported by your config file consists of different configurations. 

We could separate those in 3 sections:


- [General configuration](#general-configuration)
- [Variants extractor Strategy](#variants-strategy)
- [Extractors](#extractors)

## General configuration

This are configs related to the whole scraper.

`sectionSelector`:  

Selector of context in which all the other extractors will be executed. You should add here the minimum selector that wraps all the other info that you will collect later. If the provider's page includes a comments section, or related products for example, you should avoid adding it. 

Type: String.

Optional: true.

Example:  

```ts
sectionSelector: ".product-container"
```
`navigationOptions`: 

Example:  

```ts
    navigationOptions: {
        timeout: 200000,
        waitUntil: 'networkidle2',
        userAgent:
          'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_0) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/84.0.4147.125 Safari/537.36 (compatible: Remo/0.1; +https://www.remotasks.com/en/info.txt)',
        clearExtraHeaders: true,
        disableWaitUntil: true,
    },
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

## Variants Extractor

Here is where we will define the strategy that is going to extract the provider's product variants to work on.
If we aren't working in a generic platform (like shopify, bigcommerce, wix, etc) we will need to create a new variant extractor strategy.
In this variant extractor we will develop the logic to extract each variant for the product and return the specific information of each one.

```ts
  variantsExtractor: {
    strategy: 'bigcommerce',
  },
```
After we have defined the strategy, we can start to define the extractor for each property of the Product class.

## Extractors

The extractors are objects or arrays of objects where we configure each of the properties of the Product class that we are going to extract.

### PropertiesExtractors structure:

```ts
  propertiesExtractors: {
    url: {...},
    id: {...},
    ...
  }
```

### Extractors structure:

All the extractors have the **extractorType** and the **extractorParams**.

### extractorType

The extractor type indicates the type of data to be hadled by our extractor example: 'additionalSections', 'array', 'boolean', 'breadcrumbs', 'bullets', 'images', 'text', etc.

### extractorParams

The extractor Params is an object where we are going to configure the strategy and the possible attributes that the strategy needs.

Examples:

```ts
  propertiesExtractors: {
    url: {
      extractorType: 'text',
      extractorParams: {
        strategy: 'pageData',
        path: 'url',
      },
    },
    id: {
      extractorType: 'text',
      extractorParams: {
        strategy: 'selectorTextContent',
        selector: '.js-item-id',
      },
    availability: {
      extractorType: 'boolean',
      extractorParams: {
        strategy: 'customData',
        path: 'data.availability',
      },
    },
  }
```