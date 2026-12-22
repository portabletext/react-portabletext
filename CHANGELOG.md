# @portabletext/react

## 8.0.3

### Patch Changes

- [#376](https://github.com/portabletext/react-portabletext/pull/376) [`3ba5c28`](https://github.com/portabletext/react-portabletext/commit/3ba5c286a0055a62ac1c0ab2f60d64bbfaf4a422) Thanks [@stipsan](https://github.com/stipsan)! - The `react-server` build is now compiled with React Compiler's SSR output mode. Server Components render the same HTML as before, and the build for client components and SSR is unchanged.

## 8.0.2

### Patch Changes

- [#366](https://github.com/portabletext/react-portabletext/pull/366) [`9fc401e`](https://github.com/portabletext/react-portabletext/commit/9fc401e4c86a99194cb63f748331d94c653a03ef) Thanks [@stipsan](https://github.com/stipsan)! - Render faster, on the first render and when `value` changes

  - Styled list items (a list item with a `style` other than `normal`) are rendered once instead of twice. Deeply nested styled lists used to double their work at every level. Missing components inside them are now reported once instead of twice.
  - Blocks made only of unmarked text skip building a marks tree.
  - In client components, blocks that are the same object at the same position as in the previous render are not rendered again. This is the same assumption React makes for props: change a block by passing a new object, not by mutating it in place. Blocks with missing components still render, and report them, on every render. Passing a new `components` object or `onMissingComponent` function on every render still re-renders every block.

- [#363](https://github.com/portabletext/react-portabletext/pull/363) [`48eb5d8`](https://github.com/portabletext/react-portabletext/commit/48eb5d8cf80b6f3148f41f663a49e14f9c355d0f) Thanks [@christianhg](https://github.com/christianhg)! - fix: list `react` in the npm keywords of @portabletext/react

  npm search and keyword filters now find it under `react`.

- [#364](https://github.com/portabletext/react-portabletext/pull/364) [`f32dff7`](https://github.com/portabletext/react-portabletext/commit/f32dff78c2fc19c4c9eac0771404e5e5dc490f7c) Thanks [@stipsan](https://github.com/stipsan)! - The default `link` mark now only renders an `<a>` for safe hrefs (`http`, `https`, `mailto`, `tel`, `#`, `/` and relative URLs). Links with any other protocol, such as `javascript:`, `data:` or `vbscript:`, render their children as plain text. The `uriLooksSafe` check comes from `@portabletext/toolkit` 6.1.0.

## 8.0.1

### Patch Changes

- [#344](https://github.com/portabletext/react-portabletext/pull/344) [`0befdc1`](https://github.com/portabletext/react-portabletext/commit/0befdc151f747a383440cd56d0076d0f17ca6f84) Thanks [@stipsan](https://github.com/stipsan)! - React Compiler now runs on [oxc](https://oxc.rs) instead of babel. Same output, no changes needed.

## 8.0.0

### Major Changes

- [`dec0351`](https://github.com/portabletext/react-portabletext/commit/dec035175a7f3e9314f64d90cf576ed2e6d4fed5) Thanks [@rexxars](https://github.com/rexxars)! - Node.js 22.12 or later is now required

  The previous range also allowed Node.js 20.19 and later. Node.js 20 reached end of life in April 2026, so it is no longer supported here.

  If you build or server-render on Node.js 20, upgrade to 22.12 or later before taking this version. Installing on an older release will fail the `engines` check. Nothing changes for browsers or for bundled output.

- [`dec0351`](https://github.com/portabletext/react-portabletext/commit/dec035175a7f3e9314f64d90cf576ed2e6d4fed5) Thanks [@rexxars](https://github.com/rexxars)! - Lists now nest as deeply as their `level` says they do

  #### When you will see a difference

  Only when your content has a list item that starts deeper than level 1, or that jumps more than one level at a time, such as going straight from level 1 to level 3. Lists that start at level 1 and change one level at a time render exactly as before.

  Portable Text stores list nesting as a flat `level` number on each block, and an editor lets an author produce both of those shapes. Previously the rendered nesting could be shallower than `level` said, and an item returning to a shallower level could start a new list instead of continuing the one it belonged to, which restarts the numbering of an `<ol>`.

  #### What changes

  Two list items, the first at level 3 and the second at level 1, used to render as two unrelated lists:

  ```html
  <ul>
    <li>Level 3</li>
  </ul>
  <ul>
    <li>Level 1</li>
  </ul>
  ```

  They now render as one list, three levels deep, with the second item as a sibling at the top:

  ```html
  <ul>
    <li>
      <ul>
        <li>
          <ul>
            <li>Level 3</li>
          </ul>
        </li>
      </ul>
    </li>
    <li>Level 1</li>
  </ul>
  ```

  The levels nobody authored have to be filled with something, and HTML can only put a list inside a list item, so they become empty list items. A browser draws a bullet or a number for each of them.

  #### What you may need to do

  Snapshot tests covering lists that start deep or skip levels will need updating.

  If the empty markers are visible somewhere you do not want them, the durable fix is the content itself, since a list skipping from level 1 to level 3 usually means an authoring mistake. To hide them in the meantime, target list items whose only child is a nested list:

  ```css
  li:has(> ul:only-child),
  li:has(> ol:only-child) {
    list-style: none;
  }
  ```

  Note that in an `<ol>` this hides the number but the item still counts, so the numbering of the items after it is unchanged.

  #### If you render to something other than HTML

  Ignore this part if your lists render as `<ul>`, `<ol>` and `<li>`, which is the default.

  If you have replaced the `list` and `listItem` components with something that has no equivalent of HTML's restriction, such as React Native views or a custom layout component, you can pass `listNestingMode="direct"` to `<PortableText />`. A deeper list is then nested straight inside its parent list rather than inside the preceding list item, so the levels nobody authored are filled with a bare list and never draw a marker. In both modes, nesting depth now matches `level`, so a component can indent by either one and get the same result.

## 7.0.1

### Patch Changes

- [#336](https://github.com/portabletext/react-portabletext/pull/336) [`282c73d`](https://github.com/portabletext/react-portabletext/commit/282c73da64689c90efbee69b0f66e5076cb7abb1) Thanks [@stipsan](https://github.com/stipsan)! - Give default Portable Text components proper function names for React DevTools and React Compiler coverage.

## 7.0.0

### Major Changes

- [#333](https://github.com/portabletext/react-portabletext/pull/333) [`87a9b1e`](https://github.com/portabletext/react-portabletext/commit/87a9b1ec0a83638ad523d53dd41501333281fb93) Thanks [@stipsan](https://github.com/stipsan)! - `<PortableText>` now ships as two builds selected by export conditions: the `default` build is optimized with [React Compiler](https://react.dev/learn/react-compiler) auto-memoization, and an uncompiled build serves the `react-server` condition, since React Server Components refuse to load compiled output ([facebook/react#31702](https://github.com/facebook/react/issues/31702)):

  ```json
  ".": {
    "types": "./dist/index.d.ts",
    "react-server": "./dist/index.react-server.js",
    "default": "./dist/index.js"
  }
  ```

  There are no API changes. Client components and SSR get the compiled build, with finer-grained memoization than the manual `useMemo` calls it replaces, and server components render the same source uncompiled — they render exactly once, so memoization can never pay off there.

  **BREAKING**: React 19 is now required (`peerDependencies.react` is `^19`) — the compiled build loads `react/compiler-runtime`, which only exists in React 19. Stay on `@portabletext/react@6` if you are on React 18.

## 6.2.0

### Minor Changes

- [#309](https://github.com/portabletext/react-portabletext/pull/309) [`575c9b4`](https://github.com/portabletext/react-portabletext/commit/575c9b4acb27bb180dc9defc639443314e6fcbaf) Thanks [@stipsan](https://github.com/stipsan)! - TypeGen-aware Portable Text components

  `<PortableText>` now infers the shape of every component handler from the `value` prop. When you pass a value typed by [Sanity TypeGen](https://www.sanity.io/docs/apis-and-sdks/sanity-typegen), `components.types`, `components.marks`, `components.block`, `components.list`, and `components.listItem` all receive precise `value` props for the exact content the query returned.

  Three new utility types ship with this feature:

  - `InferComponents<T>` - same inference as the inline `components` prop, for hoisting components out of JSX.
  - `InferStrictComponents<T>` - strict variant that requires a handler for every inferred custom type, mark, block style, and list style, and rejects handlers that aren't in the schema (and therefore not visible to TypeGen).
  - `InferValue<T>` - derives a Portable Text array value type from any TypeGen query result type, useful for re-usable wrapper components.

  #### Schema

  Every example below assumes the same `sanity.config.ts`:

  ```ts
  // sanity.config.ts
  import {defineArrayMember, defineConfig, defineField, defineType} from 'sanity'

  export default defineConfig({
    name: 'default',
    projectId: 'abc123',
    dataset: 'production',
    schema: {
      types: [
        defineType({
          name: 'post',
          type: 'document',
          fields: [
            defineField({name: 'title', type: 'string'}),
            defineField({
              name: 'content',
              type: 'array',
              of: [
                defineArrayMember({type: 'block'}),
                defineArrayMember({
                  type: 'image',
                  options: {hotspot: true},
                  fields: [defineField({name: 'alt', type: 'string'})],
                }),
              ],
            }),
          ],
        }),
      ],
    },
  })
  ```

  #### Before: hand-typing handlers

  Previously, every handler had to be typed by hand to mirror the generated query shape:

  ```tsx
  import {PortableText} from '@portabletext/react'
  // app/[slug]/page.tsx
  import {createClient} from '@sanity/client'
  import {createImageUrlBuilder} from '@sanity/image-url'
  import {defineQuery} from 'groq'

  const client = createClient({
    projectId: 'abc123',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2026-05-04',
  })
  const builder = createImageUrlBuilder(client)

  export default async function Page({slug}: {slug: string}) {
    const query = defineQuery(`*[_type == "post" && slug.current == $slug][0]{title,content}`)
    const data = await client.fetch(query, {slug})

    if (!data) return notFound()

    return (
      <article>
        <h1>{data.title}</h1>
        <PortableText
          components={{
            types: {
              image: ({
                value,
              }: {
                value: {
                  asset?: {
                    _ref: string
                    _type: 'reference'
                    _weak?: boolean
                  }
                  hotspot?: {
                    _type: 'sanity.imageHotspot'
                    x?: number
                    y?: number
                    height?: number
                    width?: number
                  }
                  crop?: {
                    _type: 'sanity.imageCrop'
                    top?: number
                    bottom?: number
                    left?: number
                    right?: number
                  }
                  alt?: string
                  _type: 'image'
                  _key: string
                }
              }) => <img src={builder.image(value).url()} alt={value.alt || ''} />,
            },
          }}
          value={data.content}
        />
      </article>
    )
  }
  ```

  #### After: automatic inference

  Now the same handler is fully typed straight from `data.content`:

  ```tsx
  import {PortableText} from '@portabletext/react'
  // app/[slug]/page.tsx
  import {createClient} from '@sanity/client'
  import {createImageUrlBuilder} from '@sanity/image-url'
  import {defineQuery} from 'groq'

  const client = createClient({
    projectId: 'abc123',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2026-05-04',
  })
  const builder = createImageUrlBuilder(client)

  export default async function Page({slug}: {slug: string}) {
    const query = defineQuery(`*[_type == "post" && slug.current == $slug][0]{title,content}`)
    const data = await client.fetch(query, {slug})

    if (!data) return notFound()

    return (
      <article>
        <h1>{data.title}</h1>
        <PortableText
          components={{
            types: {
              // value is fully typed from the query result, no annotation needed
              image: ({value}) => <img src={builder.image(value).url()} alt={value.alt || ''} />,
            },
          }}
          value={data.content}
        />
      </article>
    )
  }
  ```

  #### `InferComponents`: hoisting components without losing inference

  Move the `components` map out of JSX and keep the same inferred handler types:

  ```tsx
  import {PortableText, type InferComponents} from '@portabletext/react'
  // app/[slug]/page.tsx
  import {createClient} from '@sanity/client'
  import {createImageUrlBuilder} from '@sanity/image-url'
  import {defineQuery} from 'groq'

  const client = createClient({
    projectId: 'abc123',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2026-05-04',
  })
  const builder = createImageUrlBuilder(client)

  export default async function Page({slug}: {slug: string}) {
    const query = defineQuery(`*[_type == "post" && slug.current == $slug][0]{title,content}`)
    const data = await client.fetch(query, {slug})

    if (!data) return notFound()

    const components = {
      types: {
        image: ({value}) => <img src={builder.image(value).url()} alt={value.alt || ''} />,
      },
    } satisfies InferComponents<typeof data.content>

    return (
      <article>
        <h1>{data.title}</h1>
        <PortableText components={components} value={data.content} />
      </article>
    )
  }
  ```

  #### `InferStrictComponents` + `InferValue`: a strict, re-usable wrapper

  `InferValue<SanityQueries[keyof SanityQueries]>` collects every Portable Text item shape from every registered TypeGen query into an array value type, and `InferStrictComponents` requires a handler for each of them. Together they're perfect for a single `CustomPortableText` you reuse across the app:

  ```tsx
  import {PortableText, type InferStrictComponents, type InferValue} from '@portabletext/react'
  // app/[slug]/page.tsx
  import {createClient, type SanityQueries} from '@sanity/client'
  import {createImageUrlBuilder} from '@sanity/image-url'
  import {defineQuery} from 'groq'

  const client = createClient({
    projectId: 'abc123',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2026-05-04',
  })
  const builder = createImageUrlBuilder(client)

  // Array value type for every Portable Text item shape across all registered queries.
  type PortableTextValue = InferValue<SanityQueries[keyof SanityQueries]>

  function CustomPortableText({value}: {value: PortableTextValue}) {
    const components = {
      types: {
        image: ({value}) => <img src={builder.image(value).url()} alt={value.alt || ''} />,
      },
    } satisfies InferStrictComponents<PortableTextValue>
    //   ^ TypeScript errors when the schema gains a custom type, mark, or list
    //     style without a matching handler defined here

    return <PortableText components={components} value={value} />
  }

  export default async function Page({slug}: {slug: string}) {
    const query = defineQuery(`*[_type == "post" && slug.current == $slug][0]{title,content}`)
    const data = await client.fetch(query, {slug})

    if (!data) return notFound()

    return (
      <article>
        <h1>{data.title}</h1>
        {Array.isArray(data.content) && <CustomPortableText value={data.content} />}
      </article>
    )
  }
  ```

## 6.1.0

### Minor Changes

- [#306](https://github.com/portabletext/react-portabletext/pull/306) [`ad886e6`](https://github.com/portabletext/react-portabletext/commit/ad886e68c278b9fd694a17fb3c07e167a7fb300f) Thanks [@copilot-swe-agent](https://github.com/apps/copilot-swe-agent)! - The `value` prop now accepts `null | undefined`, and handles it appropriately, to reduce friction when using `<PortableText>` with [Sanity TypeGen](https://www.sanity.io/docs/apis-and-sdks/sanity-typegen)

## 6.0.3

### Patch Changes

- [#293](https://github.com/portabletext/react-portabletext/pull/293) [`cec15e4`](https://github.com/portabletext/react-portabletext/commit/cec15e415523665c9cdbfadf66d48f92911d409d) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/toolkit to ^5.0.2

- [#294](https://github.com/portabletext/react-portabletext/pull/294) [`535636c`](https://github.com/portabletext/react-portabletext/commit/535636ca193fbaa6af6224ac910b9ef3ec4cc33c) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/types to ^4.0.2

## 6.0.2

### Patch Changes

- [#283](https://github.com/portabletext/react-portabletext/pull/283) [`54d44dc`](https://github.com/portabletext/react-portabletext/commit/54d44dcc2c1031d6a1e2d6f8fc8202026c7c95bb) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/toolkit to ^5.0.1

## 6.0.1

### Patch Changes

- [#281](https://github.com/portabletext/react-portabletext/pull/281) [`a684e18`](https://github.com/portabletext/react-portabletext/commit/a684e18f694f4b4c9a3b7c819017529d39225941) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/types to ^4.0.1

## 6.0.0

### Major Changes

- [#262](https://github.com/portabletext/react-portabletext/pull/262) [`7fb298b`](https://github.com/portabletext/react-portabletext/commit/7fb298b3167044b266e28d739ac87919bf461071) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/types to v4

### Patch Changes

- [#266](https://github.com/portabletext/react-portabletext/pull/266) [`2877ea0`](https://github.com/portabletext/react-portabletext/commit/2877ea073d0b0f3170a98e16c56abdbefe9cc438) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/toolkit to v5

## 5.0.0

### Major Changes

- [#241](https://github.com/portabletext/react-portabletext/pull/241) [`4297499`](https://github.com/portabletext/react-portabletext/commit/4297499a5d79822c316ff2c91dcea796175549e5) Thanks [@stipsan](https://github.com/stipsan)! - CJS exports removed

- [`f8901ea`](https://github.com/portabletext/react-portabletext/commit/f8901eae8c26ee4c298d7a0e14a026d4c99f0252) Thanks [@stipsan](https://github.com/stipsan)! - Support for node versions older than v20.19 dropped

- [#246](https://github.com/portabletext/react-portabletext/pull/246) [`ecbb6b7`](https://github.com/portabletext/react-portabletext/commit/ecbb6b7870d89dd645f9826aef45b2d00f4e8d06) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/toolkit to v4

- [#247](https://github.com/portabletext/react-portabletext/pull/247) [`4efd54e`](https://github.com/portabletext/react-portabletext/commit/4efd54e92ff0c79f0b158d048848d7d94dd56bdc) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/types to v3

## 4.0.3

### Patch Changes

- [#232](https://github.com/portabletext/react-portabletext/pull/232) [`a5faf34`](https://github.com/portabletext/react-portabletext/commit/a5faf34e1ca4b15b7712f8135229c6bf120378b0) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/toolkit to ^3.0.1

## 4.0.2

### Patch Changes

- [#167](https://github.com/portabletext/react-portabletext/pull/167) [`cbdfe8d`](https://github.com/portabletext/react-portabletext/commit/cbdfe8d6b13230242606429f2e01bcbb8ff32865) Thanks [@AidanLaycock](https://github.com/AidanLaycock)! - Update Readme to include TS imports

## 4.0.1

### Patch Changes

- [#222](https://github.com/portabletext/react-portabletext/pull/222) [`66beabe`](https://github.com/portabletext/react-portabletext/commit/66beabeafb689c18c992aa80699cd875f0d55a70) Thanks [@stipsan](https://github.com/stipsan)! - allow react 18.2

## 4.0.0

### Major Changes

- [`e246b4b`](https://github.com/portabletext/react-portabletext/commit/e246b4b96b715a2882ea69a51f812a8be12a441b) Thanks [@stipsan](https://github.com/stipsan)! - Drop support for Sanity Studio v2

- [`213afc6`](https://github.com/portabletext/react-portabletext/commit/213afc62e8a114ab605c05c8dbf959ee887c2647) Thanks [@stipsan](https://github.com/stipsan)! - Drop support for react 17, new baseline is 18.3 or later, or 19

## 3.2.4

### Patch Changes

- [`0b5e64e`](https://github.com/portabletext/react-portabletext/commit/0b5e64e3a038e89ec002d9aa1d44a2845f9d6ad2) Thanks [@stipsan](https://github.com/stipsan)! - Update @portabletext/types to ^2.0.15

## 3.2.3

### Patch Changes

- [#198](https://github.com/portabletext/react-portabletext/pull/198) [`2c36798`](https://github.com/portabletext/react-portabletext/commit/2c36798f54d56172143f6a65701d140f5254c798) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency @portabletext/toolkit to ^2.0.18

- [`e03756d`](https://github.com/portabletext/react-portabletext/commit/e03756dec0a4ce455cafe1a170b038b2e7142132) Thanks [@stipsan](https://github.com/stipsan)! - fix(deps): update dependency @portabletext/types to ^2.0.14

## 3.2.2

### Patch Changes

- [`0a33f02`](https://github.com/portabletext/react-portabletext/commit/0a33f02d2399e85d57b63c042780d54a0a5cc3df) Thanks [@stipsan](https://github.com/stipsan)! - Update LICENSE year to 2025

## [3.2.1](https://github.com/portabletext/react-portabletext/compare/v3.2.0...v3.2.1) (2025-02-06)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.17 ([#193](https://github.com/portabletext/react-portabletext/issues/193)) ([34e8a5a](https://github.com/portabletext/react-portabletext/commit/34e8a5ad98bbb07a6c85d77e906e5eb00cb63758))

## [3.2.0](https://github.com/portabletext/react-portabletext/compare/v3.1.0...v3.2.0) (2024-12-06)

### Features

- support react 19 ([#185](https://github.com/portabletext/react-portabletext/issues/185)) ([61f7620](https://github.com/portabletext/react-portabletext/commit/61f76200f17cd1aaf28f251c036a809feee2cc9e))

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.16 ([#180](https://github.com/portabletext/react-portabletext/issues/180)) ([14237ac](https://github.com/portabletext/react-portabletext/commit/14237ac99334b36232cad8c43c8574b7dc4d0085))

## [3.1.0](https://github.com/portabletext/react-portabletext/compare/v3.0.18...v3.1.0) (2024-05-28)

### Features

- support react 19 ([#170](https://github.com/portabletext/react-portabletext/issues/170)) ([4d3cce4](https://github.com/portabletext/react-portabletext/commit/4d3cce4bd70269df788e83d9c410d6377c453e00))

## [3.0.18](https://github.com/portabletext/react-portabletext/compare/v3.0.17...v3.0.18) (2024-04-11)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.15 ([#165](https://github.com/portabletext/react-portabletext/issues/165)) ([677ff11](https://github.com/portabletext/react-portabletext/commit/677ff11ca664b4e74b3a978e44f7502c9d4b1766))
- **deps:** update dependency @portabletext/types to ^2.0.13 ([#163](https://github.com/portabletext/react-portabletext/issues/163)) ([4d14c07](https://github.com/portabletext/react-portabletext/commit/4d14c0782f70a291c81e39bbe9a93ac582ea902b))

## [3.0.17](https://github.com/portabletext/react-portabletext/compare/v3.0.16...v3.0.17) (2024-04-05)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.14 ([#157](https://github.com/portabletext/react-portabletext/issues/157)) ([6f180af](https://github.com/portabletext/react-portabletext/commit/6f180af2ea26895c9b86c9cf6706b2381fc57ef8))

## [3.0.16](https://github.com/portabletext/react-portabletext/compare/v3.0.15...v3.0.16) (2024-04-05)

### Bug Fixes

- **deps:** update dependency @portabletext/types to ^2.0.12 ([#154](https://github.com/portabletext/react-portabletext/issues/154)) ([a745844](https://github.com/portabletext/react-portabletext/commit/a7458446845e798155e6b5fd686da3199ccf32f8))

## [3.0.15](https://github.com/portabletext/react-portabletext/compare/v3.0.14...v3.0.15) (2024-03-20)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.13 ([#148](https://github.com/portabletext/react-portabletext/issues/148)) ([c631eeb](https://github.com/portabletext/react-portabletext/commit/c631eebecbe230cc0c8589eda69013d0201cc0dc))

## [3.0.14](https://github.com/portabletext/react-portabletext/compare/v3.0.13...v3.0.14) (2024-03-20)

### Bug Fixes

- **deps:** update dependency @portabletext/types to ^2.0.11 ([#146](https://github.com/portabletext/react-portabletext/issues/146)) ([22e3259](https://github.com/portabletext/react-portabletext/commit/22e325951a5e73a976dd4c4c1dfd790de32473b3))

## [3.0.13](https://github.com/portabletext/react-portabletext/compare/v3.0.12...v3.0.13) (2024-03-18)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.12 ([#144](https://github.com/portabletext/react-portabletext/issues/144)) ([8b5cd00](https://github.com/portabletext/react-portabletext/commit/8b5cd00305330e1589ff4c2d307b2304debfa74b))
- **deps:** update dependency @portabletext/types to ^2.0.10 ([#134](https://github.com/portabletext/react-portabletext/issues/134)) ([143b21f](https://github.com/portabletext/react-portabletext/commit/143b21f2a645ae98cdf3688e79c2366f77f92471))

## [3.0.12](https://github.com/portabletext/react-portabletext/compare/v3.0.11...v3.0.12) (2024-03-16)

### Bug Fixes

- add `PortableTextBlock` export ([2a41d9f](https://github.com/portabletext/react-portabletext/commit/2a41d9f1fe17fdeab79309384ae367a69e999657))
- **deps:** update dependency @portabletext/toolkit to ^2.0.11 ([#139](https://github.com/portabletext/react-portabletext/issues/139)) ([b430be3](https://github.com/portabletext/react-portabletext/commit/b430be352623bacc3453e154e494b4736bab2659))
- **deps:** update dependency @portabletext/types to ^2.0.9 ([df552d8](https://github.com/portabletext/react-portabletext/commit/df552d8f530df6a9337e8b78e92ccdfb4440f7d4))

## [3.0.11](https://github.com/portabletext/react-portabletext/compare/v3.0.10...v3.0.11) (2023-10-10)

### Bug Fixes

- **regression:** output valid jsx ([#113](https://github.com/portabletext/react-portabletext/issues/113)) ([f5a0285](https://github.com/portabletext/react-portabletext/commit/f5a02858ae206693a01bee8fcf0cd466743bcf2c))

## [3.0.10](https://github.com/portabletext/react-portabletext/compare/v3.0.9...v3.0.10) (2023-10-10)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.10 ([#111](https://github.com/portabletext/react-portabletext/issues/111)) ([9315e31](https://github.com/portabletext/react-portabletext/commit/9315e31a95d1d93ca2251272217263cb39504e6a))
- **deps:** update dependency @portabletext/types to ^2.0.8 ([#108](https://github.com/portabletext/react-portabletext/issues/108)) ([983acc7](https://github.com/portabletext/react-portabletext/commit/983acc7df8b2045aa8d3b2c4e1da00d17a79e096))

## [3.0.9](https://github.com/portabletext/react-portabletext/compare/v3.0.8...v3.0.9) (2023-09-28)

### Bug Fixes

- **deps:** update dependency @commitlint/cli to ^17.7.2 ([#100](https://github.com/portabletext/react-portabletext/issues/100)) ([064001e](https://github.com/portabletext/react-portabletext/commit/064001e188adc59dd309523e6e1b88375635890a))

## [3.0.8](https://github.com/portabletext/react-portabletext/compare/v3.0.7...v3.0.8) (2023-09-28)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.9 ([fb1bad6](https://github.com/portabletext/react-portabletext/commit/fb1bad63acc4f589962093c6a10650efc8e78ae9))
- **deps:** update dependency @portabletext/types to ^2.0.7 ([05eb011](https://github.com/portabletext/react-portabletext/commit/05eb01144bd1c69d89344cea4d2380bef45ad24c))

## [3.0.7](https://github.com/portabletext/react-portabletext/compare/v3.0.6...v3.0.7) (2023-08-23)

### Bug Fixes

- **deps:** update dependency @portabletext/toolkit to ^2.0.8 ([#84](https://github.com/portabletext/react-portabletext/issues/84)) ([850a5d8](https://github.com/portabletext/react-portabletext/commit/850a5d8228a74751ce6df3ac9cc610bb1e56cae3))
- **deps:** update dependency @portabletext/types to ^2.0.6 ([#85](https://github.com/portabletext/react-portabletext/issues/85)) ([2eef233](https://github.com/portabletext/react-portabletext/commit/2eef23348598e88c5a8584c2fd2df75fbf45dd7c))

## [3.0.6](https://github.com/portabletext/react-portabletext/compare/v3.0.5...v3.0.6) (2023-08-23)

### Bug Fixes

- add provenance ([ef756f8](https://github.com/portabletext/react-portabletext/commit/ef756f8ded3e86d17d06e780d26e047d3aa68177))

## [3.0.5](https://github.com/portabletext/react-portabletext/compare/v3.0.4...v3.0.5) (2023-08-23)

### Bug Fixes

- add `node.module` export condition ([#81](https://github.com/portabletext/react-portabletext/issues/81)) ([aab74d6](https://github.com/portabletext/react-portabletext/commit/aab74d6c790c4dc778f56b8c802e4cc1ce153fb2))

## [3.0.4](https://github.com/portabletext/react-portabletext/compare/v3.0.3...v3.0.4) (2023-06-26)

### Bug Fixes

- **deps:** update non-major ([6d724a5](https://github.com/portabletext/react-portabletext/commit/6d724a5249e936bb5c544d0654e6c2a338f1c5a3))

## [3.0.3](https://github.com/portabletext/react-portabletext/compare/v3.0.2...v3.0.3) (2023-06-23)

### Bug Fixes

- update deps ([9bddc53](https://github.com/portabletext/react-portabletext/commit/9bddc53c544d449a3944cef65a45467da152948d))

## [3.0.2](https://github.com/portabletext/react-portabletext/compare/v3.0.1...v3.0.2) (2023-05-31)

### Bug Fixes

- package should now work with Sanity Studio v2 ([bee2567](https://github.com/portabletext/react-portabletext/commit/bee25677374e05748a15439c492cbe69b6e9ee75))

## [3.0.1](https://github.com/portabletext/react-portabletext/compare/v3.0.0...v3.0.1) (2023-05-31)

### Bug Fixes

- **docs:** added Typescript typing example ([631b3dc](https://github.com/portabletext/react-portabletext/commit/631b3dc1a08cd069ecaefa99962492c471ecfbdc))

## [3.0.0](https://github.com/portabletext/react-portabletext/compare/v2.0.3...v3.0.0) (2023-04-26)

### ⚠ BREAKING CHANGES

- Components defined in `components.types` will now be used even
  if the data shape appears to be a portable text block. In past versions, data
  shapes that appeared to be portable text blocks would always be rendered using
  the default block renderer, with no way of overriding how they would be
  rendered.

### Features

- allow specifying custom component for block-like types ([6407839](https://github.com/portabletext/react-portabletext/commit/6407839fd9042bec6b77d21e62833ecd5b88bcc5))

### Bug Fixes

- confirm a \_type of "block" when using the basic block renderer ([75f1ec4](https://github.com/portabletext/react-portabletext/commit/75f1ec4dcbdd6f9a5c80cfcd6872bb27c57d9770))

## [2.0.3](https://github.com/portabletext/react-portabletext/compare/v2.0.2...v2.0.3) (2023-04-20)

### Bug Fixes

- set list child index correctly ([#61](https://github.com/portabletext/react-portabletext/issues/61)) ([5552d6f](https://github.com/portabletext/react-portabletext/commit/5552d6fa9bf367957cbaa4a658cd1f005060398f))

## [2.0.2](https://github.com/portabletext/react-portabletext/compare/v2.0.1...v2.0.2) (2023-02-27)

### Bug Fixes

- **deps:** update dependencies (non-major) ([#49](https://github.com/portabletext/react-portabletext/issues/49)) ([034b49b](https://github.com/portabletext/react-portabletext/commit/034b49b31a9346a790e6c196be7342fc509a8d53))
