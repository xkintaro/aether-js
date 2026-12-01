<a href="README.md">
  <img src="https://img.shields.io/badge/Language-English-blue?style=flat-square&logo=google-translate&logoColor=white" alt="English">
</a>
<a href="README-TR.md">
  <img src="https://img.shields.io/badge/Language-Türkçe-red?style=flat-square&logo=google-translate&logoColor=white" alt="Türkçe">
</a>

  <br />
  <br />

<div align="center">
  <img src="logo.png" width="120" height="120" />
  <br />
  <br />

  <p>
     A headless JavaScript library for accessible UI interactions with HTML attributes.
  </p>

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

  <p>
    <a href="#demo">Demo</a> •
    <a href="#about">About</a> •
    <a href="#features">Features</a> •
    <a href="#tech">Tech</a> •
    <a href="#setup">Setup</a> •
    <a href="#license">License</a>
  </p>

  <br />
  <br />
</div>

## <a id="demo"></a> 📷 Demo

- [https://xkintaro.github.io/aether-js-documentation/en/documentation.html](https://xkintaro.github.io/aether-js-documentation/en/documentation.html)

## <a id="about"></a> 📋 About

**Aether JS** is a headless, utility-first JavaScript library that controls UI interactions. You can build accessible modals, dropdowns, tabs and accordions with only `data-aether-*` attributes in your HTML, without writing any JavaScript.

The library only manages the state and leaves the styling completely to you, so it works well with Tailwind CSS and similar frameworks. It has no dependencies and comes as a single `aether.js` file. The documentation site above explains every attribute with live examples in English and Turkish.

## <a id="features"></a> ✨ Features

- **Components**: Build modals, dropdowns, tabs and accordions, including nested ones.
- **Accessibility**: ARIA attributes are updated automatically, and tabs and accordions can be used with the arrow, Home and End keys.
- **Focus trap and autofocus**: Keep the focus inside an open modal and move it to the element you choose.
- **Closing behavior**: Close the last opened element with Escape or by clicking outside of it.
- **Scroll lock**: Lock the page scroll while a modal is open without the layout shifting.
- **URL sync**: Keep the open element in the URL so it opens again on refresh and closes with the back button.
- **Active classes**: Choose the classes that are added when an element is open and when it is closed.
- **Theme switching**: Switch between light and dark themes, remember the choice and follow the system theme.
- **Dynamic content**: Elements added to the page later are detected automatically.
- **Events**: Listen to events such as `aether:open`, `aether:close` and `aether:tab-change`.

## <a id="tech"></a> 🛠️ Tech

- `JavaScript`: attribute based interactions such as modals, scroll lock and focus trap

## <a id="setup"></a> 🚀 Setup

### Step-by-Step Installation

1. **Add the library**

   Download the `aether.js` file to your project and include it in your page.

   ```html
   <script src="/assets/js/aether.js"></script>
   ```

2. **Initialize the library**

   To use the default settings, add the `data-aether-auto` attribute to the `body` tag.

   ```html
   <body data-aether-auto>
   ```

   To change the settings, leave out `data-aether-auto` and call `AetherUI.init()` after the script file.

   ```html
   <script>
     AetherUI.init({
       prefix: "aether",
       hiddenClass: "hidden",
       blockScrollClass: "overflow-hidden",
       themeStorageKey: "theme",
       syncUrl: true,
       debug: false,
     });
   </script>
   ```

3. **Create a component**

   ```html
   <button data-aether-trigger="ui-control" data-aether-target="my-modal">
     Open
   </button>

   <div id="my-modal" class="hidden" data-aether-scroll-lock data-aether-focus-trap>
     <p>Hello from Aether JS.</p>
     <button data-aether-trigger="ui-control" data-aether-target="my-modal" data-aether-action="close">
       Close
     </button>
   </div>
   ```

See the [documentation](https://xkintaro.github.io/aether-js-documentation/en/documentation.html) for all attributes and components.

## <a id="license"></a> 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

#

<p align="center">
  <sub>❤️ Mustafa TAŞAL (kintaro)</sub>
</p>
