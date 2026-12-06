# Alvin's Heating and Cooling — preview website

A one-page website for **Alvin's Heating and Cooling** (Richmond, MO), built as a **preview**. It is not the
official site yet: the page shows a "Preview" ribbon and is hidden from Google.

Everything on the page comes from the business's public Google listing (name, phone,
city, rating, reviews, hours, photos). The service list is a draft for the owner to confirm.

Planned address: https://hxrm-less.github.io/alvins-heating-and-cooling/

## How to launch

1. **Confirm the content.** Edit the service list in `index.html` so it matches what the
   business really offers, then delete the "Draft service list" note and the "Preview" ribbon
   (`<div class="ribbon">`) and the "Preview built by" footer line if wanted.
2. **Let Google index it.** In `index.html`, find the comment
   `<!-- LAUNCH: delete the next line to let Google index this site -->` and delete the
   `<meta name="robots" ...>` line right below it.
3. **Connect the contact form.** At the top of the script at the bottom of `index.html`:
   - Web3Forms (free): create an access key at web3forms.com using the owner's email, then set
     `FORM_ENDPOINT = "https://api.web3forms.com/submit"` and `FORM_ACCESS_KEY = "<the key>"`.
   - or Formspree: set `FORM_ENDPOINT = "https://formspree.io/f/<form id>"` and leave the key empty.
   Until `FORM_ENDPOINT` is set, the form sends and stores nothing.
4. **Custom domain (optional).** In the GitHub repo: Settings → Pages → Custom domain. Then update
   the `canonical`, `og:url`, `og:image` and JSON-LD `url` values in `index.html` to the new domain.

## Photo credits

- `hero.webp`: photo from the business's public Google listing (uploader not recorded). Outdoor heat pump unit on a stand against a brick wall, with river rock in the foreground.
- `work-1.webp`: photo from the business's public Google listing (uploader not recorded). White work van lettered Alvin's Heating & Cooling with phone numbers and a ladder on the roof rack.
- `work-2.webp`: photo from the business's public Google listing (uploader not recorded). Air handler with sheet-metal ductwork and round pipes installed in an unfinished framed room.
- `work-3.webp`: photo from the business's public Google listing (uploader not recorded). Outdoor unit on a pad beside a brick chimney, with a covered line set running up the wall.
- `work-4.webp`: photo from the business's public Google listing (uploader not recorded). Long run of rectangular sheet-metal duct along the ceiling of a framed, insulated building.

## Files

- `index.html`: the whole site (CSS and JS are inline; no external requests)
- ``: WebP photos
- `photos.json`: source file, width and quality for every image

Preview built by Ibrahim Ayyad · (816) 469-2662
