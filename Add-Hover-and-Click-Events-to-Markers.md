This library is InfoWindow agnostic. Libraries like Popper and Tippy are so much nicer than the native Google Info Window. This document will show how to use the GoogleCluster integrated PubSub library to tap into hover and click events.

## Events

Every time a marker is clicked, or hovered, an event is emitted passing the marker object back to the subscriber. Here is an example of subscribing to the hover event. 

When the GoogleClustr library is used there is an PubSub object added to the window:`GcPs`.

```js
// Constants are good, mmmmmk?
const HOVER_SUBSCRIBER = 'hover';

// Subscriber
GcPs.subscribe(HOVER_SUBSCRIBER, (msg, target) => {
  // `msg` is the value of the constant or 'hover'. Good for validation.
  // `target` is the marker DOM HTMLElement.
  // ... do work...
});
```

Full Tippy Implementation using the hover subscriber:


```js
// You don't want to create multiple instances.
const tippyInstances = [];

GcPs.subscribe('hover', (msg, target) => {
  // All markers have a unique ID.
  const { id } = target;
  if (!tippyInstances.includes(id)) {
    const { dataset } = target;
    tippy(`#${id}`, {
      content: `Hovering over ${dataset.name}`,
      theme: 'light',
      arrow: true,
      showOnCreate: true,
      allowHTML: true,
    });
  }
  
  // Push the instance id to avoid multiple hover instances.
  tippyInstances.push(id);
});
```