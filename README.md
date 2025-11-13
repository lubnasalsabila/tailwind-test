# Landing Page (Tailwind CSS Version)

## 📁 Project Structure
This folder contains the **Tailwind CSS version** of the landing page.  
Each version of the project (e.g., Tailwind, Bootstrap) is organized in its own separate folder for clarity and comparison.

---

## ⚙️ Setup Instructions
1. Clone or download this repository.
2. Navigate to the `tailwind-ver/` folder.
3. Open the file `index.html` directly in your browser to view the landing page.
4. Tailwind is loaded via CDN — no build or npm setup required.

---

## 🧩 Framework Version Used
- **Tailwind CSS:** v3.4.x (via CDN)  
- **Google Fonts:** Poppins  
- **JavaScript:** Vanilla JS (for dark mode toggle & navbar menu)

---

## 🧰 Custom Configurations
- Inline Tailwind configuration using the `<script>` CDN method.  
- Custom color palette added for `primary` and `secondary`.  
- Dark mode enabled with `class` strategy.  
- Responsive navigation bar with dropdown and hamburger toggle.  
- Custom reusable components (`.btn-primary`, `.card`, `.badge-popular`).

---

## 🚧 Challenges Faced & Solutions
| Challenge | Solution |
|------------|-----------|
| Managing dark mode without a JS framework | Used a small vanilla JS snippet to toggle the `dark` class on `<html>`. |
| Keeping layout consistent across breakpoints | Leveraged Tailwind’s responsive utilities (`md:`, `lg:`) for spacing and grid. |
| Dropdown hover behavior on mobile | Added click-based dropdown logic for better UX on touch devices. |

---

## ⏱️ Time Spent on Implementation
**Approx. 2 hour 30 minutes**  
(Including design translation, dark mode setup, and responsive testing)

---

## 🧠 Author
Developed by **Siti Lubna Salsa Bila Muslimah**  
📧 [lubnasalsabilaa@gmail.com](mailto:lubnasalsabilaa@gmail.com)
