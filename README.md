# Callalilycreative
Beginning with Week 5 assignment and building on this weekly

Calla Lily Creative: A personal creative portfolio showcasing visual, audio, and written work. 

Deliverables for mtm1511 Week 5 assignment:
site map
mobile homepage wireframe
desktop homepage wireframe
semantic html skeleton for homepage

Site structure:
Home
Visual
Audio
Writing
About
Contact
-- each of these will be accessible through the main nav


SITE MAP for Week 5 Assignment:

Calla Lily Creative
|
|----home
|
|--------Visual (visual.html)
--------Audio (audio.html)
--------Writing (writing.html)
--------About (about.html)
--------Contact (contact.html)

I hope this makes sense written like that. 


To view the homepage HTML skeleton, this is the link [https://callalilyb.github.io/Callalilycreative/] 

Mtm1511 Week 6 Assignment:
Skip link created and tested: yes
Contrast ratios: yes
    there is no css here, so I ran the contrast check on the standard browser colours, regular text, unvisited links, and visited links. Each passes contrast ratio check. This assumes Chrome is using standard default colours. 
Lighthouse accessibility audit: first score 94/100
    "Touch targets do not have sufficient size or spacing."
    This requires a bit of CSS to add padding
    style tag added in 'head' with padding. Used ChatGPT to reccommend and it suggested an inline-block as well. 
Lighthouse audit #2: 100/100!


=====Activity Log=====

 /* nov. 3rd i've added card image for project 01. 02 and 03 not done yet. */

 /* Nov. 4th. I am working on adding more pages and styling them.  */

Nov. 5. Today I want to make sure that the styling between all the pagees is consistent. Working in css.

updated css classes in visual.html so that all 3 portfolio pages are consistent.

Adding a field in the contact form for phone number (optional)

Also styling the 'creative services' table in contact page.

Nov. 6-7 Final html, css, Lighthouse, responsive checks

Site width at 375: looks good on all pages! no awkward spacing or text-wrap.

No warnings, no errors for contact.html on W3 check
no warnings, no errors for tyles.css
about.html: good
visual.html: good
audio.html: fixed typo, then passed
writing.html: good
index.html: good

Lighthouse test: 100 score! 



Nov. 16 Week 10 SEO Assignment

updated head section on audio and visual page to include meta descriptions

html checker
audio.html: no errors no warnings
visual.html: no errors no warnings

Week 10 Accessible keyboard focus
Give all interactive elements a visible focus indicator

skip-link: focus-visible works in chrome!

Lighthouse test: accessibility, Desktop - 100 score!

axe report: 0 total issues yay!


Nov. 21 Working on Week 11 Assignment

Lighthouse SEO test score: 91/100
Flagged issue: Document does not have a meta description. 
Added meta tag in title of index.html to fix this. 

Open Graph requirement
og:title identifies Portfolio
og:description summarizes the content in Portfolio
og:image displays a preview image
og:url identifies published homepage
og:type classifies this page as a website

Note that og":image url is planned. It's not going to work until i get an image in here and name it og-preview.jpg.
- preview image has been created in Photo Shop.

In the Head of my index.html, I wrote the JSON-LD structured data using the Schema.org ProfilePage type. It introduces me, my profile, my creative work.

Schema Markup Validator used to copy paste index.html file and run test. 
0 warnings, 0 errors!

Adding 2 contextual internal links: one for magazine cover and the other for audio doc.
These work because they both appear in the main page content. they also both use descriptive text rather than generic phrases like "click here"

Checking for orphan pages. The two context links in my cards on the homepage are working well, linking to the correct pages. All links in the navigation bar working as well.

Second lighthouse check in dev tools after working on Week 11 SEO requirements
SEO and Desktop selected. score: 100/100
(compared to 91/100 when I started)

##SCREENSHOTS FOR WEEK 11 ASSIGNMENT

![schema validator screenshot](images/screenshots/schema-Validator_CallaLilyCreative.jpg)

![Lighthouse SEO check 1](images/screenshots/SEO-check_CallaLilyCreative.jpg)

![Lighthouse SEO check 2](images/screenshots/SEO-check-2_CallaLilyCreative.jpg) 

I used chatgpt to figure out how to put these screenshots here in my Readme file. I hope it works, but if not, the required screenshots are in the images>screenshots folder of my code. 


<!-- Nov. 22 working on Week 11 CSS -->

replacing repeating properties with custom variable properties
0.75rem is now var(--space-xs)
1rem is now var(--space-sm)
1.5rem is now var(--space-md)
2rem is now var(--space-lg)
3rem is now var(--space-xl)

 ==Nov. 23 activity for week 11 assignment==

 Creating a component variant using CSS variable overrides:
 update .featured article rule
 create highlighted card variant, then apply in html
 check the results

 chatgpt used here to create a sort of check list for this step

Adding an automatic dark mode:
override colour tokens without duplicating component rules
--tested on browswer: looks good! I would like to make the textlinks a different colour, though. Right now they are purple. I think red would be nice to match the current colour palette. 

WebAim contrast verification:
#FFFFFF and #111111 contrast score 18.88:1
#FFFFFF and #242424 score: 15.52:1
#FF6B6B and #111111 score: 6.8:1
#FF6B6B and #242424 score: 5.59:1
#CCCCCC and #111111 score: 11.75:1

Rewrite one component with minimum three related rules as a single nested block using ampersand &.

Fed styles.css through chatgpt to highlight typos

W3C CSS validation:
styles.css
parse error in :root, highlighting ---color-text: #111111 there are three hyphens. Line 22.
Typo fixed, no more errors found! green light.

=====SCREENSHOT FOR WEEK 12 ASSIGNMENT===== 
! [HTML validator screenshot](images/screenshots/week12-check.jpg)


=====WEEK 12 WRITTEN SELF-AUDIT=====

Squint test: The large hero heading immediately attracts attention and establishes a clear focal point. However, the active and previously visited navigation links shared the same red colour, which made it difficult to distinguish the current page.

Contrast: The limited red, black, and white colour palette creates strong and clear contrast. The accent colour effectively emphasizes important content, however at first its use in the navigation was inconsistent and confusing.

Alignment: This website generally uses left-aligned content, however the left edge of the website name in the header appears a bit misaligned with the hero heading and intro text.

Proximity: There is a fair amount of empty space between the navigation and hero content. Although this whitespace contributes to the minimal editorial aesthetic, I will consider if I could make the spacing more intentional.

Summary of fixes:
==Correct the red nav links so that only the current page is highlighted when idle. (hierarchy)
==Align the header branding with the hero content (alignment)
==Assess and consider reducing the vertical whitespace in the hero section.


====WEEK 12 WEB STYLES=====

For this week in Web Styles, my main focus was consolidatinga all of my spacing, text, colour rules etc. I also played a bit with the alignment on my home page and interior pages, before settling on what I have now which suits the creative direction I would like for the site. 

! [week12-screenshot] (images/screenshots/week12-screenshot.jpg)
! [alignment-about-before] (images/screenshots/alignment-about-before.jpg)

In these screenshots here, you can see how the alignment looked throughout this process. You can see that it is very wide. 
While playhing around with the alignment rules, I noticed that the featured cards on my homepage were very large and stacked vertically, which was not what I wanted at all. I realized that it was due to a nesting error in my nav rule and fixed it, so now the cards are smaller and placed in 3 columns as I originally intended. 

Reduced motion test: I turned the reduced motion setting ON on my macbook and tested. At first it did not work, but there was just a typo. Fixed the typo and the featured cards no longer lift when hovered-on. The shadow is still there. Tab-clicking through the links works

Week 13 Css Validator check: no errors, no warnings

========WEEK 13 WEB COMPONENTS=========

HTML check for audio.html

warning 1: typo, duplicate closing tag. Fixed.

warning 2: setting both allow scripts and allow same origin is not recommended because it effectively enables an embedded page to break out of all sandboxing. 

Q: Do i need to worry about this?

about.html audit: no errors or warnings
contact.html audit: no errors no warnings
visual.html audit: no errors no warnings
writing.html audit: no errors no warnings

=======                      ======
======= CSS FINAL REFLECTION ======
=======                      =======

In developing this personal portfolio website, my intention was to create an online space with a minimalist, editorial aesthetic that would emphasize the creative work itself more than anything, with a cohesive and modern interface. I wanted the site to feel contemp;orary and engaging, without compromising readability, functionality, or accessibility. I achieved this through a very restrained colour palette, bold typography, generous negative space, and a consistent visual hierarchy across all the internal pages.

One of the most significant improvements to my website since the midterm was the development of CSS custom properties. Establishing a consistent system for colour, typography, spacing, and transitions allowed me to really approach working on the website with a cohesive design system, rather than a collection of individually-styled pages. I appreciated how semantic colour variables allowed me to create a dark mode theme without duplicating my existing component styles.

Throughout this process, I made several adjustments based on visual evaluation and creative direction, accessibility testing and troubleshooting feedback. For example, I darkened my original red accent colour to improve contrast while maintaining the website/brand's visual identity. I also continuously refined the spacing and alignment to create more visual cohesion. During final testing I noticed that the navigation did not clearly communicate which page the user was visiting, as I had intended. I resolved this by correcting my CSS selectors and introducing a combination of both colour and font weight, ensuring that the distinction did not rely on colour alone, for accessibility purpose.

I also wanted motion to complement the editorial and minimalist aesthetic without becoming distracting. I introduced very subtle transitions and transform-based hover effects that will still respect users' reduced-motion settings. 

My final testing involved responsive browser emulation, where I tested the site on my mobile device, as well as on the computer with 5 different viewport sizes. I tested for keyyboard navigation, light and dark mode, 200% browswer zoom and reduced-motion. I also confirmed the availability of captions on my embedded documentary in the Audio page. My final CSS validation on VS Code and on W3C returned no errors or warnings. 

In reflecting, this project has encouraged me to consider accessibility and aesthetics as complementaray aspects of web design reather than competing priorities. Further, my understanding of CSS has developed incredibly throughout this semester, from beginning with absolutely no experience or background knowledte whatsoever. I believe that I also managed to use online resources and AI to really learn effectively outside of class hours, too, which has been really neat. A notable area of learning for me has been in learning how intentional, reusable styling decisions can not only improve the visual experience and development of a website, but the maintenance of a website as well.

---Manual Accessibility and responsive testing---
Responsive layout (Chrome DevTools, 320-1440px): PASS
Real-device testing (physical mobile phone): PASS
Colour contrast (phone and laptop): PASS
Keyboard accessibility, navigation across all pages (laptop): PASS
Zoom and scaling (200% zoom on laptop across all pages): PASS
Reduced motion (DevTools, enabled/disabled): PASS
Touch targets (mobile): PASS
Video captions (mobile and desktop): PASS
CSS validation (VS Code and W3C CSS Validator): 0 errors, 0 warnings

-------Dec. 18: Working on Web Components final--------

Addressing instructor feedback on the POST method in my contact form:

    The contact form uses the POST method because it is supposed to submit user-provided information, rather than retrieve existing content. POST sends form data in the request body, rather than appending it to the URL as query.

    The form shows semantic html, accessible labels, appropriate input types, and native form validation. Upon researching a bit, I learned that GitHub provides 'static' hosting, which means that a separate service would be required to receive and process the form submissions; this is a current limitation of my contact form at the moment that does inhibit its very functionality.


    