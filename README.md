# The Rai's Palace, Mau - concept page

Live: https://mriarc-08.github.io/the-rais-palace/

One page, one file (index.html), no build step. Open index.html in any browser at 390px wide.

## What this is
A design concept for the venue, not its website. The footer says so on the page.

## Type-led, with no photograph
This page carries no photograph of the venue, on purpose. The only images reachable for it were
either about 200px wide (the Google listing serves them at that size to this session, which is
thumbnail quality) or of doubtful identity: the Tripadvisor gallery attached to the listing
includes a frame whose signage reads "Kalika Haveli", a different property. A wrong building on a
page sent to the venue is worse than no photograph, so the page leads with type and rules instead.
If the venue supplies its own photographs, they drop into the same slots the other demo uses.

## The form is demo grade
On submit the form shows a confirmation state and stops. There is no backend, no endpoint and no
third party: nothing is sent anywhere and no data leaves the browser. With JavaScript off the form
falls back to its action, which opens a WhatsApp chat with the venue's number.

## Facts on the page, and where each came from
- Name, address (Ballia Modh, Mau, Uttar Pradesh 275101), phone (+91 94155 46730), 4.4 stars from
  419 reviews, listed as a hotel, check-in 12:00 PM, check-out 11:00 AM, free parking, free Wi-Fi,
  paid breakfast, air-conditioning: the venue's own Google listing, read on 11 December 2026.
- The restaurant is claimed only as part of the business's own name, which is "marriage hall, hotel
  & restaurant". No claim is made about its menu, hours or seating.

Left out on purpose: capacity, hall size, number of rooms, catering terms, decor and DJ rules, and
any price. None of that is published for this venue, and nothing was borrowed from another hall's
page to fill the gap. No review quote is used because none could be read in full for this venue.

## Fonts
Instrument Serif and Archivo, latin subsets, self-hosted woff2, preloaded. No Google Fonts request,
no third-party request at all.

## Motion
Text rises on load, blocks fade up on entry through one IntersectionObserver, CSS press states.
Without JavaScript the page is fully readable.

## Hosting
GitHub Pages under the owner's account. noindex is set by the meta robots tag and by robots.txt.
The _headers file is kept for hosts that honour it; GitHub Pages does not.
