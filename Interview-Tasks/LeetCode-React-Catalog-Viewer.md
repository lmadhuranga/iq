# React Coding Assessment: Catalog Viewer

## 1. Question

A partially completed React catalog viewer application is provided. Complete the application so that it satisfies the following requirements and passes the unit tests.

The application has two child components:

- **Viewer:** displays the currently selected product image at a large size.
- **Thumbs:** displays the list of product thumbnails and highlights the currently selected image. The list of images is passed to this component.

### Functional requirements

1. Initially, display the first image in the Viewer.
2. Clicking **Next** displays the next image.
3. Clicking **Previous** displays the previous image.
4. Navigation is circular:
   - Next from the last image displays the first image.
   - Previous from the first image displays the last image.
5. Clicking a thumbnail displays its corresponding image in the Viewer.
6. The checkbox labeled **Start Slide Show** controls automatic navigation:
   - When checked, keep the current image visible and advance to the next image every 3 seconds.
   - When unchecked, stop automatic navigation.
   - Users can still manually select thumbnails or use Next and Previous while the slideshow is running. Automatic navigation continues from the newly selected image.

### Required test IDs

| Element | `data-testid` |
|---|---|
| Large image in Viewer | `catalog-view` |
| Previous button | `prev-slide-btn` |
| Next button | `next-slide-btn` |
| First thumbnail | `thumb-button-0` |
| Second thumbnail | `thumb-button-1` |
| Third thumbnail | `thumb-button-2` |
| Fourth thumbnail | `thumb-button-3` |
| Slideshow checkbox | `toggle-slide-show-button` |

**Instructions:** Preserve the supplied component names, test IDs, CSS classes, and IDs. Use the existing assets and imports. Do not add a new library for navigation.

> Source: reconstructed from the supplied assessment screenshots, with wording and formatting clarified. The surrounding project, CSS, assets, and original unit tests were not provided as source files.

---

## 2. Starter code (question)

The following recreates the relevant starter files from the screenshots. Try implementing the missing functionality before looking at the answers.

### App.jsx

```jsx
import { Fragment, useState } from "react";
import { AppHeader } from "./components/AppHeader";
import { image1, image2, image3, image4 } from "./assets/images";
import { Thumbs, Viewer } from "./components";

const title = "Catalog Viewer";

function App() {
  const catalogsList = [
    { thumb: image1, image: image1 },
    { thumb: image2, image: image2 },
    { thumb: image3, image: image3 },
    { thumb: image4, image: image4 }
  ];

  const [catalogs] = useState([...catalogsList]);
  const [activeIndex, setActiveIndex] = useState(0);
  const [slideTimer, setSlideTimer] = useState(null);
  const [slideDuration] = useState(3000);

  // TODO: Implement circular Previous and Next navigation.
  // TODO: Implement the slideshow and timer cleanup.

  return (
    <Fragment>
      <AppHeader title={title} />
      <div className="layout-column justify-content-center mt-75">
        <div className="layout-row justify-content-center">
          <div className="card pt-25">
            <Viewer catalogImage={catalogs[activeIndex].image} />

            <div className="layout-row justify-content-center align-items-center mt-20">
              <button
                className="icon-only outlined"
                data-testid="prev-slide-btn"
              >
                <i className="material-icons">arrow_back</i>
              </button>

              <Thumbs items={catalogs} currentIndex={activeIndex} />

              <button
                className="icon-only outlined"
                data-testid="next-slide-btn"
              >
                <i className="material-icons">arrow_forward</i>
              </button>
            </div>
          </div>
        </div>

        <div className="layout-row justify-content-center mt-25">
          <input
            type="checkbox"
            data-testid="toggle-slide-show-button"
          />
          <label className="ml-6">Start Slide Show</label>
        </div>
      </div>
    </Fragment>
  );
}

export default App;
```

### Thumbs.jsx

```jsx
import { Fragment } from "react";

function Thumbs({ items, currentIndex }) {
  return (
    <Fragment>
      {items.map((catalog, idx) => (
        <span
          id={idx}
          key={idx}
          data-testid={"thumb-button-" + idx}
        >
          <span
            className={
              "inline-flex w-90 pa-4 image-thumb " +
              (idx === currentIndex ? "thumb-selected" : "")
            }
          >
            <span
              className="mx-5 thumb"
              id={idx}
              style={{ backgroundImage: "url(" + catalog.thumb + ")" }}
            />
          </span>
        </span>
      ))}
    </Fragment>
  );
}

export default Thumbs;
```

### Viewer.jsx

```jsx
function Viewer({ catalogImage }) {
  return (
    <div className="layout-row justify-content-center">
      <img
        alt="catalog-view"
        className="w-75"
        src={catalogImage}
        data-testid="catalog-view"
      />
    </div>
  );
}

export default Viewer;
```

---

## 3. Answer: Implementation instructions

1. Keep the selected index in the parent component using `useState(0)`.
2. Update the index using functional state updates and modulo arithmetic.
3. Pass `setActiveIndex` to Thumbs through an `onSelect` prop.
4. Track the checkbox using a Boolean state, initially false.
5. Use `useEffect` to start a 3000-ms interval while the checkbox is checked.
6. Return a cleanup function from the effect to stop the interval when unchecked or unmounted.
7. Bind the checkbox's checked value and change handler.
8. Keep Viewer presentational: it renders the image passed through its prop.
9. Preserve the test IDs and existing styles; optionally improve button and label semantics without changing test IDs.

## 4. Complete solution

### App.jsx

```jsx
import { Fragment, useState, useEffect } from "react";
import { AppHeader } from "./components/AppHeader";
import { image1, image2, image3, image4 } from "./assets/images";
import { Thumbs, Viewer } from "./components";

const title = "Catalog Viewer";

function App() {
  const catalogsList = [
    { thumb: image1, image: image1 },
    { thumb: image2, image: image2 },
    { thumb: image3, image: image3 },
    { thumb: image4, image: image4 }
  ];

  const [catalogs] = useState([...catalogsList]);
  const [activeIndex, setActiveIndex] = useState(0);
  const [isSlideShow, setIsSlideShow] = useState(false);
  const [slideDuration] = useState(3000);

  const nextSlide = () => {
    setActiveIndex(prev => (prev + 1) % catalogs.length);
  };

  const prevSlide = () => {
    setActiveIndex(prev =>
      (prev - 1 + catalogs.length) % catalogs.length
    );
  };

  useEffect(() => {
    if (!isSlideShow) return;

    const timer = setInterval(() => {
      setActiveIndex(prev => (prev + 1) % catalogs.length);
    }, slideDuration);

    return () => clearInterval(timer);
  }, [isSlideShow, slideDuration, catalogs.length]);

  return (
    <Fragment>
      <AppHeader title={title} />
      <div className="layout-column justify-content-center mt-75">
        <div className="layout-row justify-content-center">
          <div className="card pt-25">
            <Viewer catalogImage={catalogs[activeIndex].image} />

            <div className="layout-row justify-content-center align-items-center mt-20">
              <button
                type="button"
                className="icon-only outlined"
                data-testid="prev-slide-btn"
                aria-label="Previous image"
                onClick={prevSlide}
              >
                <i className="material-icons">arrow_back</i>
              </button>

              <Thumbs
                items={catalogs}
                currentIndex={activeIndex}
                onSelect={setActiveIndex}
              />

              <button
                type="button"
                className="icon-only outlined"
                data-testid="next-slide-btn"
                aria-label="Next image"
                onClick={nextSlide}
              >
                <i className="material-icons">arrow_forward</i>
              </button>
            </div>
          </div>
        </div>

        <div className="layout-row justify-content-center mt-25">
          <input
            id="start-slide-show"
            type="checkbox"
            data-testid="toggle-slide-show-button"
            checked={isSlideShow}
            onChange={e => setIsSlideShow(e.target.checked)}
          />
          <label className="ml-6" htmlFor="start-slide-show">
            Start Slide Show
          </label>
        </div>
      </div>
    </Fragment>
  );
}

export default App;
```

### Thumbs.jsx

```jsx
import { Fragment } from "react";

function Thumbs({ items, currentIndex, onSelect }) {
  return (
    <Fragment>
      {items.map((catalog, idx) => (
        <span
          id={idx}
          key={idx}
          data-testid={"thumb-button-" + idx}
          onClick={() => onSelect(idx)}
        >
          <span
            className={
              "inline-flex w-90 pa-4 image-thumb " +
              (idx === currentIndex ? "thumb-selected" : "")
            }
          >
            <span
              className="mx-5 thumb"
              id={idx}
              style={{ backgroundImage: "url(" + catalog.thumb + ")" }}
            />
          </span>
        </span>
      ))}
    </Fragment>
  );
}

export default Thumbs;
```

### Viewer.jsx (unchanged)

```jsx
function Viewer({ catalogImage }) {
  return (
    <div className="layout-row justify-content-center">
      <img
        alt="catalog-view"
        className="w-75"
        src={catalogImage}
        data-testid="catalog-view"
      />
    </div>
  );
}

export default Viewer;
```

**Implementation choices:** The original timer state was replaced by a Boolean slideshow state. The interval ID is local to the effect and captured by its cleanup. The timer keeps its three-second cadence after manual navigation; it reads the latest index at each tick. Buttons have explicit non-submit types and accessible names, and the checkbox is associated with its label. Existing thumbnail markup is preserved for compatibility; a production version should also make thumbnail selection keyboard accessible and avoid duplicate HTML IDs.

---

## 5. Explanation of circular navigation

For four images, the valid indexes are 0, 1, 2, 3.

### Next

```js
(prev + 1) % catalogs.length
```

| Current index | Calculation | Next index |
|---:|---|---:|
| 0 | (0 + 1) % 4 | 1 |
| 1 | (1 + 1) % 4 | 2 |
| 2 | (2 + 1) % 4 | 3 |
| 3 | (3 + 1) % 4 | 0 |

### Previous

```js
(prev - 1 + catalogs.length) % catalogs.length
```

| Current index | Calculation | Previous index |
|---:|---|---:|
| 0 | (0 - 1 + 4) % 4 | 3 |
| 1 | (1 - 1 + 4) % 4 | 0 |
| 2 | (2 - 1 + 4) % 4 | 1 |
| 3 | (3 - 1 + 4) % 4 | 2 |

JavaScript's remainder operator can return a negative result for negative inputs. Adding the list length before applying the remainder prevents the index from becoming negative.

---

## 6. Debugging the assessment attempt

The later screenshots showed two errors in App.jsx.

### Bug 1: Next button uses subtraction and incorrect grouping

Incorrect:

```jsx
setActiveIndex(pre => (pre - 1 % catalogs.length));
```

Because the remainder operator has higher precedence than subtraction, with four items this evaluates as `pre - (1 % 4)`, or `pre - 1`. From index 0 it produces -1.

Correct:

```jsx
setActiveIndex(pre => (pre + 1) % catalogs.length);
```

### Bug 2: Previous button applies the remainder outside the setter

Incorrect:

```jsx
setActiveIndex(pre => pre - 1 + catalogs.length) % catalogs.length;
```

The updater stores an unwrapped index. For example, from index 1 it stores 4. Applying the remainder to the return value of the setter does not correct the stored state.

Correct:

```jsx
setActiveIndex(pre =>
  (pre - 1 + catalogs.length) % catalogs.length
);
```

### Why did the page appear to refresh?

An invalid index means `catalogs[activeIndex]` is undefined. Accessing its `.image` property can throw a runtime error and cause React's error handling or development overlay to appear.

Open the browser console and inspect the error or log the index to confirm. A normal state update should re-render the component, not reload the browser document. A Vite HMR update in the terminal indicates an update from saving source code, not necessarily a click-triggered page refresh.

---

## 7. Interview questions and answers

### Q1. Why use a functional state update?

React can batch state updates. When the new index depends on the previous index, use the functional form so that React supplies the latest queued value.

```jsx
setActiveIndex(prev => (prev + 1) % catalogs.length);
```

It also prevents an interval callback from repeatedly using a stale captured index.

### Q2. Why use useEffect for the slideshow?

An interval is an external side effect. The effect starts it when the slideshow is enabled and cleans it up when disabled, dependencies change, or the component unmounts. Running setInterval directly in the render body would create new timers during renders.

### Q3. Why not include activeIndex in the effect dependency array?

The functional state updater already receives the current index. Adding activeIndex would recreate the interval on every image change and reset the countdown unnecessarily. The selected index is not read directly inside the effect.

### Q4. What happens if the user clicks Next during the slideshow?

The button updates the same selected-index state used by the timer. The next scheduled tick uses the latest index, so automatic navigation continues from the user's selection. This solution does not restart the three-second interval after a click.

### Q5. Is useCallback required?

No. The arrow functions are recreated when the parent renders, but this is normal and does not imply a browser reload or API refetch. Memoizing functions is only useful when stable identity matters, such as a prop passed to a memoized child or an effect dependency.

Optional implementation:

```jsx
import { useCallback } from "react";

// Inside App:
const nextSlide = useCallback(() => {
  setActiveIndex(prev => (prev + 1) % catalogs.length);
}, [catalogs.length]);

const prevSlide = useCallback(() => {
  setActiveIndex(prev => (prev - 1 + catalogs.length) % catalogs.length);
}, [catalogs.length]);
```

### Q6. Would React.memo prevent Viewer and Thumbs from re-rendering?

It can skip a render when props are unchanged. When the selected image or index changes, both components have changed props and should update. Memoization is not a fix for invalid index arithmetic.

### Q7. How do child components update the parent state?

Pass a callback prop from App. Thumbs invokes it with the selected index. This is lifting state up: App is the shared source of truth for the displayed image and selection.

### Q8. How do you avoid leaking intervals?

Return `clearInterval(timer)` from the effect as a cleanup function:

```jsx
return () => clearInterval(timer);
```

This also handles development Strict Mode's extra effect setup and cleanup cycle.

### Q9. Why keep the checkbox controlled?

Its checked state represents whether the slideshow is running. Using checked and onChange connects the UI and application state consistently.

### Q10. How do you distinguish re-rendering from an actual reload or image flicker?

Use DevTools:

- React DevTools Profiler: observe component renders.
- Console: look for runtime errors and invalid indexes.
- Network: look for a new document request (actual reload) versus a new image resource.
- If an image briefly flickers while loading, consider preloading the existing catalog assets.
- If a button is within a form, set `type="button"` to avoid accidental submission.

---

## 8. Expected test cases

The following are suggested checks reconstructed from the stated requirements, not the original hidden unit tests.

| Case | Action | Expected |
|---|---|---|
| Initial display | Render App | Image 1 displayed; thumbnail 0 selected |
| Next | Click Next from 0 | Image 2; index 1 |
| Next wrap | Click Next from 3 | Image 1; index 0 |
| Previous | Click Previous from 1 | Image 1; index 0 |
| Previous wrap | Click Previous from 0 | Image 4; index 3 |
| Thumbnail | Click thumbnail 2 | Image 3; index 2 |
| Start | Check slideshow at index 1 | Index stays 1 until the first tick |
| First tick | Advance 3000 ms | Index 2 |
| Multiple ticks | Advance another 6000 ms | Index 0 |
| Manual selection | During slideshow select index 3, then wait for next tick | Index 0 |
| Stop | Uncheck, then advance timers | Selected image stays unchanged |
| Restart | Recheck after stopping | One new interval starts |
| Cleanup | Unmount while active | Interval cleared |

### Example React Testing Library / Vitest tests

Adapt imports and test setup to the supplied assessment project. These examples assume React Testing Library, Vitest and jest-dom are installed and configured.

```jsx
import { render, screen, fireEvent, act, cleanup } from "@testing-library/react";
import { describe, it, expect, vi, afterEach } from "vitest";
import "@testing-library/jest-dom/vitest";
import App from "./App";
import { image1, image2, image3, image4 } from "./assets/images";

afterEach(() => {
  cleanup();
  vi.useRealTimers();
});

describe("Catalog Viewer", () => {
  it("displays the first image initially", () => {
    render(<App />);
    expect(screen.getByTestId("catalog-view")).toHaveAttribute("src", image1);
  });

  it("wraps previous and next navigation", () => {
    render(<App />);
    fireEvent.click(screen.getByTestId("prev-slide-btn"));
    expect(screen.getByTestId("catalog-view")).toHaveAttribute("src", image4);
    fireEvent.click(screen.getByTestId("next-slide-btn"));
    expect(screen.getByTestId("catalog-view")).toHaveAttribute("src", image1);
  });

  it("selects the clicked thumbnail", () => {
    render(<App />);
    fireEvent.click(screen.getByTestId("thumb-button-2"));
    expect(screen.getByTestId("catalog-view")).toHaveAttribute("src", image3);
  });

  it("cycles from the latest selection and stops when unchecked", () => {
    vi.useFakeTimers();
    render(<App />);
    const checkbox = screen.getByTestId("toggle-slide-show-button");
    const viewer = screen.getByTestId("catalog-view");

    fireEvent.click(checkbox);
    expect(viewer).toHaveAttribute("src", image1);

    act(() => vi.advanceTimersByTime(3000));
    expect(viewer).toHaveAttribute("src", image2);

    fireEvent.click(screen.getByTestId("thumb-button-3"));
    expect(viewer).toHaveAttribute("src", image4);

    act(() => vi.advanceTimersByTime(3000));
    expect(viewer).toHaveAttribute("src", image1);

    fireEvent.click(checkbox);
    act(() => vi.advanceTimersByTime(9000));
    expect(viewer).toHaveAttribute("src", image1);
  });
});
```

## 9. How to run

In the original project directory, inspect package.json for available scripts. If it uses the standard Vite scripts:

```bash
npm run dev
```

Run the supplied test command from package.json (for example, `npm test` if defined). Do not replace the provided assets or original test files. If working in a new practice project, configure the test tooling and install the necessary dependencies first.

**Verification note:** The original project and hidden tests were not available. The complete solution and sample tests are provided for study and have not been executed against the original assessment.