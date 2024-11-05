# Standards: SVG 2 Accessibility Standards

## Abstract

2.1.1 All SVG images within the web application shall comply with [SVG 2 Standards](https://www.w3.org/TR/SVG2/) to ensure they are accessible, especially for users relying on assistive technologies. SVGs should include descriptive information and follow best practices for accessible implementation.

The abstract applies to inline SVG but it's better to keep it consistent with the external SVG's loaded asynchronously as `<img>` source.

## Goal

The goal of this requirement is to ensure that SVG images in the web application are accessible to all users, including those with disabilities. This includes clear labeling, descriptions, and integration with the document’s accessibility tree. SVG images should have appropriate keyboard navigation, descriptions, and should not be directly used as interactive elements but should be wrapped within accessible elements such as `<button>` or `<a>`.

Using descriptive attributes like `<title>` and `<desc>` is important for accessibility, as they provide context and understanding for the SVG content. For example, a `<title>` with text like "Application Logo" helps users understand what the image represents.

SVGs should not be relied upon for interactive roles, such as buttons, as they do not natively support keyboard accessibility. Instead, SVGs should be wrapped with an accessible interactive element, such as a button, that includes ARIA roles as needed.

## SVG-Specific Guidelines

- Avoid using SVG filters unless absolutely necessary, as they can be computationally expensive.
- Ensure SVGs contain only vector data without raster images, as raster images cannot scale properly and may hinder accessibility.
- Each SVG image should be wrapped in a `<figure>` element or marked with `aria-hidden="true"` if purely decorative.
- Avoid using SVGs directly as clickable elements. Instead, wrap them with a `<button>` or `<a>` element.

## Relevant Tags

**Relevant Tags**

*   `<svg>` : Defines the SVG container element.
*   `<title>` : Provides a text description for the SVG that assistive technologies can interpret.
*   `<desc>` : Adds a more detailed description for the SVG, often used for complex images.
*   `<use>` : Reuses a defined SVG element within the document.
*   `<g>` : Groups SVG elements together for accessibility grouping.
*   `<path>` : Draws shapes and paths within the SVG.
*   `<circle>` : Draws a circle within the SVG.
*   `<rect>` : Draws a rectangle within the SVG.
*   `<line>` : Draws a straight line within the SVG.
*   `<ellipse>` : Draws an ellipse within the SVG.
*   `<polygon>` : Draws a shape with multiple straight lines within the SVG.
*   `<polyline>` : Draws a series of connected straight lines within the SVG.

## Relevant Attributes

- `aria-hidden` : Hides SVG elements from assistive technologies when set to "true".
- `role="img"` : Used to identify SVGs as images in the accessibility tree.
- `aria-labelledby` : Associates the SVG with a visible or descriptive label.
- `aria-describedby` : Provides a more detailed description that screen readers can access.

## Use Cases

### Quiz

- Icon representing "Start Quiz" (SVG wrapped in `<button>`)
- SVG illustration for quiz results (informational, not interactive)

### Forum

- SVG icon representing "Bookmark Forum" (SVG wrapped in `<button>`)
- Decorative SVG banner image (aria-hidden="true")

## Requirements

- All SVGs must include a `<title>` tag to provide a description accessible to assistive technologies.
- Any SVG used for decorative purposes should include `aria-hidden="true"` to remove it from the accessibility tree.
- SVG images should avoid raster graphics and rely solely on vector-based shapes and paths.
- All SVGs intended for interaction should be wrapped within an interactive element (e.g., `<button>` or `<a>`) and should not have event listeners attached directly to the SVG itself.

### Accessible Name Calculation

#### Elements and Attributes Supporting Accessibility

- `<title>` : Provides an accessible name that screen readers can interpret.
- `role="img"` : Indicates that the SVG serves as an image.
- `aria-labelledby` : Provides a label that is accessible to screen readers.
- `aria-describedby` : Offers a description that screen readers can interpret.

#### Avoided Elements and Attributes

- Avoid excessive use of filters or complex transformations, as these can impact accessibility and performance.
- Avoid embedding raster data, which can negatively affect the scalability and quality of SVG images.

### Example Implementation

```
export const Logo = ({ size = 40 }: LogoProps) => {
    return (
        <svg
            width={size}
            height={size}
            viewBox="0 0 40 40"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
        >
            <use href="#logo-shape" />
        </svg>
    );
};

```

