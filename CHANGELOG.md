# Changelog

## 1.1.4
- New: Theme settings → Store name → Store name on the site. The header, footer and menus show it instead of the name in Shopify settings (it starts as Margin). The password page still shows the name in Shopify settings.

## 1.1.3
- **Fixed: ticked add-ons were not added to the cart.** The add-ons offered under Add to cart (upsell checkboxes) were skipped when Add to cart was pressed, so only the product went into the cart. They are now added with it.

## 1.1.2
- **Fixed: every add to cart was recorded twice** in Meta (and Google Ads). Shopify's pixels count a product form submit as an add to cart and count the cart request too, and Add to cart submitted its form before sending the request. Add to cart, the sticky bar and quick add now add straight from the click, without submitting the form, so each add is recorded once. Pressing Enter in the quantity box still adds once.

## 1.1.1
- Fixed: upsells were hidden on stores where Shopify has no product suggestions yet, which is every new store. The upsell blocks, Frequently bought together, the product recommendations section and the cart suggestions now show other products from the same collection, or from the whole store, until Shopify has suggestions.
- Products you pick in an upsell are now always shown, whatever the Products setting says.
- While Frequently bought together shows these fallback products, it uses its own heading (Complete the look by default), so it never claims they are bought together.
- The product page FAQ now has four different questions instead of the same one four times.

## 1.1.0
- Five new upsell types, all optional. On the product page, under Add block → Upsells:
  - Pair it with: products with their own add button, as rows, a spotlight box, a slider of cards, or rows with a Quick view button.
  - Product add-ons: extras that go to the cart together with the product, as checkbox rows, tiles that show a check, or cards with a switch.
  - Offer banner: an image or icon, a heading and a line of text for a real offer, in a dashed, filled or outlined frame.
  - Free shipping progress: a bar with a "You" marker that updates when the cart changes.
- New Bundle builder section: shoppers fill a set number of slots from one or more collections and add the whole bundle in one click. The new bundle page template uses it.
- Setup guide: a new Upsells and bundles section, in English and Arabic.

## 1.0.0
- First release of Margin, a theme for calm casual wear brands. It's set like a printed catalogue, with white pages, black type, wide margins and numbered plates with italic captions.
- New sections: Margin header (side rail or top bar), Plate hero, Chapters, Letters and Margin footer.
- Product page: a catalogue page. Numbered photo plates with captions sit beside a buying column that stays in place as shoppers scroll. On phones the plates swipe.
- Catalogue plate product cards. Theme settings → Catalogue sets the caption style, the word before plate numbers and the side rail width.
- Five presets: Margin, Linen, Graphite, Studio and Sage.
- Clothing drawings for products without photos, in four drawing colors you can change.
- Included by default:
  - Header: moving announcement bar, a mega menu (panels beside the side rail) and the language selector.
  - Homepage: a hero that takes a video, one or two images and adapts to the image or a chosen ratio, plus email signup, reviews, customer support and customer videos.
  - Product page: star rating, accordion rows, stock status, upsell, delivery timeline, reviews, size guide, and FAQs at the end.
  - Footer: payment icons and language selector.
  - Cart: a cart upsell and an optional free shipping bar, in the drawer and on the cart page.
- Full Arabic with right-to-left layout, using Vazirmatn.
