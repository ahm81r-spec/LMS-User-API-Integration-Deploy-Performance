# Performance & Lighthouse Audit Report

## Audit Overview

- **Route:** `https://lms-user-api-integration-deploy-performance.netlify.app/`
- **User Action:** First Load of the website (Logout)
- **First Commit:** `bdaa845e7ec96fa2c7031c189bfdfd1b838f3b2a`
- **Browser Version:** Chrome 159.0.8154.107 (Official Build) (64-bit) (cohort: 159.0.8154.107 Rollout)

---

## Device Profile

- **OS:** Windows 10 Version 22H2 (Build 19045.6466)
- **Processor:** Intel(R) Core(TM) i3-7020U CPU @ 2.30GHz
- **Installed RAM:** 12.0 GB (11.8 GB usable)
- **Storage:** 238 GB SSD NVMe V-GEN09HG25HS256
- **Graphics Card:** Intel(R) HD Graphics 620 (128 MB)

---

## Audit Setup

- **Mode:** Navigation
- **Device:** Mobile and Desktop
- **Categories:** Performance, Accessibility, Best Practices, SEO

## Report

- **SEO:** SEO score in both mobile and desktop is 91, in Lighthouse Audit Report there is a suggestion to [add meta description](before/seoBefore.PNG) to the html file, meta description can act as a mini pitch for your website, and in class there is a mention of robots.txt and sitemap.xml for easier website crawling, so for the improvement of the SEO all three added to the project.
- **SEO Commit:**
  - e255bc873a7c707070f0e2965368bcf4533788ed.
  - 3ad14281fb978388aedf98016ad154028ba40845.
- **SEO Report:** Both robots.txt and sitemap.xml add 1 point to the SEO score, and with the addition of meta description in the html file, the score become 100.

- **Accessibility:** Accessibility score in both mobile and desktop is 98, in Lighthouse Audit Report there is a suggestion to [change h3](before/acces.PNG) in card used in content to h2, this is to make navigate the page using assistive technologies becomes much easier.
- **Accessibility Commit:**
  - e58d4ba5ad25fa1a09d9a00fc1b7c1ce6b51b07e
- **Accessibility Report:** With the change from header 3 to header 2 for proper heading order, the score become 100.

- **Performance:** Performance score from three lighthouse report in mobile is 93, 88, 87 and in desktop is 99, 99, 97, in Lighthouse Audit Report there is a suggestion to change the hero image's file type and [resize](before/resize.PNG) the image for reducing the percieved load time of the page and LCP, another suggestion is to set [fetchpriority to high](before/fetchHigh.PNG) for optimizing the LCP, in class there is a mention of using webp as a better image type for a hero image and adding height and width to an image for preventing layout shifts (better CLS score). In the lighthouse report there is a mention of render-blocking request from google fonts, because using link is faster than import when using google fonts, so the method being changed from import in css to link in html.
- **Performance Commit:**
  - f265439216688edd7e6b7cfc14dc59c55fa7c6b1
  - 85677ed9ccc7a4666af2ecca421c86b046d99a2a
  - 724f4236b58df1de89c106697a643c03cc882ffe
  - 1eb401e1bb87cc9c553ee241a8015ddf400c9572
  - 754fdd535c692c8298f5e19d5aa79b32b2bf6809

- **Performance Report:** With the changes from above, the score from three lighthouse report for mobile becomes 97, 93, 93 and on the desktop it became 100, 100, 99.

## Table Before

| Run       | Performance | LCP (s) | CLS   | TBT (ms) | Accessibility | SEO | files                                                 |
| --------- | ----------- | ------- | ----- | -------- | ------------- | --- | ----------------------------------------------------- |
| desktop-1 | 99          | 0.8     | 0.009 | 20       | 98            | 91  | [Desktop Before-1](before/desktop/firstDesktop.json)  |
| desktop-2 | 99          | 0.9     | 0.012 | 0        | 98            | 91  | [Desktop Before-2](before/desktop/secondDesktop.json) |
| desktop-3 | 97          | 1.2     | 0.01  | 0        | 98            | 91  | [Desktop Before-3](before/desktop/thirdDesktop.json)  |
| Median    | 99          | 0.9     | 0.01  | 0        | 98            | 91  |

| Run      | Performance | LCP (s) | CLS   | TBT (ms) | Accessibility | SEO | files                                              |
| -------- | ----------- | ------- | ----- | -------- | ------------- | --- | -------------------------------------------------- |
| Mobile-1 | 93          | 2.8     | 0.003 | 170      | 98            | 91  | [Mobile Before-1](before/mobile/firstMobile.json)  |
| Mobile-2 | 88          | 3.6     | 0.003 | 180      | 98            | 91  | [Mobile Before-2](before/mobile/secondMobile.json) |
| Mobile-3 | 87          | 3.5     | 0.003 | 200      | 98            | 91  | [Mobile Before-3](before/mobile/thirdMobile.json)  |
| Median   | 88          | 3.5     | 0.003 | 180      | 98            | 91  |

## Table After

| Run               | Performance | LCP (s) | CLS    | TBT (ms) | Accessibility | SEO | files                                                    |
| ----------------- | ----------- | ------- | ------ | -------- | ------------- | --- | -------------------------------------------------------- |
| desktop-1         | 100         | 0.8     | 0.013  | 10       | 100           | 100 | [Desktop After-1](after/desktop/firstDesktopAfter.json)  |
| desktop-2         | 100         | 0.8     | 0.013  | 0        | 100           | 100 | [Desktop After-2](after/desktop/secondDesktopAfter.json) |
| desktop-3         | 99          | 0.7     | 0.008  | 0        | 100           | 100 | [Desktop After-3](after/desktop/thirdDesktopAfter.json)  |
| Median            | 100         | 0.8     | 0.013  | 0        | 100           | 100 |
| Median difference | 1           | 0.1     | -0.003 | 0        | 2             | 9   |

| Run               | Performance | LCP (s) | CLS   | TBT (ms) | Accessibility | SEO | files                                                 |
| ----------------- | ----------- | ------- | ----- | -------- | ------------- | --- | ----------------------------------------------------- |
| Mobile-1          | 97          | 2.2     | 0.005 | 120      | 100           | 100 | [Mobile After-1](after/mobile/firstMobileAfter.json)  |
| Mobile-2          | 93          | 2.6     | 0.003 | 190      | 100           | 100 | [Mobile After-2](after/mobile/secondMobileAfter.json) |
| Mobile-3          | 93          | 2.6     | 0.003 | 200      | 100           | 100 | [Mobile After-3](after/mobile/thirdMobileAfter.json)  |
| Median            | 93          | 2.6     | 0.003 | 190      | 100           | 100 |
| Median difference | 5           | 0.9     | 0     | -10      | 2             | 9   |

There is improvement in Accessibility, SEO, and overall score of performance, with decline in CLS for desktop and TBT for Mobile.

This Project url : https://lms-user-api-integration-deploy-performance.netlify.app/

This project is a web performance improvement from the previous project, so the url for the project before the improvement can be accessed with https://lms-user-api-integration-deploy.netlify.app/

- To access GUI for Lighthouse Audit Report:
  - Download the json files.
  - Open Chrome Browser.
  - Open A New Tab and press f12.
  - Drag and drop the json file.
