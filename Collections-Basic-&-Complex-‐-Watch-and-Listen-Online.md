This PR: https://github.com/UCLALibrary/ftva-website-nuxt/pull/328	

+ modified:   gql/queries/FTVACollectionType.gql
+ modified:   pages/collections/la-rebellion/index.vue


APPS-3653 Watch and Listen Online - images not being pulled from  
collections with items like the Glodbergs https://test-craft.library.ucla.edu/admin/entries/ftvaCollection/3865653-the-goldbergs-on-the-radio  
or  
the Collection Story (FTVA) like LA Rebellion & In the Life (https://test-craft.library.ucla.edu/admin/entries/ftvaCollectionStory/3974103-la-rebellion)


Description
https://ftva.library.ucla.edu/collections/watch-listen-online/

images are not appearing for complex issues

There are two CollectionTypes
Basic - BasicCollection.vue
&
ListOfItems - ListOfItemsCollection.vue

BasicCollection.vue uses FTVACollectionDetail.gql

ListOfItemsCollection.vue doesn't have a GQL is uses Call the composable to use the indexing function


CollectionTypeSection.vue
updates spelling in a comment
canonicalPath: string // e.g. '/motion-picture' or '/television' or '/watch-listen-online'

FTVACollectionDetail.gql
added
#import "../gql/fragments/Image.gql"
    ftvaImage {
      ...Image
    }

FTVACollectionType.gql
added
#import "../gql/fragments/Image.gql"

    ftvaImage {
      ...Image
    }
    imageCarousel {
      ... on imageCarousel_imageCarousel_BlockType {
        image {
          ...Image
        }
      }
    }


	modified:   components/CollectionTypeSection.vue
	modified:   gql/queries/FTVACollectionDetail.gql
	modified:   gql/queries/FTVACollectionType.gql



----

There are 3 three FTVA Collection Type (ftvaCollectionType)
http://craftcms.ddev.site/admin/settings/fields/edit/910
watchAndListenOnline
television
motionPicture

---

There are 2 two FTVA Collection Layout Type (ftvaCollectionLayoutType)
Basic - (basic) BasicCollection.vue
&
ListOfItems (listOfItems) - ListOfItemsCollection.vue

BasicCollection.vue uses FTVACollectionDetail.gql

ListOfItemsCollection.vue doesn't have a GQL is uses Call the composable to use the indexing function


https://test-craft.library.ucla.edu/admin/entries/ftvaCollection/3369506-get-used-to-it

https://test-craft.library.ucla.edu/admin/entries/ftvaCollection/3866002-u-s-steel-hour


http://localhost:57657/collections/watch-listen-online/


http://localhost:50022/collections/motion-picture/

---


In the Life (in-the-life) and LA Rebellion (la-rebellion) are both ftvaCollectionListing (ftvaCollectionStory) 
In Craft they are under Entries Collection Story (FTVA)
+ https://test-craft.library.ucla.edu/admin/entries/ftvaCollectionStory/3990584-in-the-life
+ https://test-craft.library.ucla.edu/admin/entries/ftvaCollectionStory/3974103-la-rebellion

We added the spread operator (`...data.value.entry,`) to the indexer in `pages/collection/la-rebellion/index.vue` to get all of the data including the image which was not populating the <CollectionTypeSection>


```
// TODO This is creating an index of the content for ES search
if (data.value.entry && import.meta.prerender) {
  // Call the composable to use the indexing function
  const { indexContent } = useContentIndexer()
  const doc = {
    ...data.value.entry,
    title: data.value.entry.title,
    titleSort: normalizeTitleForAlphabeticalBrowseBy(data.value.entry.title),
    text: data.value.entry.summary,
    uri: route.path,
    sectionHandle: data.value.entry.sectionHandle,
    ftvaCollectionType: data.value.entry.ftvaCollectionType,
    groupName: 'Collections',
  }
```
