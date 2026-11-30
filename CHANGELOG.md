# Changelog

## 0.3.1 (2026-11-30)

- New **Recommended tyre pressure** option (Configure → Settings). Tyre
  pressure low uses it when the car reports no recommended pressure, as on
  the Tiggo 8 PHEV, where it was always unknown. The car's own value still
  wins when it sends one.
- New **Time to full charge** sensor (minutes), read from the charge status
  text, so automations and dashboards don't have to parse
  "00 דקות לסיום טעינה".
- The options menu entry "Refresh interval" is now "Settings".

## 0.3.0 (2026-11-29)

Stable release of the 0.3.0 betas below (b1 to b6), verified live on a Tiggo 8
PHEV. Highlights:

- Real battery data from iPointer (**Configure → Connect iPointer**, one SMS
  code): EV battery, electric range, charging and time to a full charge. The
  values match the iPointer app.
- EV entities only for cars the server treats as electric, so placeholder
  values no longer show.
- Faster refresh (every minute) while driving or charging.
- New sensors: tyre pressure low, distance today/this month/monthly average,
  last trip, messages, driver-behaviour counts, next service type, and a
  driver alert event.
- Tyre pressure in PSI. The 12V battery voltage is now parsed correctly.

## 0.3.0b6 (2026-11-29, beta)

- Fix: with iPointer connected, Electric range showed the car's total range
  (fuel + electric). It now reads the electric km from iPointer's charge text
  (e.g. "34km/38%").

## 0.3.0b5 (2026-11-24, beta)

### Added
- Without an iPointer login, the integration tries the Chery Connect login
  on iPointer (same Pointer backend). If iPointer accepts it, the real battery
  data appears with no second login. A rejected login is tried once per
  start and raises no repair issue. Until iPointer has sent battery data
  once, the Chery data is left as it is. Diagnostics show the result in
  `ev_login`.

## 0.3.0b4 (2026-11-24, beta)

### Added
- Optional iPointer source for real battery data. **Configure → Connect
  iPointer** signs in to the iPointer app's API with an SMS code. EV battery,
  electric range, charging and charge status (time to a full charge) then
  come from iPointer, which has the real values for cars, such as the Tiggo 8
  PHEV, that Chery Connect sends placeholders for. If iPointer fails, those
  entities show unknown. A dead login raises a repair issue. A rejected token
  is first renewed with the refresh token.
- The options are now a menu: refresh interval, connect iPointer, and
  disconnect iPointer.

## 0.3.0b3 (2026-11-24, beta)

### Fixed
- EV battery, electric range, charge status and charging are created only
  for cars the server treats as electric (`ElectricDesign` 1 or 2, when the
  app shows its battery screen). A Tiggo 8 PHEV gets fixed placeholder
  values: it showed 88 % and not charging while the real battery was at 35 %
  and charging. Those entities are removed on update, and charging no longer
  triggers the 1-minute refresh for such cars.

## 0.3.0b2 (2026-11-24, beta)

### Fixed
- Faster refresh now also starts when the car moves. A plug-in hybrid
  driving on electricity reports the engine as off, so the minute refresh
  never started on electric drives.
- Charge status and tyre pressure low are created even when they have no
  value yet, and show unknown until they do. The charge status is empty
  while unplugged and the server may have no recommended tyre pressure, so
  both used to be missing. Entities whose fields are missing at startup
  (car asleep) are added on the first refresh that sends them.

## 0.3.0b1 (2026-11-24, beta)

### Added
- Faster refresh while driving or charging: every minute while the engine
  runs or the car charges, back to your interval when parked. Engine on now
  also comes from the fresher location data.
- EV battery level and charge status sensors (plug-in cars).
- Tyre pressure low binary sensor, using the recommended pressure and the
  allowed difference the car reports.
- Distance today, distance this month and monthly distance average sensors.
- Last trip sensor (from the app's trip history) and a messages sensor.
- Speeding, harsh acceleration and harsh braking counts this month (the
  app's driver-behaviour graph) and a next service type sensor.
- Driver alert event entity and a `chery_connect_driver_alert` event for each
  new driver-behaviour alert.

### Fixed
- 12V battery voltage no longer shows unknown when the car sends the value
  with its unit (e.g. "14.5V", as the app displays it).
- Tyre pressure low stays unknown when the server has no recommended
  pressure (it sends -1), instead of judging against it; the app shows a
  false "pressure not OK" in that case.

### Changed
- Tyre pressure is shown in PSI, the unit the car reports and the one used at
  Israeli gas stations, with no decimals. Metric installs used to convert it to
  kPa (e.g. 262.000766 kPa for 38 PSI). Existing sensors switch automatically
  unless you picked a unit yourself in the entity settings.

### Notes
- Distance, trip, messages and driver alerts are fetched every 30 minutes.
  Their payloads are taken from the app's code, not from a live capture. If
  one of them fails, only its entity is affected.

## 0.2.3 (2026-11-24)

### Changed
- Renamed the integration display name to "Chery Car Connect IL" (HACS,
  the Add integration list and the options dialog). The domain stays
  `chery_connect`, so existing setups keep working with no changes.

## 0.2.2 (2026-11-24)

### Fixed
- Setup no longer fails with "Unexpected response from TestToken": the token
  check now looks only at the HTTP status, not the response body.

### Added
- Logging: setup logs the refresh interval and every scheduled refresh logs
  one summary line (info, always visible). Debug logging also records
  every API call (endpoint, status, duration, response field names), each
  scheduled refresh, and why a call failed. The token, phone, plate, SMS code
  and coordinates are never logged.

### Changed
- The phone and vehicle number fields accept only digits and dashes (the
  phone may start with +). Letters, spaces or other symbols show an error on
  that field instead of being silently removed.

## 0.2.1 (2026-11-24)

### Changed
- Brand icon is now a generic connected car instead of the Chery emblem.

## 0.2.0 (2026-11-24)

### Fixed
- An expired token now opens re-authentication instead of failing setup.
- Unique ids and the device no longer break when the first update fails.
- Service, insurance and licence dates no longer crash; they are date sensors.
- HTML or invalid JSON responses are reported as connection errors.
- Re-authentication asks before sending an SMS and cannot switch vehicle.

### Added
- "Send a new code" on the SMS step; phone and plate normalisation.
- Translated entity names (English, Hebrew) and icons.
- Diagnostics download with token, phone, plate and location redacted.
- Test suite, CI workflow, security policy.
- README with install and setup buttons; repository is public.
- Brand icons (light and dark) for the integrations page and HACS.

### Changed
- Only entities for fields the vehicle reports are created.
- Voltage, tyre and date sensors are diagnostic; speed is disabled by default.
- Sensors no longer carry the address and GPS time (the tracker does).
- New entries are titled with a masked plate.

## 0.1.0
- First version: sensors, binary sensors and device tracker over OTP login.
