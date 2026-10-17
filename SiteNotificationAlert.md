How is the SiteNotificationAlert looking on all the pages?
It looks good. There is a problem with the 

| Page | Size | Behavior | Link | x |
| --- | --- | --- | --- | --- |
| Home | all sizes | good | https://deploy-preview-384--test-ftva.netlify.app/ | --- |
| Upcoming Events | all sizes | good | https://deploy-preview-384--test-ftva.netlify.app/events/ | --- |
| Calendar | all sizes | good | https://deploy-preview-384--test-ftva.netlify.app/events/?view=calendar | --- |
| Series | all sizes | good | https://deploy-preview-384--test-ftva.netlify.app/series/ | --- |
| Touring Series | all sizes | good | https://deploy-preview-384--test-ftva.netlify.app/touring-series/ | --- |
| Billy Wilder | desktop 1180-1300px | FlexibleMediaGalleryNewLightbox changes sizes | https://deploy-preview-384--test-ftva.netlify.app/billy-wilder-theater/ | one-column |
| Explore Collections | desktop 1180-1300px | ResponsiveImage changes sizes | https://deploy-preview-384--test-ftva.netlify.app/collections/ | one-column |
| Watch and Listen Online | tablet & desktop | SectionTeaserCards right gutter is off | https://deploy-preview-384--test-ftva.netlify.app/collections/watch-listen-online/ | one-column |
| Donating Materials | all sizes | good | http://localhost:3000/donating-materials/ | --- |
| Media Licensing | desktop 1180-1300px | FlexibleMediaGalleryNewLightbox changes sizes | http://localhost:3000/media-licensing/ | one-column |
| Media Loans | desktop 1180-1300px | ResponsiveImage changes sizes | http://localhost:3000/media-loans/ | one-column |
| About Preservation | desktop 1180-1300px | FlexibleMediaGalleryNewLightbox changes sizes | http://localhost:3000/about-preservation/ | one-column |
| UCLA Restorations | desktop 1180-1300px | ResponsiveImage changes sizes | http://localhost:3000/ucla-restorations/ | one-column |
| ARSC | desktop 1180-1300px | ResponsiveImage changes sizes | https://deploy-preview-384--test-ftva.netlify.app/archive-research-study-center/ | one-column |
| IMCS | desktop 1180-1300px | ResponsiveImage changes sizes | https://deploy-preview-384--test-ftva.netlify.app/instructional-media-collections-services/ | one-column |
| About the Archive | desktop 1180-1300px | ResponsiveImage changes sizes | http://localhost:3000/about-the-archive/ | one-column |
| Archive Blog | all sizes | good | https://deploy-preview-384--test-ftva.netlify.app/blog/ | --- |
| Make a Donation | all sizes | good | http://localhost:3000/donate/ | --- |

### one-column issue
1. /billy-wilder-theater/ - billy-wilder-theater.vue
1. /collections/ - collections/index.vue
1. /media-licensing/ - [...slug].vue (carousel)
1. /about-the-archive/ - [...slug].vue (carousel)
1. /about-preservation/ - [...slug].vue (carousel)
1. /ucla-restorations/ - [...slug].vue (image)
1. /media-loans/ - [...slug].vue (image)
1. /archive-research-study-center/ - ARSCIMCSSection.vue
1. /instructional-media-collections-services/ - ARSCIMCSSection.vue


---

### CollectionTypeSection.vue

1. /collections/television CollectionTypeSection.vue
1. /collections/motion-picture CollectionTypeSection.vue
1. /collections/watch-listen-online/ CollectionTypeSection.vue


