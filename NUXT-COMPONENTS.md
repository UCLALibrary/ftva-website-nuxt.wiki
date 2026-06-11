## Nuxt components

###  `components/ListOfItemsCollection.vue`

+ This component gets called in `pages/collections/la-rebellion/filmography`
The `main` tag and `tabindex="-1"` is added the **`pages/collections/la-rebellion/filmography`** page.   
NOT in the component

```
    <ListOfItemsCollection
      :page="page"
      :breadcrumbs="breadcrumbOverrides"
    />
```

+ It may also get called in `pages/collections/[slug].vue`
The `main` tag and `tabindex="-1"` is added the **`pages/collections/[slug].vue`** page.  
NOT in the component

```
      if (collectionpagetype === 'listOfItems') {
        return ListOfItemsCollection
      } else {
        return BasicCollection // default to basic
      }
```

###  `components/BasicCollection.vue`
+ This component may get called in `pages/collections/[slug].vue`
The `main` tag and `tabindex="-1"` is added the `pages/collections/[slug].vue` page.  
NOT in the component

```
      if (collectionpagetype === 'listOfItems') {
        return ListOfItemsCollection
      } else {
        return BasicCollection // default to basic
      }
```

---

### `components/CollectionTypeSection.vue` 

The `main` tag and `tabindex="-1"` is added in the component `components/CollectionTypeSection.vue` NOT on the page.  

+ This component gets called in and creates the pages:
    + `pages/collections/motion-picture/index.vue` https://cinema.ucla.edu/collections/motion-picture/
    + `pages/collections/television/index.vue` https://cinema.ucla.edu/collections/television/
    + `pages/collections/watch-listen-online/index.vue` https://cinema.ucla.edu/collections/watch-listen-online/

```
    <template>
      <CollectionTypeSection
        section-handle="ftvaListingTelevisionCollections"
        canonical-path="/collections/television"
        collection="television"
      />
    </template>
```

### `components/ARSCIMCSSection.vue`

The `main` tag and `tabindex="-1"` is added in the component `components/ARSCIMCSSection.vue` NOT on the page.  

+ This component gets called in and creates the page:
    + `pages/archive-research-study-center.vue` https://cinema.ucla.edu/archive-research-study-center/

```
    <template>
      <ARSCIMCSSection
        section-handle="ftvaArchiveResearchAndStudyCenter"
        canonical-path="/archive-research-study-center"
      />
    </template>
```

+ This component gets called in and creates the page:
    + `pages/instructional-media-collections-services.vue` https://cinema.ucla.edu/instructional-media-collections-services/

```
    <template>
      <ARSCIMCSSection
        section-handle="ftvaInstructionalMediaCollectionsAndServices"
        canonical-path="/instructional-media-collections-services"
      />
    </template>
```



