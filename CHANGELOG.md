# Changelog

## 0.1.5

### Changed
- Tested with Shopclass 7.2.

## 0.1.4

### Changed
- Admin pages are under Plugins → LocationIQ Geocoder.

## 0.1.3

### Changed
- On Shopclass 7.1 the missing-key warning goes to the admin bell; the full banner shows only on the settings page. Older cores keep the banner.

## 0.1.2

### Changed
- Docs: README rewritten in plain language.

## 0.1.1

### Fixed
- The settings page shows when an API key is saved.

## 0.1.0

### New
- Address lookup through LocationIQ for listings with a street address.
- Settings for API key and region (us1 or eu1).
- Answers are kept up to a year, so an address is looked up once.
- Calls stay under the free plan's 2 requests a second.
- A daily request limit (5,000 by default); when it or LocationIQ's own limit is used up, lookups wait in the queue until it renews.
- Look up older listings with a street address from the settings page, in the background.
- Translation template in `languages/locationiq.pot`.
