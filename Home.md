Generate a scraper using a config file and a variants extractor strategy, extend if needed.

# Crawler Provider Docs

This guide will walk you through the process of creating a scraper that collects always the same information for the different urls of a webpage and creates a normalized product for each. We call each site to be scraped a **provider**. Each product url could contain different variations of the product, for example it could contain the possibility to change the color or size. We call each of this a **variant** of the product.

_Our end goal is to create a product for each posible variants combination of a provider._

[Main concepts to read the docs](https://www.loom.com/share/64bdbe2a597e4277ac22d6c496d8cb11)

## Playlist with tutorials:

[Playlist](https://www.youtube.com/playlist?list=PLIzxD6uiZpzpy57yeIQLsRAgr8l1SNMCC)

Table of contents:

  * [Fundamentals](./Fundamentals)
  * [Guides](./Guides)
    * [Creating a new scraper](./Creating-a-new-scraper)
    * [The scraper config](./The-scraper-config)
    * [Running the scraper](./Running-the-scraper)
    * [Using the Chrome extension](./Chrome-extension)
    * [Debugging](./Debugging)
    * [Variant Extractor](./Variant-extractor-file)
  * [Examples](./Examples)
  * [Known Issues](#)
    * [Blocking HTTP Headers](#)
    * [The Puppeteer instance don't match local](./Puppeteer-instance-not-matching-local-browser)
    * [Mising images in the output](./Missing-images)
    * [additionalSection Must contain at least one section](./additionalSection-Must-contain-at-least-one-section)
  * [API Reference](./API)
    * [Product](./Product)
    * [postNavigateFns](./postNavigateFns)
    * [preProcessFn](./preProcessFn)
    * [postProcessFns](./postProcessFns)
    * [variantsExtractor](./variantsExtractor)
    * [propertiesExtractors](./propertiesExtractors)

Useful Links

  * [Flamingo QA guidelines doc](https://docs.google.com/document/d/1wdP2xk2BRFJVHxS8vd_K17q_ISYzYT75fWqelLdM7EI/edit?pli=1#heading=h.fao8s69bndub)
  * [P0 variant sites sheet](https://docs.google.com/spreadsheets/d/1q6FGSb3cWeH7q-cKsVE42KpJBu4ELzOulSLxKu6HK5o/edit?pli=1#gid=883542975)
  * [Shortcut space](https://app.shortcut.com/flamingo-team/stories/space/174638/extractor-dev)
  * [QA tool](https://qa-tool.crawler.scale.com/)
  * [Flamingo QA FAQs](https://docs.google.com/document/d/1_SuhA3ZyRRd2tRXF4xuaXvTmHiztszCoeGfFUfhVomw/edit#heading=h.wbe7fscuw57q)


First time? let's start with [the fundamentals](./Fundamentals).

Wanna take a look at the steps? There is this [guide for you](./Creating-a-new-scraper).

If you are looking for something specific [take a look at the API](./API "API").