1. [ftva-subtitle-1](https://github.com/UCLALibrary/ftva-website-nuxt/wiki/FTVA%E2%80%90CAPITALIZATION#ftva-subtitle-1)
2. [ftva-emphasized-subtitle](https://github.com/UCLALibrary/ftva-website-nuxt/wiki/FTVA%E2%80%90CAPITALIZATION#ftva-emphasized-subtitle)
3. [ftva-button-link](https://github.com/UCLALibrary/ftva-website-nuxt/wiki/FTVA%E2%80%90CAPITALIZATION#ftva-button-link)
4. [ftva-caption](https://github.com/UCLALibrary/ftva-website-nuxt/wiki/FTVA%E2%80%90CAPITALIZATION#ftva-button-link)
5. [ongoing](https://github.com/UCLALibrary/ftva-website-nuxt/wiki/FTVA%E2%80%90CAPITALIZATION#5-ongoing)
6. [overline](https://github.com/UCLALibrary/ftva-website-nuxt/wiki/FTVA%E2%80%90CAPITALIZATION#overline)

---

### These are all the places in the FTVA site that have `text-transform: uppercase;` and where they are coming from in the components and the code.

## 1. ftva-subtitle-1

<details>
  <summary>Click here to expand</summary>

### Components

1. `BlockCardThreeColumn.vue`

```
        .day {
          @include ftva-subtitle-1;
          color: ftvatokens.$body-grey;
        }
        <time v-if="startDate"
        class="day"
        v-html="parsedFormatFullDay"
        />
```

2. `styles/default/_filters-dropdown.scss`

```
        // Filter Heading
        .filter-group {
          h3 {
            text-transform: uppercase;
            @include ftva-subtitle-1;
            color: ftvatokens.$heading-grey;
          }
        }
```

3. `styles/ftva/_block-screening-detail.scss`

```
        .ftva.block-screening-detail {
          .count {
            @include ftva-subtitle-1;
            text-transform: none;
            font-size: 18px;
            font-weight: 400;
            color: ftvatokens.$subtitle-grey;
          }
```

4. `styles/ftva/_block-staff-article-item.scss`

```
        .category {
            @include ftva-subtitle-1;
            font-size: 20px;
            line-height: 1;
            color: ftvatokens.$accent-blue;
            margin-bottom: unset
          }
```

5. `styles/ftva/_card-meta.scss`

```
        .linked-category {
          @include ftva-subtitle-1;
          color: ftvatokens.$subtitle-grey;
          margin: 0 0 12px;

          &:hover {
          color: ftvatokens.$accent-blue;
          }
        }
```

6. `styles/ftva/_footer-links.scss`

```
        .link-wrapper {
          .link-list {
            .link-list-label {
              @include ftva-subtitle-1;
              color: ftvatokens.$grey-blue;
              border-bottom: 1.5px ftvatokens.$accent-blue solid;
            }
```

7. `styles/ftva/_media-gallery.scss`

```
        .selected-image-title {
          @include ftva-subtitle-1;
          color: ftvatokens.$heading-grey;
          margin-bottom: 4px;
        }
```

8. `styles/ftva/_pull-quote.scss`

```
        .attribution {
          margin-left: 0px;
          @include ftva-subtitle-1;
          color: ftvatokens.$subtitle-grey;
        }
```

---

### FTVA-Site

1. `styles/series-listing-pages.scss`

```
        .empty-tab {
          background-color: var(--pale-blue);
          @include ftva-subtitle-1;
          text-transform: none;
          color: var(--subtitle-grey);
          padding: 100px 0;
          text-align: center;
        }
```

<img width="1118" height="302" alt="Screenshot 2026-08-12 at 10 21 30 AM" src="https://github.com/user-attachments/assets/cc46b297-ca6e-4c14-acf9-f2d1178eee37" />

2. `styles/slug-pages.scss`

```
        .block-info-header {
          @include ftva-subtitle-1;
          text-align: center;
          color: ftvaTokens.$heading-grey;
          border-bottom: 1px solid ftvaTokens.$grey-blue;
          padding: 8px 0;
        }
```

3. `pages/collections/[slug].vue`

```
        :deep(.linked-category) {
          @include ftva-subtitle-1;
        }
```

4. `pages/events/index.vue`

```
        .empty-tab {
          @include ftva-subtitle-1;
          color: var(--subtitle-grey);
          padding: 100px 0;
          text-align: center;
        }
```

5. `pages/series/[slug.vue]`

```
        .empty-tab {
          @include ftva-subtitle-1;
          color: var(--subtitle-grey);
          padding: 100px 0;
          text-align: center;
        }
```

---

</details>

## 2. `ftva-emphasized-subtitle`

<details>
  <summary>Click here to expand</summary>

### Components

1. `BlockCardThreeColumn.vue`

```
        @include ftva-emphasized-subtitle;
        color: ftvatokens.$accent-blue;
        letter-spacing: .04px;
        padding-top: 15px;
        padding-bottom: 10px;

        .start-date {
          display: none;
        }

    .time-tags {
      text-transform: uppercase;
      @include ftva-emphasized-subtitle;
      color: ftvatokens.$accent-blue;
    }
```

2. `styles/default/_definition-list.scss`

```
        dt {
          @include ftva-emphasized-subtitle;
          font-size: 20px;
          color: ftvatokens.$subtitle-grey;
          border-bottom: 1.5px solid ftvatokens.$subtitle-grey;
        }
```

3. `styles/ftva/_block-card-with-image.scss`

```
      :deep(.date-time) {
        position: absolute;
        bottom: var(--space-s);
        display: flex;
        flex-direction: row;
        
        @include ftva-emphasized-subtitle;
        color: ftvatokens.$accent-blue;
        letter-spacing: .04px;
```

4. `styles/default/_block-card-with-image.scss`

```
  /* TODO Remove .date css rules for ftva as we are using ftva-date class where this component is used on the different templates*/
  .date {
    position: absolute;
    bottom: var(--space-s);
    display: flex;
    flex-direction: row;

    @include ftva-emphasized-subtitle;
    color: ftvatokens.$accent-blue;
    letter-spacing: .04px;

    height: 70px;
    overflow: hidden;
  }

  .ftva-date {
    @include ftva-emphasized-subtitle;
    color: ftvatokens.$accent-blue;
    line-height: 1;
    letter-spacing: .04px;
    margin-top: auto;
  }

    .date {
      position: absolute;
      bottom: var(--space-s);
      display: flex;
      flex-direction: row;
      height: 40px;

      @include ftva-emphasized-subtitle;
      color: ftvatokens.$accent-blue;
      letter-spacing: .04px;
      overflow: hidden;
    }
```

5. `styles/ftva/_card-meta.scss`

```
  .parsed-start-time {
    @include ftva-emphasized-subtitle;
    color: ftvatokens.$accent-blue;
  }
```

6. `styles/ftva/_flexible-block-card-mwith-image.scss`

```
    .byline-group {
      @include ftva-emphasized-subtitle;
      color: ftvatokens.$accent-blue;
      letter-spacing: .04px;
    }
```

7. `styles/ftva/_flexible-info.scss`

```
  :deep(.icon-with-link .text),
    .info-address .rich-text {
        @include ftva-emphasized-subtitle;
  }
```

### FTVA-Site

1. `billy-wilder-theater.vue`

<img width="974" height="453" alt="Screenshot 2026-08-12 at 9 57 05 AM" src="https://github.com/user-attachments/assets/e277425b-b8a6-4090-9340-bfc013377f24" />

```
  .section-subtitle {
    @include ftva-emphasized-subtitle;
    font-size: 28px;
    font-weight: 600;
    margin-bottom: 8px;
  }

  .map-address {
    @include ftva-emphasized-subtitle;
    color: ftvaTokens.$accent-blue;
  }
```

2. `pages/index.vue`

```
      .card-meta .byline-group .schedule-item.date-created {
        @include ftva-emphasized-subtitle;
        color: ftvaTokens.$accent-blue;
        margin-bottom: 0px;

        /*.start-date {
          margin-right: 26px;
        }*/
      }
```

</details>

---

## 3. `ftva-button-link`

<details>
  <summary>Click here to expand</summary>

### Components

1. `styles/ftva/_block-event-detail.scss`

```
.ftva.block-event-detail {
    @include ftva-button-link;
    color: ftvatokens.$medium-grey;
```

2. `styles/ftva/_block-media-with-text.scss`

```
  .text-link {
    @include ftva-button-link;
    line-height: 1.5;
    color: ftvatokens.$medium-grey;
    text-decoration: underline;
```

3. `styles/ftva/_card-meta.scss`

```
.ftva.card-meta {
  .category {
    @include ftva-button-link;
    color: ftvatokens.$accent-blue;
    margin: 0 0 12px;
  }
```

4. `styles/ftva/_media-badge.scss`

```
  .badge-content {
    justify-content: flex-end;
    padding-right: 24px;
    -webkit-clip-path: unset;
            clip-path: unset;
    @include ftva-button-link;
```

5. `styles/ftva/_section-wrapper.scss`

```
    // default link styles for FTVA
    .section-link {
        top: 11px;
        @include ftva-button-link;
        color: ftvatokens.$medium-grey;

        text-decoration: underline;
        text-decoration-thickness: 3px;
        -webkit-text-decoration-color: ftvatokens.$grey-blue;
        text-decoration-color: ftvatokens.$grey-blue;
        text-underline-offset: 4px;
```

### FTVA-Site

1. `pages/search.vue`

```
    :deep(.ftva.nav-search) {
      background-color: var(--pale-blue);
      padding-bottom: 36px;

      .bottom-row {
        @include ftva-breadcrumb-inactive;
        color: ftvaTokens.$medium-grey;

        .bottom-link {
          @include ftva-button-link;
          color: ftvaTokens.$accent-blue;
        }
```

</details>

---

## 4. `ftva-caption`

<details>
  <summary>Click here to expand</summary>

### Components

1. `src/lib-components/ImageSlider.vue`

```
.caption {
  @include ftva-caption;
  padding-top: 15px;
  width: 100%;
  text-align: center;
  color: ftvatokens.$medium-grey;
}
```

</details>

---

---

## 5. `ongoing`

<details>
  <summary>Click here to expand</summary>

### Components

1. `pages/index.vue`
1. `pages/search.vue`
1. `pages/series/[slug].vue`
1. `pages/series/index.vue`
1. `pages/touring-series/index.vue`

</details>

---

## 6. `overline`

<details>
  <summary>Click here to expand</summary>

### Components

1. `BlockCampusMap.vue`
1. `BlockCardWithIllustration.vue`
1. `BlockEvent.vue`
1. `BlockGenericList.vue`
1. `ButtonHide.vue`
1. `ButtonMore.vue`
1. `ButtonShow.vue`
1. `FooterSponsor.vue`
1. `SearchResults.vue`
1. `styles/default/_banner-featured.scss`
1. `styles/default/_block-simple-card.scss`
1. `styles/default/_staff-article-item.scss`
1. `styles/default/_card-meta.scss`
1. `styles/default/_page-anchor.scss`
1. `styles/dlc/_banner-featured.scss`


</details>

---
---

## These are all the site improve tagged capitalization issues

### https://cinema.ucla.edu/billy-wilder-theater/

#### `ftva-emphasized-subtitle`


<img width="974" height="453" alt="Screenshot 2026-08-12 at 9 57 05 AM" src="https://github.com/user-attachments/assets/e277425b-b8a6-4090-9340-bfc013377f24" />

---


### https://cinema.ucla.edu/instructional-media-collections-services/

#### Flexible Info FTVA Contact Info Block


<img width="743" height="414" alt="Screenshot 2026-08-12 at 10 02 37 AM" src="https://github.com/user-attachments/assets/9ee64462-9d38-4c5f-bbe6-245138fcc456" />

<img width="1105" height="725" alt="Screenshot 2026-08-12 at 10 05 34 AM" src="https://github.com/user-attachments/assets/d5782963-6d9f-400a-a56a-2e5bf25c5ef3" />

---

### https://cinema.ucla.edu/events/

Data Loading in Progress

<img width="924" height="277" alt="Screenshot 2026-08-12 at 10 15 07 AM" src="https://github.com/user-attachments/assets/68ce2d32-c4a4-4d05-b892-fdfd2e8de248" />


---





