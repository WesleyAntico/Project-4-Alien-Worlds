---
format: mmp240-design-system
version: 1
project: 4
name: My Project 4 design
settings:
  bodyFont: Inter
  headingFont: Bruno Ace SC
  bodyWeight: '400'
  headingWeight: '700'
  minWidth: '320'
  rootSize: '16'
  typeScale: '1.2'
  maxWidth: '1200'
  wideRootSize: '18'
  wideTypeScale: '1.333'
  lineHeight: '1.5'
  headingLineHeight: '1'
  h1: xxxl
  h2: xxl
  h3: lg
  h4: md
  h5: sm
  h6: xs
  role-primary-background: secondary-900
  role-primary-text: greyscale-300
  role-alternate-background: secondary-800
  role-alternate-text: greyscale-200
  space: '4'
  pageWidth: '1120'
  gridGap: '6'
  contentPadding: '6'
  sectionSpacing: '12'
  wideContentPadding: '8'
  wideSectionSpacing: '16'
  useShadow: true
  shadowPreset: light
  shadowValue: rgba(149, 157, 165, 0.2) 0px 8px 24px
  useBorder: false
  borderWidth: '1'
  borderStyle: double
  role-card-border: neutral-400
  useRadius: true
  radiusSmall: '6'
  radiusLarge: '10'
  iconLibrary: lucide
  iconName: ''
  iconUrl: ''
  role-action: action-200
  role-action-hover: action-400
  role-alternate-action: action-200
  role-alternate-action-hover: accent-100
  role-focus-ring: brand-300
  role-button-background: '@action-seed'
  role-button-text: greyscale-800
  role-button-hover-background: action-600
  role-button-hover-text: greyscale-100
  role-nav-background: '@primary-background'
  role-nav-text: '@action'
  role-nav-hover: '@action-hover'
  role-nav-current: brand-300
  role-card-background: accent-800
  role-card-text: greyscale-100
  role-icon-color: '@primary-text'
seeds:
  - name: primary
    value: '#7C9AE2'
  - name: secondary
    value: '#3C4F7A'
  - name: action
    value: '#00B3FF'
  - name: accent
    value: '#231764'
  - name: neutral
    value: '#120043'
  - name: brand
    value: '#99AAFF'
shades:
  - name: primary
    values:
      - step: 100
        value: '#D9E5FF'
      - step: 200
        value: '#A3BFFE'
      - step: 300
        value: '#7C9AE2'
      - step: 400
        value: '#6C88CE'
      - step: 500
        value: '#5C77BA'
      - step: 600
        value: '#4D66A7'
      - step: 700
        value: '#3E5693'
      - step: 800
        value: '#304681'
      - step: 900
        value: '#22366E'
  - name: secondary
    values:
      - step: 100
        value: '#D8E5FF'
      - step: 200
        value: '#B3C5EB'
      - step: 300
        value: '#93A6CE'
      - step: 400
        value: '#7588B1'
      - step: 500
        value: '#586B95'
      - step: 600
        value: '#3C4F7A'
      - step: 700
        value: '#32436C'
      - step: 800
        value: '#27385E'
      - step: 900
        value: '#1E2D50'
  - name: action
    values:
      - step: 100
        value: '#CAEAFF'
      - step: 200
        value: '#84CFFF'
      - step: 300
        value: '#00B3FF'
      - step: 400
        value: '#009EE2'
      - step: 500
        value: '#008AC6'
      - step: 600
        value: '#0077AB'
      - step: 700
        value: '#006390'
      - step: 800
        value: '#005176'
      - step: 900
        value: '#003F5E'
  - name: accent
    values:
      - step: 100
        value: '#DFE2FF'
      - step: 200
        value: '#B7BBFF'
      - step: 300
        value: '#9599DF'
      - step: 400
        value: '#7577BF'
      - step: 500
        value: '#5757A0'
      - step: 600
        value: '#3B3882'
      - step: 700
        value: '#231764'
      - step: 800
        value: '#1A0B55'
      - step: 900
        value: '#120146'
  - name: neutral
    values:
      - step: 100
        value: '#E0E2FF'
      - step: 200
        value: '#B4B7F3'
      - step: 300
        value: '#8E90CE'
      - step: 400
        value: '#6A6BAA'
      - step: 500
        value: '#494886'
      - step: 600
        value: '#2B2564'
      - step: 700
        value: '#120043'
      - step: 800
        value: '#0C0034'
      - step: 900
        value: '#070026'
  - name: brand
    values:
      - step: 100
        value: '#DCE3FF'
      - step: 200
        value: '#BAC7FF'
      - step: 300
        value: '#99AAFF'
      - step: 400
        value: '#8595E7'
      - step: 500
        value: '#7180CF'
      - step: 600
        value: '#5F6CB7'
      - step: 700
        value: '#4C58A0'
      - step: 800
        value: '#3B4589'
      - step: 900
        value: '#2B3273'
additional_colors: []
---

# Design system

## Overview

My design is a dark, night-mode-esque site with a minimalist aesthetic to educate people about the search for life in the universe and some of the top planetary contenders for possibly hosting forms of life. I'm pairing darker backgrounds with lighter text for contrast and readability, as well as pairing futuristic header fonts with more legible sans serif font for body text. 

## Colors

My color palette consists of dark colors for the backgrounds for the overall site and card backgrounds, paired with lighter colors for text and links to provide high contrast. The palette is inspired by the subject of my website, outer space, using a monochromatic futuristic vibe. 

- Primary seed: `#1A1C1E`.
- Secondary seed: `#9AC1F0`.
- Action seed: `#E45F2B`.
- Accent seed: `#A0E548`.
- Neutral seed: `#F7F5F2`.
- Brand seed: `#DBDE2D`.
- Each palette has numbered shades from 100 (lightest) to 900 (darkest); Greyscale runs from white to black.

- Primary seed: `#1A1C1E`.
- Secondary seed: `#9AC1F0`.
- Action seed: `#E45F2B`.
- Accent seed: `#A0E548`.
- Neutral seed: `#F7F5F2`.
- Brand seed: `#DBDE2D`.
- Each palette has numbered shades from 100 (lightest) to 900 (darkest); Greyscale runs from white to black.

## Typography

I went with Bruno Ace SC font for headings for the futuristic, bold look it has while still being legible, paired with Inter body font for legibility and compatibility with the header text. 

- Body font: `Inter`, weight `400`; headings: `Bruno Ace SC`, weight `700`.
- Narrow/Mobile: 16px html base size and 1.2 type scale at 320px screen width.
- Wide: 18px html base size and 1.333 type scale at 1200px screen width.
- CSS uses clamp() between the narrow and wide endpoints. Body text is 1rem; rem-based sizes follow the html base size.
- Line height: 1.5 for body text; 1 for headings.
- Heading scale steps: h1 = `3xl`; h2 = `2xl`; h3 = `lg`; h4 = `md`; h5 = `sm`; h6 = `xs`.
- Page and alternate section colors: page background: `secondary-900`; body text: `greyscale-300`; alternate background: `secondary-300`; alternate body text: `greyscale-900`.

## Layout

I will use an organized grid layout approach to arrange the different topics on my home page and throughout the different pages for the information, links, videos, etc. 

- Base spacing unit: 4px. Spacing tokens multiply this unit by 1, 2, 3, 4, 6, 8, 12, 16, 24, 32 and scale with the html base size.
- Maximum site width: 1120px. The main page container fits the available width on smaller screens.
- Grid gap: `space-6`.
- Narrow/Mobile content padding: `space-6`; section spacing: `space-12`.
- Wide content padding: `space-8`; section spacing: `space-16`.

## Responsive layout

On a narrow screen my site's content will be laid out in a vertical column, whereas on a wide screen it will be laid out in a grid. I will adjust the page for responsiveness using media queries. 

## Elevation and Depth

I opted for a softer depth with no borders around the cards, rather I'm using a light box shadow to add emphasis to the cards, and a slightly rounded border radius.

- Box shadow (light): `rgba(149, 157, 165, 0.2) 0px 8px 24px`.
- Borders: off.
- Border radius: small 6px (example buttons); large 10px (example cards).

## Interaction, components and icons



## Component notes



## Icon usage


