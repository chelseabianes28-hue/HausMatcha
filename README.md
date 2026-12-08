# HausMatcha

HausMatcha is a zero-login boutique digital recipe book and custom drink builder for hot matcha lattes, iced specialty blends, and matcha baked goods.

> Status: Completed & Deployed.

## Description

HausMatcha is a web application designed for home baristas and matcha lovers who want café-quality recipes without creating an account or managing passwords. Users can browse curated Hot, Iced, and Baked matcha recipes, customize sweetness and milk bases in real time, use the Matcha For You builder to craft bespoke drinks based on ingredients they already have in their house, and share their exact creations via URL query links or downloadable café receipt tickets.

## Features

### Menu & Recipe Customizer

* Browse curated recipes across **Hot Matcha**, **Iced Matcha**, and **Baked Matcha** (Matcha Banana Pudding, Molten Matcha Lava Cake, White Choc Chunk Cookies)
* Adjust sweetness levels (`0%` to `150%`) with automatic sweetener measurement recalculation
* Switch milk and liquid bases (Oat, Whole, Soy, Almond, or Coconut Water) and add custom preparation twists
* Zero-login experience—no registration or database required

### Matcha For You (Bespoke Builder & Pantry Matcher)

* Select temperature (**Hot** or **Iced**), milk/liquid base, sweetness level, and custom drink name
* Check off available kitchen ingredients in the **In Your House** pantry panel to highlight matching add-ons (Vanilla Sweet Cream Foam, Dirty Espresso Shot, Ube Halaya Swirl, Dark Choco Swirl, Strawberry Purée, and more)
* Auto-generate step-by-step preparation instructions tailored to your chosen add-ons

### Shareable Links & Receipt Generator

* **URL-Encoded Recipe Sharing:** Automatically syncs custom drink settings into the browser URL (`?mode=foryou&fyTemp=Iced...`) so shared links load the exact customization on any device
* **Downloadable Café Receipt:** Renders a live retro café ticket using HTML5 Canvas that exports as a crisp `.png` image for social sharing

## Installation Instructions

Requirements: [XAMPP](https://www.apachefriends.org/) (Apache) and [Git](https://git-scm.com/).

1. Start XAMPP and run **Apache**.
2. Clone the repository into the XAMPP `htdocs` folder:

   ```bash
   cd C:\xampp\htdocs
   git clone [https://github.com/chelseabianes28-hue/hausmatcha.git](https://github.com/chelseabianes28-hue/hausmatcha.git)

### Live Demo


### Developers

Chelsea Enya Sophia A. Bianes: sole developer (design, front-end, interactive canvas, and deployment)
