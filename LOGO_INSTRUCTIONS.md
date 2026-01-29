# Adding Your Logo

To add your logo to the landing page:

1. Place your logo file in this `public` folder (recommended formats: PNG, SVG, or JPG)
2. Update `src/App.jsx` and replace the logo placeholder section:

**Find this section:**
```jsx
<div className="logo-placeholder">
  <svg width="120" height="120" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
    {/* SVG content */}
  </svg>
</div>
```

**Replace with:**
```jsx
<div className="logo-placeholder">
  <img src="/your-logo-filename.png" alt="Royal Chai Logo" style={{ width: '100%', height: '100%', objectFit: 'contain' }} />
</div>
```

3. Adjust the `logo-placeholder` CSS in `src/App.css` if needed to better fit your logo design.

