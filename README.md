<p align="center"><img src="assets/freshstock-logo.png" alt="FreshStock" width="360"></p>

# FreshStock Prototype

FreshStock is a proposed agentic AI-assisted inventory system for GreenBasket Market, a fictional 40,000 sq ft supermarket with about 25,000 SKUs. This repository holds the working prototype we built for our MIS 6308 (Fall 2026) class project.

**Live demo:** https://mis6308grp3.github.io/greenbasket-freshstock-proto/

The prototype is a single web page (HTML, CSS and plain JavaScript, no framework). It runs in any modern browser, needs no login or install, and uses sample data for one store.

## What it does

The prototype follows one delivery from approval to the shelf. Each tab maps to a use case in our project report.

| Tab | Use case | What you can try |
|---|---|---|
| Approval queue | UC-06, UC-07 | Approve PR-0414. The order is held because sourdough costs 7.1% more than the item file (limit 5%). |
| Receive delivery | UC-09, UC-10 | Fill sample scans, refuse the chicken at 44°F (limit 41°F), scan the invoice and submit. The three-way match shows 2 matched and 3 mismatched lines. |
| Exceptions and claims | UC-11 | The $368 chicken claim waits for the manager (over the $250 limit). The $15.20 and $6.40 claims go out automatically. |
| Put away | UC-12 | Scan a wrong label to see the error. Frozen peas go to an overflow freezer location. |
| Cycle count | UC-13 | Fill sample counts, see the AI's suggested reasons and approve the adjustments. |
| AI log | All AI tasks | Every simulated AI reply in its JSON format. |

A short demo takes about five minutes. Press **Reset demo** to start over.

## Screenshots

<img src="screenshots/approval-queue.png" alt="Approval queue" width="49%"> <img src="screenshots/three-way-match.png" alt="Three-way match result" width="49%">
<img src="screenshots/exceptions-and-claims.png" alt="Exceptions and vendor claims" width="49%"> <img src="screenshots/put-away.png" alt="Put away tasks" width="49%">

## How to run it locally

Download `index.html` and open it in a browser. That's all. Progress is saved in your browser's local storage, so each viewer has their own copy of the data.

## Limits

- AI replies are fixed sample answers. The prototype does not call an LLM service.
- There is no database or login. Vendor systems, EDI, the POS feed and Accounts Payable are simulated.
- The nightly ordering run appears only as entries in the AI log.
- Section numbers shown in the app (for example "Section 15") refer to our project report.

## Built with

The prototype was vibe coded with Claude (Anthropic) from the screens, prompts and algorithms in our project report. GreenBasket Market, its stores, vendors and all data are fictional.
