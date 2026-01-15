# Magnetic filings / light tracker with Motion and React

This walkthrough shows how to build a magnetic filings style field with a
pointer-driven light tracker using Motion and React. The approach is the
same as the official demo: track the pointer with Motion values, then rotate
and scale a grid of small line segments based on distance to the pointer.

## Requirements

- React 18+
- Motion for React (package `motion`)

If you are using Framer Motion, swap the import to `framer-motion`.

## Step 1: Track the pointer with Motion values

Create two Motion values and update them on pointer move. Keep all pointer
math in local element coordinates so the effect is stable when the page
scrolls.

## Step 2: Create a grid of points

Generate a grid based on the element size. Each grid point renders one
filament. Keep the grid density modest (for example, 16 to 22px spacing)
to avoid rendering too many elements.

## Step 3: Render a filament per point

Each filament uses `useTransform` to compute:

- Angle toward the pointer
- Pull strength based on distance
- Scale and opacity based on pull

For hooks safety, do the math inside a separate `Filament` component.

## Step 4: Add the light tracker overlay

Use `useMotionTemplate` to build a `radial-gradient` that follows the
pointer. This creates the spotlight effect that pairs well with the filings.

## Full example

```jsx
import {
  motion,
  useMotionValue,
  useSpring,
  useTransform,
  useMotionTemplate,
} from "motion/react";
import { useEffect, useLayoutEffect, useMemo, useRef, useState } from "react";

const clamp = (min, max, v) => Math.min(max, Math.max(min, v));

const useElementSize = (ref) => {
  const [size, setSize] = useState({ width: 0, height: 0 });

  useLayoutEffect(() => {
    if (!ref.current) return;
    const element = ref.current;
    const observer = new ResizeObserver(([entry]) => {
      const { width, height } = entry.contentRect;
      setSize({ width, height });
    });
    observer.observe(element);
    return () => observer.disconnect();
  }, [ref]);

  return size;
};

const Filament = ({ x, y, falloff, pointerX, pointerY }) => {
  const angle = useTransform([pointerX, pointerY], ([mx, my]) => {
    return (Math.atan2(my - y, mx - x) * 180) / Math.PI;
  });

  const distance = useTransform([pointerX, pointerY], ([mx, my]) => {
    return Math.hypot(mx - x, my - y);
  });

  const pull = useTransform(distance, (d) => clamp(0, 1, 1 - d / falloff));
  const scale = useTransform(pull, (p) => 0.35 + p * 1.1);
  const opacity = useTransform(pull, (p) => 0.15 + p * 0.85);

  return (
    <motion.span
      className="filament"
      style={{
        left: x,
        top: y,
        rotate: angle,
        scaleX: scale,
        opacity,
      }}
    />
  );
};

export const MagneticFilings = () => {
  const ref = useRef(null);
  const { width, height } = useElementSize(ref);
  const gap = 18;
  const falloff = 180;

  const pointerX = useMotionValue(0);
  const pointerY = useMotionValue(0);
  const springX = useSpring(pointerX, { stiffness: 180, damping: 22, mass: 0.6 });
  const springY = useSpring(pointerY, { stiffness: 180, damping: 22, mass: 0.6 });

  const points = useMemo(() => {
    if (!width || !height) return [];
    const list = [];
    for (let y = gap / 2; y < height; y += gap) {
      for (let x = gap / 2; x < width; x += gap) {
        list.push({ x, y, key: `${x}-${y}` });
      }
    }
    return list;
  }, [gap, height, width]);

  useEffect(() => {
    if (!width || !height) return;
    pointerX.set(width / 2);
    pointerY.set(height / 2);
  }, [height, pointerX, pointerY, width]);

  const onPointerMove = (event) => {
    const rect = event.currentTarget.getBoundingClientRect();
    pointerX.set(event.clientX - rect.left);
    pointerY.set(event.clientY - rect.top);
  };

  const onPointerLeave = () => {
    pointerX.set(width / 2);
    pointerY.set(height / 2);
  };

  const light = useMotionTemplate`radial-gradient(240px circle at ${springX}px ${springY}px, rgba(255, 255, 255, 0.22), rgba(0, 0, 0, 0) 60%)`;

  return (
    <div className="filings-wrap">
      <motion.div
        ref={ref}
        className="filings"
        onPointerMove={onPointerMove}
        onPointerLeave={onPointerLeave}
      >
        {points.map((point) => (
          <Filament
            key={point.key}
            x={point.x}
            y={point.y}
            falloff={falloff}
            pointerX={springX}
            pointerY={springY}
          />
        ))}
        <motion.div className="light-tracker" style={{ backgroundImage: light }} />
      </motion.div>
    </div>
  );
};
```

```css
.filings-wrap {
  display: grid;
  place-items: center;
  padding: 32px;
}

.filings {
  position: relative;
  width: min(720px, 92vw);
  height: 360px;
  border-radius: 20px;
  background: #0a0a0a;
  overflow: hidden;
  contain: layout paint;
}

.filament {
  position: absolute;
  width: 14px;
  height: 2px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.9);
  transform-origin: 0% 50%;
  pointer-events: none;
}

.light-tracker {
  position: absolute;
  inset: 0;
  pointer-events: none;
  mix-blend-mode: screen;
}
```

## Notes and tuning

- Increase `gap` for better performance, reduce it for denser filings.
- Increase `falloff` to make the magnetic pull reach farther.
- Tighten the spring settings for snappier motion.
- For large grids, consider Canvas or WebGL instead of DOM nodes.
