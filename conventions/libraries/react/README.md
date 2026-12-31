# React conventions

- Put each component in its own `.tsx` file, named after the component.
  This includes a small component used by only one other component: it is
  not a helper. The only exception is the parts of a compound component
  that form one API, such as `PostShell.Title` and `PostShell.Contents`.
- Prefer named function declarations for components.
- Default-export a file's main component, using
  `export default function Component(props: Props)` when it accepts props.
- Keep a component's styles and small pure helper functions in its file.
  A helper that returns JSX is a component and gets its own file. Shared
  themes and tokens can live separately.
- Put style declarations above the component.
- Keep JSX and component configuration arrays readable.

## Component props

- In a single-component file, name the file-local props type `Props`
  and use it in the function signature.
- Prefer accepting a single `props` parameter over destructuring in the
  function signature.
- Destructuring is fine in the component if it makes sense.

```tsx
type Props = {
  prop1: string;
  prop2: number;
};

export default function Component(props: Props) {
  const { prop1, prop2 } = props;

  return (
    <div>
      {prop1}: {prop2}
    </div>
  );
}
```

## Forms and input components

- Keep editing state local when it is only needed by that input or form.
- A reusable input or form, one that different screens use for different
  purposes, does not save anything itself. It reports its values through a
  callback such as `onSubmit(text)` or `onSubmit(title, content)`, and its
  caller decides what to do with them.
- A form built for one screen and one save can work either way. It can
  report its values through a callback and let its parent save them, or it
  can call a hook written for it, such as `usePostEditForm`, that holds the
  values, runs the save, and reports errors. Prefer the hook when the form
  has enough behavior of its own, such as validation, per-field errors, or
  tracking which fields changed, that the parent would otherwise fill up
  with it. Follow the shape the surrounding code already uses, and do not
  change a working form from one shape to the other unasked.
