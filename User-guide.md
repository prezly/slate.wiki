# User guide

Let's start with a minimal Slate + React example which we will be adding lists support to. Nothing interesting here just yet.

Live example: https://codesandbox.io/s/friendly-archimedes-9gmff?file=/src/MyEditor.tsx

```tsx
import { useMemo, useState } from 'react';
import { createEditor, Node } from 'slate';
import { Editable, Slate, withReact } from 'slate-react';

const initialValue: Node[] = [{ type: 'paragraph', children: [{ text: 'Hello world!' }] }];

const MyEditor = () => {
    const [value, setValue] = useState(initialValue);
    const editor = useMemo(() => withReact(createEditor()), []);

    return (
        <Slate editor={editor} value={value} onChange={setValue}>
            <Editable />
        </Slate>
    );
};

export default MyEditor;
```

## Define [`ListsOptions`](src/types.ts)

First you're going to want to define options that will be passed to the extension. Just create an object matching the [ListsOptions](src/types.ts) interface.

Live example: https://codesandbox.io/s/jolly-jennings-m564b?file=/src/MyEditor.tsx

```diff
 import { useMemo, useState } from 'react';
 import { createEditor, Node } from 'slate';
 import { Editable, Slate, withReact } from 'slate-react';
+import { ListsOptions } from '@prezly/slate-lists';
+
+const options: ListsOptions = {
+  defaultBlockType: 'paragraph',
+  listItemTextType: 'list-item-text',
+  listItemType: 'list-item',
+  listTypes: ['ordered-list', 'unordered-list'],
+  wrappableTypes: ['paragraph']
+};

 const initialValue: Node[] = [{ type: 'paragraph', children: [{ text: 'Hello world!' }] }];

 const MyEditor = () => {
     const [value, setValue] = useState(initialValue);
     const editor = useMemo(() => withReact(createEditor()), []);

     return (
         <Slate editor={editor} value={value} onChange={setValue}>
             <Editable />
         </Slate>
     );
 };

 export default MyEditor;
```

## Use [`withLists`](src/lib/withLists.ts) plugin

[`withLists`](src/lib/withLists.ts) is a [Slate plugin](https://docs.slatejs.org/concepts/07-plugins) that enables [normalizations](https://docs.slatejs.org/concepts/10-normalizing) which enforce [schema](#Schema) constraints and recover from unsupported structures.

Live example: https://codesandbox.io/s/friendly-haslett-5splt?file=/src/MyEditor.tsx

```diff
 import { useMemo, useState } from 'react';
 import { createEditor, Node } from 'slate';
 import { Editable, Slate, withReact } from 'slate-react';
-import { ListsOptions } from '@prezly/slate-lists';
+import { ListsOptions, withLists } from '@prezly/slate-lists';

 const options: ListsOptions = {
     defaultBlockType: 'paragraph',
     listItemTextType: 'list-item-text',
     listItemType: 'list-item',
     listTypes: ['ordered-list', 'unordered-list'],
     wrappableTypes: ['paragraph'],
 };

 const initialValue: Node[] = [{ type: 'paragraph', children: [{ text: 'Hello world!' }] }];

 const MyEditor = () => {
     const [value, setValue] = useState(initialValue);
-    const editor = useMemo(() => withReact(createEditor()), []);
+    const baseEditor = useMemo(() => withReact(createEditor()), []);
+    const editor = useMemo(() => withLists(options)(baseEditor), [baseEditor]);

     return (
         <Slate editor={editor} value={value} onChange={setValue}>
             <Editable />
         </Slate>
     );
 };

 export default MyEditor;
```

## Use [`withListsReact`](src/lib/withListsReact.ts) plugin

[`withListsReact`](src/lib/withListsReact.ts) is useful on the client-side - it's a [Slate plugin](https://docs.slatejs.org/concepts/07-plugins) that overrides `editor.setFragmentData`. It enables `Range.prototype.cloneContents` monkey patch to improve copying behavior in some edge cases.

Live example: https://codesandbox.io/s/magical-greider-rgubg?file=/src/MyEditor.tsx

```diff
 import { useMemo, useState } from 'react';
 import { createEditor, Node } from 'slate';
 import { Editable, Slate, withReact } from 'slate-react';
-import { ListsOptions, withLists } from '@prezly/slate-lists';
+import { ListsOptions, withLists, withListsReact } from '@prezly/slate-lists';

 const options: ListsOptions = {
     defaultBlockType: 'paragraph',
     listItemTextType: 'list-item-text',
     listItemType: 'list-item',
     listTypes: ['ordered-list', 'unordered-list'],
     wrappableTypes: ['paragraph'],
 };

 const initialValue: Node[] = [{ type: 'paragraph', children: [{ text: 'Hello world!' }] }];

 const MyEditor = () => {
     const [value, setValue] = useState(initialValue);
     const baseEditor = useMemo(() => withReact(createEditor()), []);
-    const editor = useMemo(() => withLists(options)(baseEditor), [baseEditor]);
+    const editor = useMemo(() => withListsReact(withLists(options)(baseEditor)), [baseEditor]);

     return (
         <Slate editor={editor} value={value} onChange={setValue}>
             <Editable />
         </Slate>
     );
 };

 export default MyEditor;
```

## Use [`Lists`](src/Lists.ts)

It's time to pass the [`ListsOptions`](src/types.ts) instance to [`Lists`](src/Lists.ts) function. It will create an object (`lists`) with utilities and transforms bound to the options you passed to it. Those are the building blocks you're going to use when adding lists support to your editor. Use them to implement UI controls, keyboard shortcuts, etc.

Live example: https://codesandbox.io/s/focused-galileo-v5fop?file=/src/MyEditor.tsx

```diff
 import { useMemo, useState } from 'react';
 import { createEditor, Node } from 'slate';
 import { Editable, Slate, withReact } from 'slate-react';
-import { ListsOptions, withLists, withListsReact } from '@prezly/slate-lists';
+import { Lists, ListsOptions, withLists, withListsReact } from '@prezly/slate-lists';

 const options: ListsOptions = {
     defaultBlockType: 'paragraph',
     listItemTextType: 'list-item-text',
     listItemType: 'list-item',
     listTypes: ['ordered-list', 'unordered-list'],
     wrappableTypes: ['paragraph'],
 };
+
+ const lists = Lists(options);

 const initialValue: Node[] = [{ type: 'paragraph', children: [{ text: 'Hello world!' }] }];

 const MyEditor = () => {
     const [value, setValue] = useState(initialValue);
     const baseEditor = useMemo(() => withReact(createEditor()), []);
     const editor = useMemo(() => withListsReact(withLists(options)(baseEditor)), [baseEditor]);

     return (
         <Slate editor={editor} value={value} onChange={setValue}>
             <Editable />
         </Slate>
     );
 };

 export default MyEditor;
```

## Good to go

Now you can use the API exposed on the `lists` instance.

Be sure to check the [complete usage example](#Demo).
