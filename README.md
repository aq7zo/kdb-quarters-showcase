<div align="center">

<img src="docs/images/kdb-mark-blue.svg" alt="KDB Property Management" width="120">

# KDB Officer Quarters

**Rooms, stays and payments for officers' quarters, in one app instead of a notebook and a Viber thread**

[![Next.js](https://img.shields.io/badge/Next.js-16-000?logo=nextdotjs)](https://nextjs.org)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com)
[![Vercel](https://img.shields.io/badge/Deploy-Vercel-000?logo=vercel)](https://vercel.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)

### [Try the live demo](https://kdb-quarters-demo.vercel.app/login/)

[The problem](#the-problem) · [The solution](#the-solution) · [The results](#the-results) · [Screenshots](#screenshots) · [Tech stack](#tech-stack)

</div>

> [!NOTE]
> KDB Officer Quarters is a **solo project** I built for my family's business, KDB Property Management. The production app and its source code are private. The [live demo](https://kdb-quarters-demo.vercel.app/login/) runs the same screens with made-up people and a fictional floor map. You can sign in to it as a manager or an officer without an account. The [screenshots](#screenshots) below come from the demo, except the sign-in screen, which comes from the production app.

## The problem

KDB Property Management rents 58 beds across two officers' quarters to the Philippine National Police. Managers tracked every stay and payment in a paper notebook and confirmed payments in a Viber thread.

- **Managers calculated rent by hand.** Officers pay in advance, either weekly, every half month or monthly. An officer who moves in mid-period owes a prorated amount.
- **Managers had to track free beds and late payers manually.** To find either, they paged through the notebook, asked the officers themselves and scrolled through chat threads.
- **Receipts weren't linked to charges.** Officers sent GCash receipts to the thread as screenshots. Nothing recorded which charge a screenshot paid for.

## The solution

KDB Officer Quarters is a web app with two sides. Managers use one to run the houses, and the officers who live there use the other.

**For managers**

- **Dashboard.** It shows beds filled, the amount collected against the amount expected for the current period, late payers, and the receipts and sign-ups waiting for a manager. It also lists the moves in the next 14 days and charts collections for the last six months. Clicking a month shows its breakdown.
- **Room assignment.** A manager drags an officer onto a room with a free bed, or picks both from a list on a phone. The app checks capacity and occupancy rules during the drag and previews the first charge before the manager confirms.
- **Moves and switches.** A manager drags a housed officer to another room, or onto another officer to swap their rooms. Billing continues at the new room's rate.
- **Payments.** Managers confirm GCash receipts or reject them with a reason. They also record cash payments and browse the history by month.
- **Late payers.** The Remind button opens Viber or SMS with the message already written. Managers can also keep dated notes on each occupant.

**For officers**

- Officers sign in with Google and fill in a sign-up form. They see a waiting screen until a manager approves them.
- The home screen shows their room, roommates and next payment, and says when a payment is overdue.
- To pay a charge, officers upload a GCash receipt or mark it as paid in cash. A manager then confirms it.

**Automatic billing.** Officers pay for weekly, half-month and monthly plans in advance. If an officer moves in on any day other than the 1st or the 15th, the app prorates the first charge up to the next of those dates. A scheduled job creates the coming charges every day.

## The results

- One production app replaced the notebook and the Viber thread. It tracks rooms, stays and payments for **58 beds across 2 officers' quarters**.
- **Managers no longer calculate rent by hand.** The daily job creates the charges for all three plans, and the app prorates mid-period move-ins.
- **Assigning a room takes one drag.** The app checks the capacity and occupancy rules during the drag and previews the first charge.

## Screenshots

**Sign-in.** Managers and officers sign in with Google.

<img src="docs/screenshots/desktop-login.png" alt="Sign-in screen with Continue with Google" width="100%">

### Manager

These screenshots use dark mode. In Settings, managers can switch to light mode or match their device.

**Dashboard.** It shows beds filled, collections for the cycle, late payers, payments waiting for confirmation, the floor map, payment status and announcements.

<img src="docs/screenshots/desktop-dashboard-dark.png" alt="Manager dashboard in dark mode" width="100%">

**Room assignment.** Officers waiting for a bed are on the left. A manager drags one onto a room with a free bed. On a wide screen, the right column lists the moves in the next 30 days. When a manager picks an officer, it shows that officer, the rooms that fit and the confirm step.

<img src="docs/screenshots/desktop-rooms.png" alt="Assign rooms" width="100%">

<table>
  <tr>
    <td width="50%"><b>Occupants</b>, with filters for late payers, pending and moved out<br><br><img src="docs/screenshots/desktop-occupants.png" alt="Occupants list"></td>
    <td width="50%"><b>Approvals</b> for new sign-ups and badge claims<br><br><img src="docs/screenshots/desktop-approvals.png" alt="Approvals"></td>
  </tr>
  <tr>
    <td width="50%"><b>Payment confirmation</b>, where managers check a GCash receipt, then confirm or reject it<br><br><img src="docs/screenshots/desktop-payment-confirmation.png" alt="Payment confirmation"></td>
    <td width="50%"><b>Payment history</b> by month<br><br><img src="docs/screenshots/desktop-payment-history.png" alt="Payment history"></td>
  </tr>
</table>

**Audit log.** It lists every change a manager made, who it affected and when. Managers can search it and filter it by month.

<img src="docs/screenshots/desktop-audit-log.png" alt="Audit log" width="100%">

**Settings.** Managers change their name, the appearance, the monthly rate and the reminder messages, which have a live preview. They also choose who else can manage the house.

<img src="docs/screenshots/desktop-settings.png" alt="Settings" width="100%">

**Light mode.** This is the same dashboard in light mode.

<img src="docs/screenshots/desktop-dashboard-light.png" alt="Manager dashboard in light mode" width="100%">

### Manager on a phone

On a phone, tables become stacked cards. A Menu button opens the other sections, including the sign-ups to approve, the officers waiting for a bed and the payments to confirm.

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile-manager-dashboard.png" alt="Dashboard on a phone"></td>
    <td width="33%"><img src="docs/screenshots/mobile-manager-rooms.png" alt="Assign rooms on a phone"></td>
    <td width="33%"><img src="docs/screenshots/mobile-manager-audit-log.png" alt="Audit log on a phone"></td>
  </tr>
</table>

### Officer

The officer side is designed for phones. These screens show the next payment, the payment history, and the profile with room and stay details. The last one is the home screen in light mode, which officers can turn on in their profile.

<table>
  <tr>
    <td width="25%"><img src="docs/screenshots/mobile-officer-home.png" alt="Officer home"></td>
    <td width="25%"><img src="docs/screenshots/mobile-officer-history.png" alt="Officer payment history"></td>
    <td width="25%"><img src="docs/screenshots/mobile-officer-profile.png" alt="Officer profile"></td>
    <td width="25%"><img src="docs/screenshots/mobile-officer-home-light.png" alt="Officer home in light mode"></td>
  </tr>
</table>

## Tech stack

| Layer | Choice |
| --- | --- |
| App | Next.js 16 (App Router, server actions), React 19, Tailwind CSS 4 |
| Data and auth | Supabase: Postgres with row-level security, Google sign-in, private storage for receipts and photos |
| Hosting | Vercel in Singapore (`sin1`, next to the database), with Vercel Cron for daily charges |
| Tests | Vitest (business rules), pgTAP (row-level security), Playwright (UI), a scripted smoke test |

**App.** Next.js runs both sides of the app, with manager and officer screens in separate sections. Every write goes through a server action, which validates its input with Zod before it writes to the database.

**Data and auth.** Officers sign in with Google. Postgres row-level security limits each officer to reading their own room, charges and receipts, however the request is made. Receipts and profile photos are in private storage buckets.

**Billing.** The rules for plans, proration and charge status are TypeScript functions with unit tests. Every midnight in Manila, a Vercel Cron job calls a protected route that creates the next charges.

**Hosting.** The app and the database both run in Singapore, close to the users in the Philippines.
