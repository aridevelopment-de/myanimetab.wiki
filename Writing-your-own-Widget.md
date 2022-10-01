This guide explains how you can write your own widget. We will be writing a simple counter widget that counts up whenever you press on it. This will form the basics of writing widgets. It's always encouraged to look at other widgets as well.

## Prequisites

Fork or Install the current dev branch of myanimetab, install the dependencies and start your server:

```sh
git clone -b dev https://github.com/aridevelopment-de/myanimetab.git myanimetab-counter-widget
cd myanimetab-counter-widget
npm install
```

## Folder structure

MyAnimeTab consists of a rather consistent folder structure. You can find all of the code written in the `src/` folder:
```
src
├───components
│   ├───settings
│   └───widgets
└───utils
```

I think it should be very obvious that widgets are located in the widgets folder. Each widget owns a seperate folder. For our counter, we will create a folder called `counter/`. Then we create our entry point file. The naming convention follows a simple pattern: `WidgetComponent<Name>.tsx` e.g. `WidgetComponentCounter.tsx`. We will create this file as well as a `counter.module.css` file where all of our styles lies. The folder structure now looks like this:
```
widgets
├───counter
│   ├───counter.module.css
│   └───WidgetComponentCounter.tsx
└───...
```

## Registering meta data

We prefer React functional components with hooks. A general template for the component can look like this:
```tsx
import { KnownComponent } from "../../../utils/registry/types";

const Counter = (props: { blur: boolean; id: string }) => {
    return (
        <div>Hallo Welt!</div>
    )
}

export default {
	type: "counter",
	element: Counter,
	metadata: {
		name: "Counter",
		author: "Aridevelopment.de",
		defaultComponent: false,
		removeableComponent: true,
		installableComponent: true,
	},
	headerSettings: {
		name: "Counter",
		type: "counter",
		option: {
			type: "toggle",
			default: true,
		},
	},
	contentSettings: [],
} as KnownComponent;
```

You may notice that we do not actually define a default export for the Counter element but instead a so called KnownComponent object. This defines a prefix for the id being stored and the structure of the entry for the settings page. For our counter we'd like to have the number being displayed in the settings and have it editable. For that, we will create an entry in `contentSettings`:
```tsx
export default {
	type: "counter",
	element: Counter,
	metadata: {...},
	headerSettings: {...},
	contentSettings: [
        {
		name: "Value",
	        key: "value",
	        type: "input",
	        tooltip: "The current counter value",
	},
    ],
} as unknown as KnownComponent;
```

Now, for the final step, we have to register the component somewhere so that myanimetabs knows that there is a component. Our current solution consists of a sole `widgets.json` file in the `src/` folder. Just add an entry like the following:

```json
{
    "name": "counter",
    "entryPoint": "counter/WidgetComponentCounter"
}
```

Now you can start the development server via `npm start`. A page will open at `localhost:3000`. Open the settings page, click on the plus and then on `Counter`. Now, a little text displaying "Hello world" should plop up at the left top corner

![grafik](https://user-images.githubusercontent.com/56089155/193402748-e13d0e00-dabd-4b58-a2a0-d074feb9f1b7.png)

and if you take a look at the settings page, you actually see an entry for the counter object:

![grafik](https://user-images.githubusercontent.com/56089155/193402772-15be7e5b-71dc-4f07-ba60-2f89cecfafbc.png)

Great, you have successfully registered an example component! Now, lets move on to the actual logic of our component.

## The component's logic
