## Abstract

2.1.1 All interactive elements within the web application, such as buttons, links, and form controls, modal openers, dropdown menus shall comply with the [WAI-ARIA 1.2 Standards](https://www.w3.org/TR/wai-aria-1.2/).

## Goal

The goal of this requirement is to ensure that all interactive elements within the web application, such as buttons, links, and form controls, modal openers, dropdown menus, are accessible to users with disabilities. This includes ensuring that the elements are properly labeled, have appropriate keyboard and mouse interactions, and are navigable using assistive technologies.

Labeling an interactive elements is important for accessibility. It helps users understand what action will occur when they interact with the element. For example, a button with the label "Start Quiz" is more understandable to users than a button with no label.

## Use Cases

### Quiz

- Search by quiz name (input field)
- Filter by quiz type (radio button)
- Take Quiz (button)

### Forum

- Open a forum page (card as a button)
- Bookmark a forum (button)

## Requirements

- No interactive elements are simple <div> elements. They must be converted to or wrapped within a <button> or <a> element.
- Any interactive element that switches between states must have a visible label that describes the state.
- Any interactive element 
