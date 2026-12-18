# Fiber Expenses

Web application for the daily expense report of the Fiber Optics Department: Backbone and FTTH sheets, consolidation, Excel and PDF export.

Developed by Adel Sidi M'Hamed for the Fiber Optics Department of RIMATEL, Mauritania.

> **Internal tool: the source code is not published.** The screenshots were taken with fictitious data (made-up names and numbers). The interface is in French.

## Overview

![Backbone sheet](captures/01-fiche-backbone.png)
*Daily sheet of the Backbone service: members of each team, role and amount.*

![FTTH sheet](captures/02-fiche-ftth.png)
*FTTH service sheet, with each beneficiary's SEDAD number.*

![Consolidation](captures/03-consolidation.png)
*Daily consolidation: total to send to the Finance Department, checks and summary.*

![History](captures/04-historique.png)
*Monthly history by service, with the monthly Excel export.*

## Features

- **Daily sheet per service**: connection, deployment or fault-repair teams, beneficiaries, poles and other expenses.
- **Permanent teams** saved once: each member's phone number, role and amount are filled in automatically.
- **Draft, then submission** to the person in charge of the report.
- **Consolidation** of both services, with checks: duplicates, missing amounts, unsubmitted sheets.
- **Excel export in the official format** (header, borders and signatures); sheets and summary as PDF.
- **History**: monthly totals, breakdown by expense category, tracking of a technician.
- **Accounts and roles**: administrator, agent, Head of Backbone service, Head of FTTH service.

## Technologies

Single-page interface in HTML, CSS and JavaScript, with SheetJS, JSZip and jsPDF for Excel and PDF files. Python server (Flask) and SQLite to share data between colleagues. Automated tests with Node.js.
