- **[Home](https://github.com/area17/a17-behaviors/wiki/)**
  - [Why use it?](https://github.com/area17/a17-behaviors/wiki/#why-use-it)
  - [The core idea](https://github.com/area17/a17-behaviors/wiki/#the-core-idea)
  - [Start here](https://github.com/area17/a17-behaviors/wiki/#start-here)

- **[Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started)**
  - [Install the package](https://github.com/area17/a17-behaviors/wiki/Getting-Started#1-install-the-package)
  - [Add a behavior to your markup](https://github.com/area17/a17-behaviors/wiki/Getting-Started#2-add-a-behavior-to-your-markup)
  - [Create the behavior module](https://github.com/area17/a17-behaviors/wiki/Getting-Started#3-create-the-behavior-module)
  - [Register behaviors in your application entry](https://github.com/area17/a17-behaviors/wiki/Getting-Started#4-register-behaviors-in-your-application-entry)

- **[Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)**
  - [Basic shape](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior#basic-shape)
  - [`createBehavior()`](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior#createbehavior)
  - [Options from data attributes](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior#options-from-data-attributes)
  - [Scoped child selectors](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior#scoped-child-selectors)
  - [Preferred event binding](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior#preferred-event-binding)
  - [Lifecycle methods](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior#lifecycle-methods)

- **[Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)**
  - [`init(behaviors, options)`](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors#initbehaviors-options)
  - [`add(...)`](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors#add)
  - [`scan(node?)`](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors#scannode)
  - [`initBehavior(name, node, config?)`](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors#initbehaviorname-node-config)
  - [Lazy behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors#lazy-behaviors)
  - [Debugging in development](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors#debugging-in-development)

- **[API Reference](https://github.com/area17/a17-behaviors/wiki/API-Reference)**
  - [`createBehavior(name, methods, lifecycle)`](https://github.com/area17/a17-behaviors/wiki/API-Reference#createbehaviorname-methods-lifecycle)
  - [Behavior instance API](https://github.com/area17/a17-behaviors/wiki/API-Reference#behavior-instance-api)
  - [`extendBehavior(behavior, name, methods, lifecycle)`](https://github.com/area17/a17-behaviors/wiki/API-Reference#extendbehaviorbehavior-name-methods-lifecycle)
  - [`manageBehaviors.init(behaviors, options)`](https://github.com/area17/a17-behaviors/wiki/API-Reference#managebehaviorsinitbehaviors-options)
  - [`manageBehaviors.add(...)`](https://github.com/area17/a17-behaviors/wiki/API-Reference#managebehaviorsadd)
  - [`manageBehaviors.scan(node?)`](https://github.com/area17/a17-behaviors/wiki/API-Reference#managebehaviorsscannode)
  - [`manageBehaviors.initBehavior(name, node, config?)`](https://github.com/area17/a17-behaviors/wiki/API-Reference#managebehaviorsinitbehaviorname-node-config)
  - [Development-only helpers](https://github.com/area17/a17-behaviors/wiki/API-Reference#development-only-helpers)

- **[Core Concepts](https://github.com/area17/a17-behaviors/wiki/Core-Concepts)**
  - [Background](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#background)
  - [Goals](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#goals)
  - [Core pieces](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#core-pieces)
  - [The mental model](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#the-mental-model)
  - [How the runtime works](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#how-the-runtime-works)
  - [Types of behavior](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#types-of-behavior)
  - [Why this pattern works well](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#why-this-pattern-works-well)
  - [Dependencies](https://github.com/area17/a17-behaviors/wiki/Core-Concepts#dependencies)

- **[Setup](https://github.com/area17/a17-behaviors/wiki/Setup)**
  - [Required CSS](https://github.com/area17/a17-behaviors/wiki/Setup#required-css)
  - [Application entry](https://github.com/area17/a17-behaviors/wiki/Setup#application-entry)
  - [Organizing behavior imports](https://github.com/area17/a17-behaviors/wiki/Setup#organizing-behavior-imports)
  - [Exposing `manageBehaviors` globally](https://github.com/area17/a17-behaviors/wiki/Setup#exposing-managebehaviors-globally)
  - [No critical behaviors](https://github.com/area17/a17-behaviors/wiki/Setup#no-critical-behaviors)

- **[Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging)**
  - [Expose `manageBehaviors`](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging#expose-managebehaviors)
  - [What becomes available](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging#what-becomes-available)
  - [Example](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging#example)

- **[Vite and Webpack Setup](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup)**
  - [Development vs production](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup#development-vs-production)
  - [Vite](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup#vite)
  - [Dynamic behavior loading with Vite](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup#dynamic-behavior-loading-with-vite)
  - [Webpack](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup#webpack)
  - [Dynamic behavior loading with Webpack](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup#dynamic-behavior-loading-with-webpack)

- **[Anatomy of a behavior](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior)**
  - [Behavior collections](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#behavior-collections)
  - [`.on()` and `.off()`](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#on-and-off)
  - [Sub behaviors](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#%EF%B8%8F-sub-behaviors)
  - [Lazy behaviors](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#lazy-behaviors)
  - [Lazy behavior media scoping](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#lazy-behavior-media-scoping)
  - [Media scoping](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#media-scoping)

- **[Extending a behavior](https://github.com/area17/a17-behaviors/wiki/Extending-a-behavior)**

- **[More examples](https://github.com/area17/a17-behaviors/wiki/More-examples)**

- **[Contributing](https://github.com/area17/a17-behaviors/wiki/Contributing)**
  - [Before you start](https://github.com/area17/a17-behaviors/wiki/Contributing#before-you-start)
  - [Contribution flow](https://github.com/area17/a17-behaviors/wiki/Contributing#contribution-flow)
  - [Pull request expectations](https://github.com/area17/a17-behaviors/wiki/Contributing#pull-request-expectations)
  - [Code style](https://github.com/area17/a17-behaviors/wiki/Contributing#code-style)
  - [Code of conduct](https://github.com/area17/a17-behaviors/wiki/Contributing#code-of-conduct)
