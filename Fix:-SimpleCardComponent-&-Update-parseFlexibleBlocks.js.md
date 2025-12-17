# Fix: SimpleCardComponent & Update parseFlexibleBlocks.js
(Fixing Uri overwriting)

### [lib-components/Flexible/SimpleCards.vue](https://github.com/UCLALibrary/ucla-library-website-components/blob/main/packages/vue-component-library/src/lib-components/Flexible/SimpleCards.vue)
```
<script setup lang="ts">
import { computed } from 'vue'
import type { PropType } from 'vue'
import _get from 'lodash/get'

// COMPONENTS
import SimpleCards from '@/lib-components/SimpleCards.vue'

// COMPOSABLES
import { useTheme } from '@/composables/useTheme'

// TYPES
import type { FlexibleSimpleCards } from '@/types/flexible_types'

type SimpleCardItem = {
  title: string
  text?: string
  to?: string
}

const props = defineProps<{
  block: FlexibleSimpleCards
}>()

const parsedContent = computed<SimpleCardItem[]>(() => {
  if (!Array.isArray(props.block?.cards)) return []

  return props.block.cards.map((card) => {
    const content = card.contentLink?.[0]

    // -------------------------
    // INTERNAL CARDS
    // -------------------------
    if (
      (card.typeHandle === 'internalResource'
        || card.typeHandle === 'internalServiceOrResource')
      && content
    ) {
      return {
        title: _get(content, 'title', ''),
        text: _get(content, 'summary', ''),
        // ✅ ALWAYS use frontend-safe uri
        to: content.externalResourceUrl || card.uri || undefined,
      }
    }

    // -------------------------
    // EXTERNAL CARDS
    // -------------------------
    if (
      card.typeHandle === 'externalResource'
      || card.typeHandle === 'externalServiceOrResource'
    ) {
      return {
        title: card.title ?? '',
        text: card.summary ?? '',
        to: card.externalLink ?? undefined,
      }
    }

    // -------------------------
    // FALLBACK (defensive)
    // -------------------------
    return {
      title: card.title ?? '',
      text: card.summary ?? '',
      to: card.uri ?? undefined,
    }
  })
})

const theme = useTheme()

const classes = computed(() => [
  'flexible-simple-cards',
  theme?.value || '',
])
</script>

<template>
  <div :class="classes">
    <SimpleCards
      :section-title="block.sectionTitle"
      :section-summary="block.sectionSummary"
      :items="parsedContent"
    />
  </div>
</template>
```

### [ftva-website-nuxt](https://github.com/UCLALibrary/ftva-website-nuxt/blob/main/utils/parseFlexibleBlocks.js)

```
function parseSimpleCard(block) {
  if (!block.cards || block.cards.length === 0) return null

  const simpleCards = block.cards.map((card) => {
    // External Resource
    if (card.typeHandle === 'externalServiceOrResource' && card.titleGeneral) {
      card = { ...card, title: card.titleGeneral }
    }

    // Internal Resource
    if (card.typeHandle === 'internalServiceOrResource') {
      const content = card.contentLink?.[0]

      // Normalize title override
      if (content?.titleGeneral) {
        card = {
          ...card,
          contentLink: [{ ...content, title: content.titleGeneral }],
        }
      }

      // ✅ ONLY normalize the field the frontend should use
      if (card.uri) {
        card = {
          ...card,
          uri: card.uri.replace(/^\/?ftva\//i, '/'),
        }
      }
    }

    return card
  })

  return { ...block, cards: simpleCards }
}
```

### Vitest unit test (FlexibleSimpleCards.spec.ts)
```
import { describe, it, expect } from 'vitest'
import { mount } from '@vue/test-utils'
import FlexibleSimpleCards from '@/components/FlexibleSimpleCards.vue'

describe('FlexibleSimpleCards', () => {
  it('uses card.uri for internal links and strips ftva prefix', () => {
    const wrapper = mount(FlexibleSimpleCards, {
      props: {
        block: {
          sectionTitle: 'Test Section',
          sectionSummary: null,
          cards: [
            {
              id: '1',
              typeHandle: 'internalServiceOrResource',
              uri: '/imcs-faq', // ✅ frontend-safe
              contentLink: [
                {
                  title: 'IMCS FAQ',
                  summary: 'Help content',
                  uri: 'ftva/imcs-faq', // ❌ Craft-internal
                },
              ],
            },
          ],
        },
      },
    })

    const items = wrapper.findComponent({ name: 'SimpleCards' }).props('items')

    expect(items).toHaveLength(1)

    expect(items[0]).toEqual({
      title: 'IMCS FAQ',
      text: 'Help content',
      to: '/imcs-faq', // ✅ MUST NOT contain /ftva
    })

    // Guard against regression
    expect(items[0].to).not.toContain('ftva')
  })

  it('uses externalResourceUrl when present', () => {
    const wrapper = mount(FlexibleSimpleCards, {
      props: {
        block: {
          sectionTitle: 'External Section',
          sectionSummary: null,
          cards: [
            {
              id: '2',
              typeHandle: 'internalServiceOrResource',
              uri: '/should-not-be-used',
              contentLink: [
                {
                  title: 'External Link',
                  summary: 'Goes off site',
                  uri: 'ftva/something',
                  externalResourceUrl: 'https://example.com',
                },
              ],
            },
          ],
        },
      },
    })

    const items = wrapper.findComponent({ name: 'SimpleCards' }).props('items')

    expect(items[0].to).toBe('https://example.com')
  })

  it('handles external cards correctly', () => {
    const wrapper = mount(FlexibleSimpleCards, {
      props: {
        block: {
          sectionTitle: 'External Cards',
          sectionSummary: null,
          cards: [
            {
              id: '3',
              typeHandle: 'externalServiceOrResource',
              title: 'External Resource',
              summary: 'Outside site',
              externalLink: 'https://library.ucla.edu',
            },
          ],
        },
      },
    })

    const items = wrapper.findComponent({ name: 'SimpleCards' }).props('items')

    expect(items[0]).toEqual({
      title: 'External Resource',
      text: 'Outside site',
      to: 'https://library.ucla.edu',
    })
  })

    it('falls back to slug when uri is null', () => {
      const block = {
        cards: [
          {
            typeHandle: 'internalServiceOrResource',
            contentLink: [
              {
                uri: null,
                slug: 'ftva-plan-your-visit',
                title: 'Billy Wilder Theater',
              },
            ],
          },
        ],
      }
    }
  
    const result = parseSimpleCard(block)

    expect(result.cards[0].uri).toBe('/ftva-plan-your-visit')
  })
})

```