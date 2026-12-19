# Love Loud Meals – changelog

## 0.9.27

Released 20 Dec 2026

- **Export for Love Loud HQ.** Love Loud › Admin › Import has a new "Export For Love Loud HQ" section (system admin only) that downloads everything in Love Loud – recipients, volunteers, roster, deliveries, messages, ideas, the Activity Log, settings, page content, FAQs, templates, rostering rules, key dates and holiday breaks – as one file to import into Love Loud HQ, the new app being built alongside this plugin. API keys and passwords are never included. Private notes are only included if you tick the box, and every export is written to the Activity Log.

## 0.9.26

Released 16 Dec 2026

- **Volunteer messages.** Volunteers can now message each other on the volunteer page – a new Messages tab (with a count of unread messages) lists their conversations, and they can start a new one with any active volunteer. Mobile numbers aren't shown. The person messaged gets a text with a link to reply (at most once every 30 minutes per conversation; turn this off under Settings › Connections), and an open conversation updates by itself every 15 seconds. Swap requests have a "Message …" link so the two people can talk it through. Coordinators can read all messages under Love Loud › Volunteer Messages, and volunteers are told so on the page.

## 0.9.24

Released 16 Dec 2026

- **Spam check on Ideas & Suggestions.** The home page Ideas & Suggestions form can now show Cloudflare Turnstile's "Verify you are human" check (usually just a tick that happens by itself – no picture puzzles). Turn it on by entering the Turnstile site key and secret under Settings › Connections (system admin). Suggestions containing web links, or that are mostly symbols and numbers, are now quietly discarded and noted in the Activity Log, without emailing the team.

## 0.9.23

Released 16 Dec 2026

- **Swaps for couples who share a route.** A route is one car, so when one of a couple who share a route (e.g. Lena / Hung) swaps, the person covering now takes the whole route – the other partner is removed too, instead of being left on it.
- **Swapping dates in one step.** After choosing who is covering, the swap form now lists that person's upcoming weeks: pick the week you're taking instead and you're put on it straight away (a couple goes on together). Leave it on "No – they're just covering" if it isn't an exchange. Works on the "can you make it?" page and on My Roster.

## 0.9.22

Released 16 Dec 2026

- **Branded "can you make it?" page.** The page volunteers open from the link in their reminder text now looks like the rest of the site: the site's Manrope font and colours, a Love Loud header with the logo, and the same rounded buttons. It works the same way – Yes, Can't make it, or I've swapped. At the bottom there's a "Go to Volunteer Sign-In" button so a volunteer can jump into the main site to see the full roster and their details. The button and the line under it can be changed under Love Loud › Admin › Page Content › Confirm links.

## 0.9.21

Released 16 Dec 2026

- **Tidier site menu.** The top menu now shows only Roster, FAQs, Privacy Policy, Admin Login and Clayton Church of Christ (which opens in a new tab), instead of every page on the site. Change the links or their order under Love Loud › Admin › Page Content › Home › Site menu ("Label | URL", one per line); leave it empty to go back to the theme's menu.

## 0.9.20

Released 16 Dec 2026

- **Clearer sign-in page.** The login page now has one full-width "Sign in with Google" button (it was a small unlabelled G) and says which Google account to use (the team email domain). Arriving from an admin link – e.g. the menu's Admin Login or an expired session – goes straight on to Google; after signing out, or if Google sign-in fails, the page waits for you instead.

## 0.9.19

Released 16 Dec 2026

- **Print / Export for Recipients, Requests and Volunteers.** A "Print / Export" button above each list: tick the columns you want (remembered for you next time), then Print / PDF (an A4 table with totals, and "Printed by …, date" and page numbers in the footer of every page) or Download CSV for Excel. It uses the filters on the page, and is open to everyone who uses the Love Loud admin (Administrators and Love Loud Approvers). Each export is recorded in the Activity log.
- **Recipients: new filters and a Requests tab.** Filter by Suburb, Profile, Diet (or "any diet or allergy") and Review (overdue, due by end of this month, due next month). "Requests" shows New and Under Assessment together.
- **Every list table can be sorted.** Click any column heading to sort (again to reverse) – now also on the Roster grid, This Week roster, Ideas, Messages, Route fit and Rotation tables. Route headings and pause weeks stay in place and the rows between them are sorted. Only the drag-to-reorder tables in Templates stay as they are, as their order is the layout.
- **System admin and a Love Loud-only admin for the team.** The System Admin (WordPress Administrator) keeps every WordPress menu. Love Loud Admins and Approvers now see only the Love Loud menu – This Week, Roster, Calendar, Recipients, Volunteers, Quarterly Reviews, Reports, Ideas and Admin – and any other admin screen takes them to This Week. The Love Loud Admin role is back for people who run Love Loud but shouldn't be WordPress Administrators.
- **Team tab merged into Users.** The Team tab from 0.9.15 is now Admin › Users, with the same church-email rule (Settings › Sign-in › Team email domain: type just the part before the @), plus the Love Loud Admin role, mobiles and help contacts. Anyone on the team without a church email is flagged.
- **Admin → Users.** Lists everyone who can sign in to the admin (role, mobile, help contact, last sign-in). Add User (name, Google email, role, mobile – with an optional "how to sign in" email), change roles, mobiles and help-contact listing, or remove access (the account is kept). Only the system admin can make or change a System Admin; nobody can change their own role.
- **Technical settings for the system admin only.** Settings now has General, Routes & Service Area and Volunteer Calendar for the team, and Website & Email, Connections (SMS and map keys) and Sign-in for the system admin. The Messages Log (was Comms Log), Activity Log (was Audit Log), Import and data maintenance are system admin only too (marked 🔒).
- **Test site and release channels.** New features now go to a test copy of the site first (dev.meals.loveloud.org.au, Dev channel) and only reach this live site (Live channel) once Nic releases them after testing.
- **Test site safety.** On the test copy texts are never sent, emails only reach System Admins (the rest are recorded in the Messages Log as not sent), a red TEST SITE banner shows on every page and search engines are kept out. Admin › Settings › Website & Email shows which copy you are on.

## 0.9.14

Released 11 Dec 2026

- **One button for all A4 pages.** This Week's Print panel now has "All A4 pages": the All Routes sheet for the coordinators followed by one route sheet per driver, in a single printout. "Yes – mark as printed" ticks off both. Bag labels stay separate (label printer), and "Reprint just one" still prints the All Routes sheet or a single route on its own.
- **Fix: Sunday pickups no longer show as "Route P not printed yet" – they have no route sheet.** 

## 0.9.13

Released 10 Dec 2026

- **Two links added to the end of the site menu.** Admin Login (goes to wp-admin) and Clayton Church of Christ (claytonchurch.org.au, opens in a new tab). Change or remove them under Love Loud > Page Content > Home > Extra links ("Label | URL", one per line).

## 0.9.12

Released 10 Dec 2026

- **Google sign-in only.** The WordPress login page now shows only "Sign in with Google": the username and password boxes and the GitHub, LinkedIn and X buttons are hidden, and password sign-ins are refused. Switch it off under Admin > Settings > Sign-in, or add define( 'LLM_ALLOW_PASSWORD_LOGIN', true ); to wp-config.php if Google sign-in ever stops working. Volunteers are not affected.
- **Several flyers for a week.** This Week shows each flyer as a small thumbnail (Flyer 1, Flyer 2…) with × to remove it; "+ Add flyer" uploads another, and "copy from…" adds another week's flyers.
- **Swap back.** When someone covered a volunteer in the last 8 weeks (e.g. Bennie took Pub's Route B last week) and is on this week while that volunteer isn't, This Week asks "Swap back?" – one click puts the original volunteer on this week instead, and the route sheets and messages follow. "No" keeps the roster as it is.
- **Map no longer zooms when you scroll the page.** Click the map first to zoom with the scroll wheel; it stops again when the mouse leaves the map. Route D and Sunday pickup stops now have their own colours on the map.
- **Fix: the Roster page's guide button read "Volunteer guide guide".** 

## 0.9.11

Released 3 Dec 2026

- **Funding acknowledgment on the home page.** A new section near the bottom of the home page: "This project received funding from the Victorian Government through the Suburban Rail Loop East Community Projects Fund." with the Suburban Rail Loop East and SRL Community Projects Fund logos, as on the b@clayton page. Edit the words and logos under Love Loud > Page Content > Home (leave the text empty to hide it).

## 0.9.10

Released 3 Dec 2026

- **Short link for the volunteer guide.** The volunteer guide now opens at /guide (meals.loveloud.org.au/guide), the link shown on the Volunteers page. The old ?llm_guide=1 link still works. New shortcode [loveloud_volunteer_guide] puts a link to the guide on any page; add text="…" to change the words.

## 0.9.9

Released 3 Dec 2026

- **Volunteer guide is now public.** The volunteer guide link opens for anyone, with no sign-in, so it can be shared in the WhatsApp group and always shows the latest version. The Volunteers page shows the link with a Copy link button. The admin guides still need an admin sign-in.

## 0.9.8

Released 3 Dec 2026

- **Volunteer guide page 2 updated.** Fruit & veg boxes are delivered as is to the designated households; drivers share their driver notes back in the drivers' WhatsApp group when they report in; and an example map shows a route planned in order from the church.

## 0.9.7

Released 3 Dec 2026

- **Volunteer guide now two pages.** Page 1 (your volunteer page) now says to pick who is covering from the list when swapping. New page 2, "Your Saturday: what to expect": the coordinators' reminder in the chat group, arriving at the church, route sheets and personalised bags lined up on the foyer floor, fruit & veggie boxes, routes planned in order, support contacts (Bill, Nic, Lash) and reporting back in the drivers' chat group.

## 0.9.6

Released 3 Dec 2026

- **Swaps update the roster.** When a volunteer swaps and names who is covering, and that name matches one of our active volunteers, the roster now changes to the new person straight away (with a note "Swapped from …"). Route sheets, the All Routes sheet, the WhatsApp messages, reminders and the new person's own page all use the new name, and the Print panel shows which printouts to redo. The new person still confirms as usual. The "Who is covering?" box is now a pick-list of active volunteers (those who do the role first, then everyone else), on the volunteer page and the WhatsApp confirm link, so a swap always names someone the roster can use; anyone not on the list means choosing "Can't make it" and telling the coordinators. Swaps recorded before this version are applied the next time This Week is opened, once only – if you put someone back by hand, it stays.

## 0.9.5

Released 2 Dec 2026

- **New Calendar of key dates.** Love Loud › Calendar lists Victorian public holidays, school holidays, church and prayer days, community festivals and anything else worth planning around, in three views: Year on a page (twelve month grids and every date), Quarters and School terms (each term and holiday with its delivery Saturdays). Filter by type, print, and add, edit or remove dates. Starts with the 2027 Victorian public holidays and school holidays, Lunar New Year and the Clayton Festival. Key dates also show beside each Saturday on the Roster and at the top of This Week.
- **Holiday breaks are now an Admin setting.** Admin › Holiday breaks sets the times with no deliveries (name, first and last day). Every Saturday inside a break becomes a pause week – no deliveries, roster or messages, and not numbered – and the week numbers after it are worked out again. Past weeks never change. Pause weeks already in the system (from the roster import) become the first break, so nothing changes on upgrade.
- **Admin help.** Admin › Help explains the admin side: settings, holiday breaks, the calendar, templates and website text, the Comms and Audit logs, reports, reviews and ideas, import, routes and maps, and updates.
- **Settings: the "Calendar" tab is now "Volunteer calendar".** so it isn't confused with the new Calendar page.

## 0.9.4

Released 2 Dec 2026

- **Four more one-page guides.** Volunteer onboarding (on the Volunteers page), Approvals & reviews for Bill and Shamilla (on Recipients and Quarterly Reviews), Annual roster set-up and the Volunteer page guide (both on the Roster page). Signed-in volunteers also get a "How this page works (PDF)" link at the top of their page.
- **Volunteer greeting points to Respond.** The line under "Hi …" now says how many Saturdays need confirming and points to the Respond tab.

## 0.9.3

Released 2 Dec 2026

- **Volunteer portal: tabs, with the roster near the top.** After signing in, volunteers now see a row of tabs straight under the greeting, left to right: Today's routes (only on the Saturday they are rostered, once they have confirmed – their run sheet and the route cards), Respond (their current or next rostered Saturday, with ✓ Available / ✗ Can't make it / 🔄 Swapped for each role), Roster (the full roster, as before) and Past weeks (each Saturday they served in the last 12 months, with role, route size and their answer). Tapping a tab opens it; the portal opens on Today's routes on the day, otherwise on Respond if something needs answering, otherwise on the Roster. Add to calendar, My details and Away dates follow below. The run sheet now appears on the day itself rather than from the Thursday before.
- **One-page guides are for admins only.** The guide buttons only show on admin pages, and the PDFs are now handed out through wp-admin to signed-in admins and approvers; a direct link to the file is refused.

## 0.9.2

Released 2 Dec 2026

- **Volunteers list: Role, Home suburb and Status filters.** The role tabs on the Volunteers list are now three drop-downs that filter as soon as you pick: Role (All Roles by default, or Drivers, Coordinators, Bread Collectors, Cooks, Fruit/Veg, Unassigned), Home suburb (All by default, or one suburb, or "(No suburb)") and Status (Active by default, Inactive or All). Each option shows how many people it matches. With All Roles, the Roles column lists everyone's roles. Reset goes back to the defaults.

## 0.9.1

Released 2 Dec 2026

- **One-page guides beside the page headings.** This Week, Roster, Recipients and Volunteers each have a small guide button next to their heading that opens a one-page printable guide (A4 landscape PDF) for that screen. This Week also has the Weekly routine guide. Handy for new admins and for printing.

## 0.9.0

Released 2 Dec 2026

- **Updates install from the Plugins screen.** New versions are now published to github.com/nic-opados/love-loud-meals-releases. WordPress checks for them twice a day, shows "There is a new version of Love Loud Meals available" on the Plugins screen with the release notes under "View details", and offers Update now and Enable auto-updates – no more downloading and uploading zips. This is the last version that has to be installed by hand.

