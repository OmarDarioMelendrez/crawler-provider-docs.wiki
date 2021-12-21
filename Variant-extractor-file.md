
Come to introduce you to how to generate a variant extractor.

### What variantExtractor has to do?

It's very important for each variant that we have in the page we have to return this piece of code.

This piece of code is where the product is created and there all the information is added.

```tsx
    const element = createElement()
    // Get all the properties using the scraperConfig
    await extractProperties(
      scraperConfig,
      page,
      {
        ...extractorsDataObj,
        customData: { ...extractorsDataObj?.customData, variant },
      },
      element,
    )
    // Return the product
    callback(element)
```

This is importante because here is where we create each instance of the product.

[Video Example](https://www.loom.com/share/a834c8e981df40e792a623faa3e44755)

### Detect and obtain the options available on the site

We must find a way to obtain the amount of variants that a site has for the product, these can be color, size, etc.

We must analyze the site to define how to get the information, we can get it from a JSON or directly we cant get it from the DOM.

In this case we see that we can get color name information from the alt attribute of an image.

[Video Example](https://www.loom.com/share/e67dd1e625374d8cbbf16310cecf67d4)

### Obtain information on each variant.

Sometimes we need to perform some kind of interactions with the DOM to get the correct information for each variant.

For this we must iterate throught each of the options, this can be done with the help of  FOR cycles to generate interactions between options.

Inside of these FOR cycles, we will be able to obtain the information that changes between each of the variants and perform interactions with the DOM.

In this case we have an Array that will store each of the objects with information of each variant.

[Video Example](https://www.loom.com/share/0ff16b6bc73449fca2d7b3ad549d1f65)

### Return each variant

To return correctly each of our variants in this example we interate over the array of generated variants and in each iteration:

1) We create an instance of the Product class.

2) We send the custom data to the scraperConfig and extract all the information for the product.

3) we execute a callback passing it our generated product

```tsx
    const element = createElement()

    // Get all the properties using the scraperConfig
    await extractProperties(
      scraperConfig,
      page,
      {
        ...extractorsDataObj,
        customData: { ...extractorsDataObj?.customData, variant },
      },
      element,
    )
    // Return the product
    callback(element)
```

Keep in mind that each scraper has its own particularity, but this is a simple way to create all the variants.