# Page Template: Contact

## Overview
This document defines the structure, content rules and SEO requirements for the Contact page. Its only goal is to make contacting the business easy. It relies on links that open an app: email, phone, WhatsApp, booking and maps. Add a contact form only if the brief says where it is sent, because HTML alone cannot deliver a form.

---

## Page Structure

#### 1. Hero
- One H1 that invites contact and names the business. Example: "Contact Green Yard Co. in Denver"
- 1 or 2 sentences on what happens after they get in touch, including the usual reply time if provided

#### 2. Main contact method
- The preferred method from the brief, as the largest button on the page
- The label says what happens: "Call us", "Write on WhatsApp", "Send an email", "Book a time"
- If no preference was given, use the method that fits the visitor action in the brief

#### 3. Other ways to reach us
- Every other method provided, with its value visible as text as well as linked
- Links to every social network in the brief go here, each with its name as the link text or in its `aria-label`

#### 4. Location and hours (only if provided)
- Address only if the brief says to show it, with a "Get directions" link. No embedded map unless the client asks for one, because it slows the page down
- Opening hours as a simple table or list
- Parking or access notes
- If there is no public address, state the area served

#### 5. Before you contact us (only if provided)
- Up to 3 common questions, or what to have ready

---

## One-page website
Use sections 2 to 4 under one H2, as the last section, with no H1. It replaces the closing CTA.

---

## SEO Checklist for Contact Page

- [ ] Exactly one H1
- [ ] Title of 50 to 60 characters with the business name, and the location if there is one
- [ ] Description of 150 to 160 characters mentioning the preferred contact method
- [ ] Every contact detail matches the brief exactly, and its link works (`tel:`, `mailto:`, `https://wa.me/`)
- [ ] Name, address and phone match the footer
- [ ] At least one link to another page in the content
- [ ] Canonical tag is present
- [ ] Open Graph tags are present
