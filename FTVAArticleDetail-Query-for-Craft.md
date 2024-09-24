# Query to view FTVAArticleDetail.gql in Craft

In the Query variables section add this (or the slug you want to view):
`{"slug": "test-coronae-borealis-nova"}`

If you don't need the Flexible Page Blocks just delete or comment out the ...AllFtvaFpb and delete all the fragments except for Image.

## This is the full query with all the Flexible Page Blocks

You can copy everything below into craft and get the query:

```
query FTVAArticleDetail($slug: [String!]) {
  ftvaArticle: entry(section: "ftvaArticle", slug: $slug)  {
    title
    imageCarousel {
      ... on imageCarousel_imageCarousel_BlockType {
        image {
          ...Image
        }
        creditText
      }
    }
    articleCategories {
      title
    }
    contributors {
      ... on contributors_externalContributor_BlockType {
        byline
        contributor
      }
      externalContributor {
        id
        byline
        contributor
      }
    }
    aboutTheAuthor
     ...AllFtvaFpb
    }
  }

    fragment AllFtvaFpb on ElementInterface {
    blocks:allFtvaFpb {
      typeHandle
      ... on allFtvaFpb_callToAction_BlockType {
        ... BlockCallToActionFragment
      }
      ... on allFtvaFpb_contactInfo_BlockType {
        ... BlockContactInfoFragment
      }
      ... on allFtvaFpb_form_BlockType {
        ... BlockFormFragment
      }
      ... on allFtvaFpb_horizontalDivider_BlockType {
        ... BlockHorizontalDividerFragment
      }
      ... on allFtvaFpb_impactNumberCards_BlockType {
        ... BlockImpactNumberCardsFragment
      }
      ... on allFtvaFpb_mediaGallery_BlockType {
        ... BlockMediaGalleryFragment
      }
      ... on allFtvaFpb_mediaWithText_BlockType {
        ... BlockMediaWithTextFragment
      }
      ... on allFtvaFpb_pullQuote_BlockType {
        ... BlockPullQuoteFragment
      }
      ... on allFtvaFpb_richText_BlockType {
        ... BlockRichTextFragment
      }
      ... on allFtvaFpb_simpleCards_BlockType {
        ... BlockSimpleCardsFragment
      }
      ... on allFtvaFpb_textColumns_BlockType {
        ... BlockTextColumnsFragment
      }
    }
  }
  
fragment Image on AssetInterface {
  id
  src: url(transform: "fullscreen")
  height(transform: "fullscreen")
  width(transform: "fullscreen")
  srcset(sizes: ["375", "960", "1280", "1920", "2560"])
  alt: altText
  focalPoint
}

fragment MediaAsset on AssetInterface {
  dataId: id
  src: url(transform: "fullscreen")
  srcset(sizes: ["375", "960", "1280", "1920", "2560"])
  height(transform: "fullscreen")
  width(transform: "fullscreen")
  title
  focalPoint
  kind
  type: mimeType
  alt: altText
}

fragment BlockCallToActionFragment on ElementInterface {
    id
    typeHandle
    callToAction {
        ... on callToAction_callToAction_BlockType {
            id
            titleCta
            summary
            icon
            buttonText
            buttonUrl: buttonLink
            backgroundColor
        }
    }
}

fragment BlockContactInfoFragment on ElementInterface {
    id
    typeHandle
    contactInfo {
        ... on contactInfo_contactInfo_BlockType {
            id
        }
    }
}

fragment BlockFormFragment on ElementInterface {
    id
    form
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
}

fragment BlockHorizontalDividerFragment on ElementInterface {
    id
    typeHandle
    horizontalDivider
}

fragment BlockImpactNumberCardsFragment on ElementInterface {
    id
    typehandle
    sectionSummary: summary
    sectionTitle: titleGeneral
    impactNumberCards {
        ... on impactNumberCards_impactNumberCard_BlockType {
            id
            title: titleGeneral
            text: description
            impactNumber
        }
    }
    ... on impactReportFpb_impactNumberCards_BlockType {
        id
        typehandle
        sectionSummary: summary
        sectionTitle: titleGeneral
        impactNumberCards {
            ... on impactNumberCards_impactNumberCard_BlockType {
                id
                title: titleGeneral
                text: description
                impactNumber
            }
        }
    }
}

fragment BlockMediaGalleryFragment on ElementInterface {
    dataId: id
    sectionTitle: titleGeneral
    sectionSummary: summary
    mediaGalleryStyle
    mediaGallery {
        dataId: id
        captionTitle: captionHeading
        captionText: caption
        altText
        sortOrder
        ... on mediaGallery_image_BlockType {
            item: imageFile {
                ...MediaAsset
            }
        }
        ... on mediaGallery_audio_BlockType {
            item: audioFile {
                ...MediaAsset
            }
            embedCode: audioEmbedCode
            coverImage {
              ...MediaAsset
            }
        }
        ... on mediaGallery_video_BlockType {
            item: videoFile {
                ...MediaAsset
            }
            embedCode: embedCode
            coverImage {
              ...MediaAsset
            }
        }
    }
}

fragment BlockMediaWithTextFragment on ElementInterface {
    dataId : id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    mediaWithText {
        ... on mediaWithText_mediaEmbed_BlockType {
            titleLink: titleEmbed
            description
            coverImage {
                ...MediaAsset
            }
            buttonText
            buttonUrl
            embedCode
            typeMedia
        }
        ... on mediaWithText_mediaUpload_BlockType {
            titleUpload
            description
            buttonText
            buttonUrl
            coverImage {
                ...MediaAsset
            }
            item: upload {
                ...MediaAsset
            }
            typeMedia
        }
    }
}

fragment BlockPullQuoteFragment on ElementInterface {
    id
    typeHandle
    pullQuote {
        ... on pullQuote_pullQuote_BlockType {
            text
            attribution
        }
    }
}

fragment BlockRichTextFragment on ElementInterface {
    richText
    typeHandle
    sectionTitle: titleGeneral
}

fragment BlockSimpleCardsFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    cards: simpleCards {
        ... on simpleCards_internalServiceOrResource_BlockType {
            id
            typeHandle
            contentLink {
                id
                uri
                slug
                title
                summary
                externalResourceUrl
            }
        }
        ... on simpleCards_externalServiceOrResource_BlockType {
            id
            typeHandle
            title: titleGeneral
            summary
            externalLink
        }
    }
}

fragment BlockTextColumnsFragment on ElementInterface {
    id
    typeHandle
    sectionTitle: titleGeneral
    sectionSummary: summary
    textColumns {
      titleHeading
      mainText
    }
}
```