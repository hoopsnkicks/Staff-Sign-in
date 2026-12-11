# Staff sign-in usability update

Deploy the matching Apps Script backend BEFORE merging this webpage change. The backend files are delivered privately with installation instructions.

The webpage checks for protocol version 2 before sending a new sign-in. It offers optional remembered staff details, an email-specific resend countdown, separate progress messages, a dated confirmation screen, an existing-sign-in notice with an explicit additional-entry action, and interrupted-submission recovery.

Each attempted sign-in has a random receipt reference. Session storage preserves that reference and the staff identity through a reload; it does not save the verification PIN or location. Remembered identity is opt-in local storage, with a forget-details action. On shared devices leave remembering off. The page continues working when storage is unavailable, but recovery after closing/reloading the page then cannot be guaranteed.

The backend stores an opaque receipt alongside the attendance row in column D. Check-status does not create attendance. Retry reuses the same receipt reference. A fresh location is required when retrying a write; checking an existing result requires the original PIN and receipt reference.

Validation: `node tests/test-frontend.cjs` runs isolated browser-API mocks. Backend receipt and concurrency tests are included in the private backend package. No live browser/load test is claimed.

Release check: after backend setup and deployment, merge this PR, wait for GitHub Pages to deploy, and test code request, countdown, normal sign-in, repeated submission, existing-sign-in notice, explicit additional sign-in, shared-device reset, location denial and offline recovery. Verify the existing `/exec` URL points to the updated backend.
