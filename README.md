# Profile Card

[Open my card](https://profile-card-hazel-omega.vercel.app/) · [Visit my portfolio](https://about-me-two-henna.vercel.app/)

A digital visiting card for sharing my work in person. Scan the QR code to see my projects, or download the vCard to save my contact details.

[![Preview of Prathmesh Masurkar’s profile card](https://raw.githubusercontent.com/prathmesh-pm7/About-me/main/about-me/images/profile-card-preview.jpg)](https://profile-card-hazel-omega.vercel.app/)

## How it works

- The [HTML](index.html) links directly to my portfolio, GitHub, LinkedIn, email and phone.
- [Save contact](prathmesh-masurkar.vcf) points to a standard vCard file that a contacts app can import.
- The [QR code](portfolio-qr.png) is a local image. Scanning it opens the portfolio.
- [CSS](styles.css) handles the responsive layout. The card runs without JavaScript or a build step.

## Preview and customize

Open `index.html` in a browser. Check the layout on a phone and use Tab to move through the links on desktop.

If you adapt the card, update the visible details and photo in `index.html` **and** the fields in `prathmesh-masurkar.vcf`. Changing the portfolio link also requires a new `portfolio-qr.png`. Scan it from a second device and preview the downloaded contact before publishing.
