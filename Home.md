![A17 Behaviors](https://raw.githubusercontent.com/area17/a17-behaviors/refs/heads/main/logo.png)

&nbsp;

**A17 Behaviors** is a lightweight JavaScript framework designed to seamlessly attach behaviors — such as interactions, event listeners, and DOM manipulations — to HTML elements using declarative `data-behavior` attributes.

It helps keep your JavaScript modular, discoverable, and maintainable by clearly showing which behaviors apply to each DOM node.

---

## 🚀 Key Features

- **Declarative Binding** — Attach behaviors directly in HTML using `data-behavior`
- **Lazy Initialization** — Defer behavior activation with `data-behavior-lazy`
- **Dynamic Behavior Loading** — Load only what's needed with Vite or Webpack
- **Modular Architecture** — Separate your JS behaviors into clean, reusable components
- **Automatic Management** — Observes the DOM for changes and initializes/destroys behaviors
- **Lifecycle Hooks** — Useful hooks like `init`, `destroy`, `resized`, `mediaQueryUpdated`, `intersectionIn`, and `intersectionOut`
- **Tiny Footprint** — Only ~4KB gzipped, written in fast Vanilla JS

---

## 📚 Documentation Overview

- 👉 [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started) — Set up and use A17 Behaviors in your project
- 🧠 [Core Concepts](https://github.com/area17/a17-behaviors/wiki/Core-Concepts) — Learn how behaviors are created, managed, and extended
- ⚙️ [Setup](https://github.com/area17/a17-behaviors/wiki/Setup) — required CSS, importing multiple behaviors, lazy initializing, dynamic imports, and bundler integration
- 🛠️ [Building JS files with A17 Behaviors](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors)
  - [Webpack](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors#Webpack-setup)
    - [Dynamic behaviors with Vite](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors#Dynamicbehaviors-with-Vite)
  - [Vite](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors#Vite-setup)
    - [Dynamic behaviors with Webpack](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors#Dynamic-behaviors-with-Webpack)
- 📖 [Anatomy of a behavior](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior)
- 🤝 [Contributing](https://github.com/area17/a17-behaviors/wiki/Contributing) — How to contribute and report issues
