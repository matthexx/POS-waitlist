THE INCOME-READY TUTOR | NETLIFY WAITLIST AND COHORT 2 LAUNCH

DEPLOYMENT
Publish this project root on Netlify. netlify.toml sets the publish directory to ".". The signup uses Netlify Forms and is named income-ready-tutor-waitlist.

DOWNLOAD WAITLIST SIGNUPS
After the site deploys and Netlify detects the form:
1. Open the site in Netlify.
2. Select Forms, then income-ready-tutor-waitlist.
3. Select Download as CSV on the form detail page. Exported submissions include first name, email, WhatsApp number, consent, and source fields.

If the form does not appear, open Forms > Form detection, enable detection, and redeploy. Submit one real test entry, confirm it appears in the form, and remove the test entry before launch if desired. Netlify documents these steps at https://docs.netlify.com/manage/forms/setup/ and https://docs.netlify.com/manage/forms/submissions/.

COHORT 2 PAGE TIMING (WAT, UTC+01)
- Waitlist closes: 10 January 2027 at 11:59:59 PM.
- Early bird starts immediately when the countdown ends: 11 January 2027 at 12:00 AM; waitlist members receive the private ₦25,000 payment link. Ends 12 January at 11:59:59 PM.
- Public enrolment at ₦35,000: 13 January through 31 January 2027.
- Cohort starts: 1 February 2027.

The page automatically changes between waitlist, early bird, public enrolment, and closed states using the visitor's device clock. The early bird link is sent privately to waitlist members and is not exposed on the public page. For the public phase, set CONFIG.PUBLIC_PAYSTACK_URL in index.html to the real ₦35,000 Paystack checkout URL before 13 January. The current value is blank, so public payment is not configured yet.

Netlify Forms stores submissions but does not automatically add them to EmailOctopus. Export the CSV and import only contacts who consented, or configure an authorized integration. A successful page render does not confirm a form submission; verify submissions in Netlify.

The site includes supplied coach, grant, and testimonial imagery. Confirm permissions for public use of testimonial and award photos before launch.
