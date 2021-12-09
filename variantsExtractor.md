Strategy used for extracting variants. Each strategy works specifically for a provider. Some data could be passed down to the [`propertiesExtractors`](./propertiesExtractors) and be used in the `extractorParams` as `strategy: 'customData'`.

## How it works
The variantsExtractor will be executed before running the `propertiesExtractors` and will search for the variants of the product. It will loop for any variants combination creating a new product for each iteration and sending back in a callback `customData` extracted. For example it could search for colors and sizes, make the combinations of those, loop them and in every loop also look for the `availability`. Then create a new [`Product`](./Product) and send to the propertiesExtractors the `color`, `size` and `availability`. The remaining fields will be taken from the propertiesExtractors.

> 💡 It's highly recommended to check if the scraper you're making is on the list, if so you should use it's strategy. If it's not on the list and you need to create a variantExtractor please add your extractor to this docs.

Type: [`default`](#default)  | [`abersonexhibits`](#abersonexhibits)  | [`abersonexhibits`](#abersonexhibits)  | [`adoreme`](#adoreme)  | [`alliancetattoosupply`](#alliancetattoosupply)  | [`bigcommerce`](#bigcommerce)  | [`bigcommerce_drsturm`](#bigcommerce_drsturm)  | [`bigcommerce_pridesocks`](#bigcommerce_pridesocks)  | [`bigcommerce_v2`](#bigcommerce_v2)  | [`buildingblock`](#buildingblock)  | [`cashaam`](#cashaam)  | [`chalkcouture`](#chalkcouture)  | [`colehaan`](#colehaan)  | [`cookieskids`](#cookieskids)  | [`cremedelamer`](#cremedelamer)  | [`enews`](#enews)  | [`everythingbutwater`](#everythingbutwater)  | [`hudabeauty`](#hudabeauty)  | [`ibmWebsphereCommerce`](#ibmWebsphereCommerce)  | [`ibmWebsphereCommerce`](#ibmWebsphereCommerce)  | [`kidizen`](#kidizen)  | [`kidizen`](#kidizen)  | [`kobo`](#kobo)  | [`LivingSpaces`](#LivingSpaces)  | [`margauxny`](#margauxny)  | [`merchbar`](#merchbar)  | [`michaelkors`](#michaelkors)  | [`mobstub`](#mobstub)  | [`mylashbag`](#mylashbag)  | [`mylashbag`](#mylashbag)  | [`nike`](#nike)  | [`novica`](#novica)  | [`oliversapparel`](#oliversapparel)  | [`opensky`](#opensky)  | [`persol`](#persol)  | [`rvca`](#rvca)  | [`shopakira`](#shopakira)  | [`shopify`](#shopify)  | [`shopifyWithoutVariantId`](#shopifyWithoutVariantId)  | [`shopifyWithoutVariantId`](#shopifyWithoutVariantId)  | [`shopmoment`](#shopmoment)  | [`shoptier`](#shoptier)  | [`simonsecretsauce`](#simonsecretsauce)  | [`snapsupplements`](#snapsupplements)  | [`squareSpace`](#squareSpace)  | [`teespring`](#teespring)  | [`thehorsemafia`](#thehorsemafia)  | [`twobirch`](#twobirch)  | [`ufcstore`](#ufcstore)  | [`urbanoutfitters`](#urbanoutfitters)  | [`ustadium`](#ustadium)  | [`vminnovations`](#vminnovations)  | [`wanderbeauty`](#wanderbeauty)  | [`wix`](#wix)  | [`wordpressSellvia`](#wordpressSellvia)  | [`xkglow`](#xkglow)  | [`zarahome`](#zarahome).

Use:

Inside your [`scraperConfig`](./scraperConfig) place selected strategy:
```js
variantsExtractor: {
  strategy: 'default'
}
```

### default
Use the default strategy when:
* The provider site doesn't have any variants: 
  
  Sites of products that don't have options like colors or sizes.
  Example: [cut](https://buy.cut.com/collections/games/products/truth-or-drink-sin-expansion).

* The variants change the url:

  If every time you select a variant, for example a color, the url changes you can use this strategy. That's because it will generate a different product for each url. So if the product have 3 different colors, it will scrape 3 different urls later.
  Example: [alphaindustries](https://www.alphaindustries.com/collections/men-best-sellers/products/mjm21000c1-ma-1-bomber-jacket-heritage-m?variant=32275791118391).

## My provider is not listed here
If your provider is not listed and you don't meet the conditions to use the `default` strategy, you should create your own variantsExtractor. [There is a guide](./Creating-a-variants-extractor) to help you in the process.