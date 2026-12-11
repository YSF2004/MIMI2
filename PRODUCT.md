# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

People who get home hungry and feel overwhelmed by deciding what to eat and cook.

## Product Purpose

Mimi makes it easier to choose a meal by suggesting dishes from a range of cuisines and helping people use what they have in their kitchen.

## Positioning

Mimi connects meal discovery with the practical next steps: finding a dish, seeing estimated ingredient prices for the shopper's U.S. region, and making a grocery list.

## Operating Context

Mimi is an iOS app that has not launched yet. MIMI2 is its public landing page. The visitor should understand the meal-decision problem and identify Mimi as an iOS app. The page should omit an explicit “Not launched yet” label and must not imply that a download is available.

## Capabilities and Constraints

- The public iOS source supports browsing meals, a manually maintained pantry, grocery lists, cooking steps, and U.S. regional ingredient-price estimates.
- Regional estimates use available U.S. Bureau of Labor Statistics averages and Open Prices shelf-price data, with U.S. averages or sample prices used where regional data is unavailable. Sources and dates are shown in the app. Estimates are not live store quotes.
- The app can use approximate location to select a U.S. Census region. The region is kept on the device; people can also select a region manually.
- The user has described ingredient scanning as a Mimi capability. No scanner implementation is present in the public iOS source reviewed for this page, so the landing page must label scanning as planned or in development rather than imply it is available now.
- Do not add a backend, a nonfunctional signup or waitlist, or deployment behavior as part of this design task.
- Do not invent prices, reviews, testimonials, user counts, or launch dates.

## Brand Commitments

- The name is Mimi. Its lowercase wordmark has tomato-red i-dots and a basil leaf.
- The landing page must use the same custom vector wordmark as the iOS app, not a separately typeset approximation.
- Preserve Mimi's tomato, espresso, yolk, basil, and cream color family.
- Use a warm, plain, factual voice. Avoid hype and unsupported promises.

## Evidence on Hand

- The user-provided product description is the source of truth for the broader meal-discovery direction and the planned ingredient-scanning capability.
- The public app source is at https://github.com/YSF2004/mimi. Relevant evidence includes `ios/Mimi/Screens/List/PantryView.swift`, `ios/Mimi/Screens/Prices/RegionView.swift`, `ios/Mimi/App/RegionLocator.swift`, and `ios/MimiCore/Sources/MimiCore/Pricing.swift`.
- Landing-page assets include `black-bean-burger.jpeg`, `mimi-iphone-showcase.png`, `mimi-pick-screen.png`, and the `assets/mimi-*-screen-*.png` app screenshots.
- No customer testimonials, reviews, usage statistics, or confirmed launch date are available.

## Product Principles

1. Make the everyday meal decision feel easier.
2. Leave room for meals from different cuisines.
3. Make ingredient-price estimates understandable and traceable.
4. Distinguish current app behavior from planned capabilities.

## Accessibility & Inclusion

Keep the landing page responsive, keyboard accessible, and readable at high contrast. Respect reduced-motion preferences.
