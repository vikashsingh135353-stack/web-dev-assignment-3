# 💻 Web Dev I Lab Assignment 3: Responsive Personal Portfolio Website

This project implements a one-page personal portfolio website using advanced CSS techniques to achieve a modern, responsive, and interactive layout.

## 📝 Lab Description
The objective was to design and build a responsive portfolio incorporating the following key technologies:
* **Flexbox**: Used for aligning the navigation bar (Header) and structuring the main content areas (Hero section, Footer).
* **CSS Grid**: Applied to the **Skills** section for a structured, multi-column layout.
* **Mobile-First Design**: The base CSS targets mobile screens, and media queries are used to progressively enhance the layout for tablets and desktops.
* **Relative Units**: `rem`, `em`, `vw`, and `vh` are used for scalable font sizes and consistent spacing.
* **Animations & Effects**: CSS Transitions for smooth hover effects and a CSS Keyframe Animation for the primary heading in the Hero section.
* **CSS Transforms**: Used on navigation links and buttons for subtle interactive movement (`translateY` and `scale`).

## ⚙️ Steps to View Responsive Behavior

The design uses two main breakpoints to adjust the layout:

1.  **Mobile View (Below 768px):**
    * **Hero Section:** Text and profile image stack vertically.
    * **Skills Grid:** Displays content in a single column.
2.  **Tablet View (768px - 1023px):**
    * **Hero Section:** Text and profile image display side-by-side (using `flex-direction: row`).
    * **Skills Grid:** Displays content in **two columns**.
3.  **Desktop View (1024px and above):**
    * **Skills Grid:** Displays content in **three columns** for maximum use of screen space.

To test, open the `lab3.html` file in a browser and resize the browser window, or use your browser's Developer Tools (Ctrl+Shift+I or Cmd+Option+I) to simulate different device sizes.
