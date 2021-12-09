This error can ocurr for several reasons.

## Problem
The scraper throw the error "additionalSection Must contain at least one section".

### Possible solution 1:
Sometimes the selector that we use to get the main descriptions changes in some products.
Then in these cases the selector fails and we need to handle this possibility so that it does not throw error.

For this we add the **validation : { mandatory: false }** key to our extractor.
```js
      {
        extractorType: 'additionalSections',
        extractorParams: {
          strategy: 'customData',
          header: 'Description',
          contentPath: 'variantData.description',
          descriptionPlacement: DESCRIPTION_PLACEMENT.MAIN,
        },
		validation: { mandatory: false },
      },
```

### Possible solution 2:
Combined with the previous solution we need to add an extra strategy to match with the selector of the (n) possible descriptions.

For this we add the **validation : { mandatory: false }** key to our extractor.
```js
	// first possible description
      {
        extractorType: 'additionalSections',
        extractorParams: {
          ... 
        },
		validation: { mandatory: false },
      },
	// second possible description
      {
        extractorType: 'additionalSections',
        extractorParams: {
          ... 
        },
		validation: { mandatory: false },
      },
```
