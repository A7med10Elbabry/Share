# Product Requirements Document (PRD)
## Share — Quality Comes First

**Project:** Share Corporate Website  
**Type:** Static Corporate Landing Page  
**Version:** 1.0  
**Technology:** HTML5 + CSS3 Only

---

## 1. Project Overview

### 1.1 Description

Build a simple, modern, professional, and responsive single-page website for Share, a call center company.

The website's primary purpose is to introduce the company, communicate its services, establish a professional brand identity, and provide visitors with easy ways to contact the company.

The main branding message is:

**"Share — Quality Comes First"**

### 1.2 Project Objectives

- Present Share's brand identity professionally.
- Introduce the company's call center services.
- Highlight the company's commitment to quality.
- Make contacting the company easy.
- Provide a clean and modern user experience.

---

## 2. Technical Requirements

The website must be developed using:

- HTML5 for structure and content.
- CSS3 for styling, layouts, animations, and responsiveness.

### Strict Technical Constraints

- Use HTML and CSS only.
- No JavaScript.
- No React, Angular, Vue, or other frameworks.
- No backend.
- No database.
- No build tools or complicated development setup.

The website must run directly by opening `index.html` in a browser.

---

## 3. Brand Identity & Color System

The design must follow the colors extracted from the provided Share logo.

### 3.1 Color Palette

| Color | Hex Code | Usage |
|---|---|---|
| Primary Blue | #004478 | Primary brand color, buttons, highlights |
| Secondary Gray | #777777 | Headings, secondary text |
| White | #FFFFFF | Main background |
| Light Gray | #F5F6F7 | Alternate section backgrounds |
| Dark Gray | #333333 | Body text |
| Light Blue | #EAF2F8 | Subtle backgrounds and accents |

### 3.2 Design Guidelines

- Use blue as the main brand color.
- Use gray for secondary elements and supporting text.
- Use white as the dominant background.
- Maintain a clean and minimal corporate appearance.
- Avoid excessive colors and gradients.
- Use consistent spacing and typography.
- Use subtle CSS hover effects and transitions.

### 3.3 Logo

Use the provided Share logo.

Requirements:
- Display the logo in the website header.
- Maintain its original proportions.
- Do not modify its original colors.
- Ensure the logo is responsive.
- Use the logo in the footer if appropriate.

---

## 4. Website Structure

The website consists of one page with the following sections:

1. Header / Navigation
2. Hero Section
3. About Share
4. Services
5. Quality Comes First
6. Contact / Call To Action
7. Footer

---

## 5. Section Requirements

### 5.1 Header / Navigation

A simple navigation bar containing:

- Share Logo
- Home
- About
- Services
- Contact

Requirements:
- White background.
- Logo aligned to the left.
- Navigation links aligned to the right.
- Primary blue used for active links and hover effects.
- Responsive layout for mobile devices.
- Navigation links use HTML anchor links to scroll to page sections.

### 5.2 Hero Section

The first section visitors see.

**Main Headline:**

"Share — Quality Comes First"

**Supporting Text:**

"Professional Call Center Solutions That Help Your Business Grow."

**Description:**

"At Share, we provide reliable call center solutions designed to improve customer communication, support business operations, and deliver high-quality customer experiences."

**CTA Buttons:**
- Contact Us
- Explore Our Services

Design:
- Clean and modern layout.
- Prominent headline.
- Blue and gray typography.
- Professional call center-related visual.
- White or light-gray background.
- Strong visual hierarchy.

### 5.3 About Share Section

**Section Title:**
"About Share"

**Description:**

"Share is a call center company committed to delivering professional communication and customer support solutions. We help businesses manage their customer interactions efficiently through dedicated teams and quality-focused services."

Requirements:
- Short company introduction.
- Professional layout.
- Optional supporting image.
- Highlight the company's commitment to quality and customer satisfaction.

### 5.4 Services Section

**Section Title:**
"Our Services"

**Section Subtitle:**
"Complete Call Center Solutions for Your Business."

Display the company's services using clean cards.

#### Service 1: Call Reception

Receiving incoming calls and managing customer communications professionally.

#### Service 2: Sales Support

Handling sales inquiries and helping businesses communicate with potential customers.

#### Service 3: Marketing Support

Supporting marketing campaigns and managing marketing-related customer interactions.

#### Service 4: Customer Service

Handling customer inquiries, requests, and complaints while maintaining customer satisfaction.

#### Service 5: Reports & Performance Monitoring

Providing weekly and monthly reports to help businesses monitor call center performance and operations.

#### Service 6: Technical Support

Providing ongoing technical support to help ensure smooth service operations.

**Design Requirements:**
- Responsive card grid.
- Two or three columns on desktop.
- One column on mobile.
- Each card includes an icon, service title, and short description.
- Use primary blue for icons and visual accents.
- Subtle CSS hover effects.
- Consistent card dimensions and spacing.

### 5.5 Quality Comes First Section

This section reinforces the company's main brand message.

**Main Heading:**

"Quality Comes First"

**Description:**

"At Share, quality is at the heart of everything we do. We focus on delivering professional customer interactions, reliable support, and consistent service quality to help our clients build stronger relationships with their customers."

Design:
- Visually distinct section.
- Primary blue background with white text, or white background with blue accents.
- Highlight the phrase "Quality Comes First".
- Clean typography and minimal decoration.

### 5.6 Contact Section

**Section Title:**
"Let's Grow Your Business Together"

**Description:**

"Looking for reliable call center solutions? Get in touch with Share and discover how we can support your business."

**Contact Methods:**

1. Email:
   - Display the company's email address.
   - Use a `mailto:` link.

2. WhatsApp:
   - Display a WhatsApp contact button.
   - Use the official WhatsApp Click-to-Chat URL.

Requirements:
- Clear and accessible contact buttons.
- Primary blue styling.
- Hover effects.
- No backend contact form required.

### 5.7 Footer

The footer must contain:

- Share logo or company name.
- Short company tagline: "Quality Comes First".
- Email contact link.
- WhatsApp contact link.
- Navigation links to the main page sections.
- Copyright notice.

Example:

"© 2026 Share. All Rights Reserved."

Design:
- Dark blue background.
- White text.
- Gray secondary text.
- Simple and minimal layout.

---

## 6. Responsive Design Requirements

The website must work correctly across:

- Desktop computers.
- Tablets.
- Mobile phones.

### Desktop
- Horizontal navigation.
- Multi-column services grid.
- Spacious sections.

### Tablet
- Adjusted spacing and card widths.
- Flexible layouts.

### Mobile
- Compact navigation.
- Single-column service cards.
- Stacked buttons.
- Responsive logo.
- No horizontal scrolling.
- Readable typography.

Use CSS media queries to handle responsive layouts.

---

## 7. CSS & Code Quality Requirements

- Use semantic HTML5 elements.
- Use CSS Flexbox and CSS Grid where appropriate.
- Use CSS custom properties (`:root`) for the color system.
- Organize CSS into logical sections.
- Use reusable styling classes.
- Maintain consistent spacing and typography.
- Use CSS transitions for hover interactions.
- Optimize image dimensions and loading.
- Include descriptive image alt attributes.

### Suggested CSS Variables

```css
:root {
    --primary-blue: #004478;
    --secondary-gray: #777777;
    --white: #FFFFFF;
    --light-gray: #F5F6F7;
    --dark-gray: #333333;
    --light-blue: #EAF2F8;
}
```

---

## 8. Suggested Project Structure

```text
share-website/
│
├── index.html
│
├── css/
│   └── style.css
│
└── assets/
    ├── images/
    │   └── share-logo.webp
    │
    └── icons/
```

---

## 9. Out of Scope

The following features are explicitly excluded:

- Backend development.
- Database integration.
- User authentication.
- Admin dashboard.
- Contact forms requiring server-side submission.
- Careers page.
- Dynamic content management.
- JavaScript functionality.
- Complex animations.

---

## 10. Acceptance Criteria

The website is considered complete when:

1. The website contains all seven specified sections.
2. The provided Share logo is displayed correctly.
3. The visual design follows the logo's blue, gray, and white color system.
4. All navigation links scroll to the correct sections.
5. All six service cards are displayed correctly.
6. Email links open the visitor's email application.
7. WhatsApp links open the correct WhatsApp conversation.
8. The website is fully responsive.
9. The website works without JavaScript.
10. The website runs directly from the local `index.html` file.

---

## 11. Final Design Direction

The final website should communicate three important things:

**Professionalism:** Share is a professional call center company.

**Quality:** Quality Comes First is the central brand message.

**Reliability:** Share provides reliable communication and customer support services.

The overall experience should be simple, elegant, modern, and professional without unnecessary complexity.

The website should prioritize clear information, strong branding, and easy communication rather than complicated functionality.