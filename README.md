# What Will College Really Cost?

A simple three-step calculator that helps students read a college financial aid offer and see what one year really costs: what's free, what's earned, what's borrowed, and what's still left to pay.

**[▶ Try it live](https://richardtokar.github.io/college/)**

![Screenshot of the What Will College Really Cost? calculator](.github/screenshot.png)

## What it does

Students take one college's cost and aid offer and enter the yearly amounts in three steps:

1. **What does one year cost?** Tuition, room, and board, plus how many years of school (2 for community college, 4 for a bachelor's).
2. **What's free?** Every grant and scholarship on the offer: Pell, TAP, Excelsior, college grants, scholarships.
3. **What's earned or borrowed?** Work-study and loans.

The results update as they type:

- **The real cost of one year**: the cost after free money is taken out.
- **A color-coded bar and line-by-line breakdown**: free money, earned with a campus job, borrowed, and what's still left to pay from savings or a job.
- **Loans owed after graduation**: yearly loans times years of school.
- **Payment after graduation**: an estimated monthly payment and the total interest, using the 2026–27 federal student loan rate of 6.52%. The repayment length grows with the balance (10 years under $25,000, 15 years from $25,000, 20 years from $50,000, 25 years from $100,000).

Entries are saved in the browser's local storage, so a refresh doesn't wipe them, and **Start over** clears everything. Nothing is sent to a server. The page follows the device's light or dark mode and works on a phone.

It's an estimate, and the page says so. Parent and private loans usually cost more than the federal rate it uses.

## How to use it with students

- **Use a real offer.** Have students bring an actual award letter, or hand out a sample one, and copy the numbers in. The point is learning to sort an offer into free, earned, and borrowed money.
- **Compare two schools.** Run the calculator once per offer and write the results side by side. A school with a higher sticker price can come out cheaper once grants are counted.
- **Talk about the loan numbers.** The monthly payment and interest callouts are a good starting point for a conversation about what borrowing means after graduation.
- **Try 2 years versus 4.** Switching the years of school shows how loans add up over a full degree.
- **On shared computers,** remind students to click **Start over** when they finish, since their numbers stay saved in that browser.

## Run locally

Download `index.html` and open it in any modern browser. There's no build step and nothing to install.

The page loads two fonts (Bricolage Grotesque and Public Sans) from Google Fonts (`fonts.googleapis.com` and `fonts.gstatic.com`). Offline, it falls back to system fonts and still works.

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.
