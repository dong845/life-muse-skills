# Regional service routing

## Decide the service context first

- Name the destination service market per segment, the traveller's normal
  service access, the primary map provider, checked alternatives, local
  transport authorities, and the booking-platform rationale.
- A link can carry perfect coordinates and still be useless where the
  traveller stands. Provider choice is a feasibility fact, not a preference.
- Never recommend a VPN, proxy, account workaround, or credential sharing to
  make a service work.

## Routing rules

- Mainland-China routes use a verified Amap primary map link unless the user
  asks for and can access another verified local provider. Do not render
  Google Maps as the default there, and declare Google services unavailable
  for that market rather than shipping links that will not open.
- Multi-country trips select providers by segment and show the change.
  Hong Kong transit, for example, is not served by the mainland-China default.
- Coordinate order comes from the provider: most read latitude then
  longitude, Amap reads longitude then latitude with a name. Never guess the
  order from the numbers.
- Booking platforms are chosen for coverage, locale, language, currency, and
  cancellation transparency in that market. Verify local constraints that
  alter eligibility: local phone, licence, deposit, or payment requirements.
- Where a global provider does not work in a country, say so and route to a
  checked local alternative instead of linking hopefully.
