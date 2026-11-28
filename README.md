# BL Foundation Membership System: MS Access (updated version)

A desktop membership, contract and payment system I built in **Microsoft Access** for a housing and community foundation in the Philippines. This repo shows the **updated version** of the app: a redesigned interface, sign-in with roles, a calculated monthly report dashboard, and an admin panel.

> **Data notice:** these screenshots come from the live system, so every name, member ID, amount, lot map, photo and note is blurred. No database file or real data is in this repo.

The earlier version's screenshots are in [member-data-quality-pipeline](https://github.com/michaelbacus-lab/member-data-quality-pipeline/tree/main/images/BL%20Foundation%20sample%20images).

---

## What the system does

| Area | Features |
|---|---|
| **Sign in** | Username and password sign-in, Admin and staff accounts, every sign-in recorded in a login history |
| **Monthly Report** | Pick an HOA and year to see KPI cards (total collection, collectibles, collection rate, shortfall, latest month, member participation), a month-by-month collection table, a *Collection vs Collectibles* chart and automatically written key insights |
| **HOA** | Notes per lot with a map snippet and site photos, project lots, masterlist, fully paid members, membership and processing fees |
| **Database** | HOA lot maps with vacant, occupied, road and alley areas, land owners and titles, settlers, contracts, penalties, real property tax, lot remarks |
| **Payments** | Amortization grid by member and month with yearly totals, processing fees, membership fees, payment summary, fully paid list |
| **Admin Panel** | List of user accounts, user account setup, login history, show or hide design tools |
| **Output** | Print views and Excel export |

## Screenshots

### Monthly Report dashboard
![Monthly report](images/01_monthly_report.png)

### Sign in
![Sign in](images/02_sign_in.png)

### HOA notes with lot maps and site photos
![HOA notes](images/03_hoa_notes.png)

### HOA lots and areas
![HOA lots and areas](images/04_hoa_lots_and_areas.png)

### Payments: amortization by month
![Amortization](images/05_payments_amortization.png)

### Admin Panel
![Admin panel](images/06_admin_panel.png)

### Membership fee list
![Membership fee](images/07_membership_fee.png)

### Masterlist
![Masterlist](images/08_masterlist.png)

---

## Where it goes next

This Access database is the source system for the rest of my BL Foundation work:

1. **[Member Data Quality Pipeline](https://github.com/michaelbacus-lab/member-data-quality-pipeline):** Python and Pandas cleaning and validation of exported Access tables.
2. **[BL Foundation Data Warehouse](https://github.com/michaelbacus-lab/BL-Foundation-dw-project):** a SQL Server Bronze → Silver → Gold warehouse with a star schema.
3. **Web version and cloud pipeline** *(private)*: a Node.js web app with Admin, Staff and Member roles, plus a medallion pipeline from PostgreSQL to BigQuery for Looker Studio.

## Built with

`Microsoft Access` `SQL queries` `Forms and reports`

---

Portfolio: [github.com/michaelbacus-lab](https://github.com/michaelbacus-lab)
