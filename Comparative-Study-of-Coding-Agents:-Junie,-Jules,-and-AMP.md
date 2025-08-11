***

## 🎯 Objective

The objective of this experiment was to **refactor a React TypeScript + Chrome extension (Manifest V3) codebase** into a **reusable, framework-agnostic SDK-core** and a **customizable UI layer**, so that:

- **Core business logic** (including Redux store, Keycloak authentication, hooks, and utilities) lives in a reusable npm package (`@your-org/sdk-core`).
- **UI layer** can be implemented in **any JS framework** (React, Angular, Vue, Chrome extension popup), consuming SDK-core and designing its own layout/UI.
- **Separation of concerns** improves maintainability, reusability, and ease of integration for customers who want to customize UIs.
- The specific **focus** in this experiment was extracting the
`fetchSearchResults(...)`
method into this `sdk-core` package.

***

## 📝 Initial Prompt (Prompt V1)
<details>
<summary>Click to expand</summary>

```
Context: 
We have built a browser plugin based on Manifest V3. 
The main functionality of this application is to record user clicks and then replay them on demand. 
While we initially built this as a Manifest v3 plugin, we re-engineered this so that developers can integrate this directly in their application can be seen in this <file name>
We want to make sure that this can be integrated into any js framework - React/Angular/Vue etc. 
We noticed that each customer is looking to change the UI quite a bit. We decided to separate out the UI from the core functionality so that integrators/customers can build their own complete custom UI and just include our SDK for the functionality.
Objective
Refactor the selected React TypeScript code to separate the core functionality from the UI layer. The core functionality must be published as a reusable package (e.g., an NPM module) which includes business logic, state management (Redux), and authentication (Keycloak). The UI layer will consume this package and define various layouts and presentations.
We have added an example POC at the bottom to illustrate the form of final output.
Architecture Goals
Enable reusability of the core logic across different UI implementations.
Ensure the core package is framework-agnostic as much as possible (can be used in React, Chrome extension popup, or other frontends).
Allow UI projects to plug into the logic and selectively override or extend visuals/layouts.
Ensure Redux store and Keycloak context are part of the core functionality.
Core Functionality Package Design (@your-org/sdk-core)
This package will include:

Redux store setup (reducers, actions, selectors)
Keycloak auth integration and context provider
Business logic utilities (API calls, domain logic, validators)
State hooks (e.g., usePartyState, useAuth, etc.)
Event emitters or pub/sub if needed
TypeScript interfaces and types (shared across UI)

This package should not include any UI components (no JSX/TSX files), but only logic and hooks.
UI Layer Design (sdk-ui or chrome-extension-ui)
The UI project will:

Install @your-org/sdk-core as a dependency
Wrap the application with the provided `` which internally initializes Redux and Keycloak
Use hooks and exposed methods to render UI components based on state
Have complete freedom to design layout using custom or 3rd-party UI frameworks (Material, Tailwind, Ant, etc.)
Suggested Folder Structure
@your-org/sdk-core
/src

  /auth

    keycloakProvider.tsx

    useAuth.ts

  /store

    configureStore.ts

    /slices

  /hooks

    useFeatureLogic.ts

  /types

  /utils

  index.ts
sdk-ui
/src

  /components

    /layout

    /feature

  App.tsx

  main.tsx

Example Usage in UI App
// main.tsx

import { CoreProvider } from '@your-org/sdk-core';

const root = createRoot(document.getElementById('root')!);

root.render(

  <CoreProvider>

    <App />

  </CoreProvider>

);

// components/FeaturePanel.tsx

import { useFeatureLogic } from '@your-org/sdk-core';

const FeaturePanel = () => {

  const { state, doSomething } = useFeatureLogic();

  return (

    <div>

      <p>{state.message}</p>

      <button onClick={doSomething}>Act</button>

    </div>

  );

};
Deliverables
A reusable sdk-core package with no JSX or styling
All shared logic, hooks, auth, and store inside the core
UI project(s) using the core package with custom layouts
Storybook or sandbox setup to test core hooks in isolation (optional)
A distribution package should be generated from SDK-CORE
All the ported logic should be in reusable format
Port the existing method dependencies into sdk-core


POC implemented for the same as given below:

Core package:

import {ValidateConfig} from "./config/ValidateConfig";
import {CustomConfig, CustomConfigPropTypes} from "./config/CustomConfig";
import udanStore from "./udanStore";


// export const UDAPluginSDK: any = AppConfig;
// export const UDAGlobalConfig: CustomConfigPropTypes = CustomConfig;
const Udan = {
   convertToUpper: (s1: string) => {
       return s1.toUpperCase().toString();
   },
   currentValues: () => {
       console.log(CustomConfig);
   },
   udanStore: ()=> {return udanStore();},
   unsubscribe: () => udanStore.subscribe((state: any) => {
       console.log('State changed:', state.UDAGlobalConfig);
       // Perform any desired actions based on the state change
   })
}


export default Udan;

UI consuming:

import React, {useEffect, useState} from 'react';
import './App.css';
import Udan from "installable-poc";


global.UDAPluginSDK={};


function App() {
   const [input, setInput] = useState("");


   // @ts-ignore
   // const UDAGlobalConfig = Udan.udanStore((state)=>state.UDAGlobalConfig);
   // const UDAPluginSDK = Udan.udanStore((state)=>state.UDAPluginSDK);
   const {UDAGlobalConfig, UDAPluginSDK} = Udan.udanStore();


   global.UDAPluginSDK = UDAPluginSDK;


   useEffect(() => {
       Udan.unsubscribe();
   }, [Udan]);


   useEffect(() => {
       console.log(UDAGlobalConfig);
       setInput(UDAGlobalConfig.enableUdaIcon.toString());
   }, [Udan.udanStore()]);


   const invokeUdan = (type: string) => {
       switch (type) {
           case "increment":
               UDAPluginSDK({enableUdaIcon: false});
               break;
           case "decrement":
               UDAPluginSDK({enableUdaIcon: true});
               break;
           default:
               return Udan.convertToUpper(input).toString();
       }
   }


   return (
       <>
           <div className="App">
               <br/>
               <br/>
               <br/>
               <input type={"text"} value={input} onChange={(e: React.ChangeEvent<HTMLInputElement>) => {
                   setInput(e.target.value);
               }}/>
               <button type={"button"} onClick={() => {
                   // setInput(invokeUdan('convertToUpper'));
                   setInput(Udan.convertToUpper(input));
               }}>
                   Submit
               </button>
               <br/>
               <button type={"button"} onClick={() => {
                   invokeUdan('increment');
               }}>
                   Change flag to false
               </button>
               <button type={"button"} onClick={() => {
                   invokeUdan('decrement');
               }}>
                   Change flag to true
               </button>
           </div>
       </>
   );
}


export default App;


Add the separation for the following code to be separated as an external installable package and should be utilized App.tsx. Do not convert the entire codebase. Add only this function so that it is easy to handle for any errors

const _searchResults = await fetchSearchResults({
                    keyword: searchKeyword,
                    page: _page,
                    domain: encodeURI(domain),
                    additionalParams: global.UDAGlobalConfig.enablePermissions
                        ? encodeURI(JSON.stringify(global.UDAGlobalConfig.permissions))
                        : null,
                });

You can check the installable folder and add the change to installable itself

```

**Key Characteristics of V1:**  
- Explained context and goals in a narrative form.  
- Included example folder structure and POC code.  
- Mentioned separation of `fetchSearchResults` but did not make it a hard deliverable.  

**Outcome with Junie (V1):**  
- Partial success: code separation was not complete, fetch logic still partly in UI.  
- Prompt was not explicit enough about precise deliverables and constraints.

</details>

***

## 🏆 Final Working Prompt (Prompt V4)

<details>
<summary>Click to expand</summary>

```
Context: 
We have built a browser plugin based on Manifest V3. 
The main functionality of this application is to record user clicks and then replay them on demand. 
While we initially built this as a Manifest v3 plugin, we re-engineered this so that developers can integrate this directly in their application can be seen in this <file name>
We want to make sure that this can be integrated into any js framework - React/Angular/Vue etc. 
We noticed that each customer is looking to change the UI quite a bit. We decided to separate out the UI from the core functionality so that integrators/customers can build their own complete custom UI and just include our SDK for the functionality.

Objective
Refactor the provided React TypeScript code to separate core functionality from the UI layer. The core functionality should be published as a reusable npm package, encompassing business logic, state management (Redux), and authentication (Keycloak). The UI layer will utilize this package to implement various layouts and presentations.
Architecture Goals
Enable reusability of the core logic across different UI implementations.
Ensure the core package is framework-agnostic (usable in React, Chrome extensions, etc.).
Allow UI projects to plug into the logic and selectively override or extend visuals/layouts.
Include Redux store and Keycloak context in the core functionality.
Core Functionality Package Design (@your-org/sdk-core)
This package will include:
Redux store setup (reducers, actions, selectors)
Keycloak auth integration and context provider
Business logic utilities (API calls, domain logic, validators)
State hooks (e.g., usePartyState, useAuth, etc.)
Event emitters or pub/sub if needed
TypeScript interfaces and types shared across UI
Note: This package will not contain any UI components (no JSX/TSX files).
UI Layer Design (sdk-ui or chrome-extension-ui)
The UI project will:
Install @your-org/sdk-core as a dependency.
Wrap the application with the provided <CoreProvider />, initializing Redux and Keycloak.
Use hooks and exposed methods to render UI components based on state.
Have the freedom to design layouts using custom or third-party UI frameworks (Material, Tailwind, Ant, etc.).
Suggested Folder Structure
jboss-cli

@your-org/sdk-core
/src
  /auth
    keycloakProvider.tsx
    useAuth.ts
  /store
    configureStore.ts
    /slices
  /hooks
    useFeatureLogic.ts
  /types
  /utils
  index.ts

sdk-ui
/src
  /components
    /layout
    /feature
  App.tsx
  main.tsx

Example Usage in UI App
javascript

// main.tsx
import { CoreProvider } from '@your-org/sdk-core';

const root = createRoot(document.getElementById('root')!);

root.render(
  <CoreProvider>
    <App />
  </CoreProvider>
);

// components/FeaturePanel.tsx
import { useFeatureLogic } from '@your-org/sdk-core';

const FeaturePanel = () => {
  const { state, doSomething } = useFeatureLogic();

  return (
    <div>
      <p>{state.message}</p>
      <button onClick={doSomething}>Act</button>
    </div>
  );
};

Deliverables
A reusable sdk-core package with no JSX or styling.
All shared logic, hooks, auth, and store contained within the core package.
UI project(s) utilizing the core package with custom layouts.
Optional: Storybook or sandbox setup to test core hooks in isolation.
A distribution package generated from sdk-core.
Port existing method dependencies into sdk-core.
POC Implementation
Add the following function to the core package:
typescript

// core functionality (in sdk-core)
export const fetchSearchResults = async (params: {
  keyword: string;
  page: number;
  domain: string;
  additionalParams?: string | null;
}) => {
  const response = await fetch('/api/search', {
    method: 'POST',
    body: JSON.stringify(params),
    headers: {
      'Content-Type': 'application/json',
    },
  });
  return response.json();
};

Usage in UI App
In your App.tsx, replace the existing search results fetching logic with:
javascript

const _searchResults = await fetchSearchResults({
  keyword: searchKeyword,
  page: _page,
  domain: encodeURI(domain),
  additionalParams: global.UDAGlobalConfig.enablePermissions
    ? encodeURI(JSON.stringify(global.UDAGlobalConfig.permissions))
    : null,
});

```

**Key Improvements in V4:**  
- Listed **clear deliverables** (what goes in SDK-core, what stays in UI).  
- Provided **precise folder structure** and example usage code.  
- **Explicitly required** extraction of `fetchSearchResults` into SDK-core.  
- Gave an **example implementation** for the extracted method.  
- Made architecture constraints crystal clear ("no JSX in SDK-core").

**Outcome with Junie (V4):**  
- 100% correct modular separation.  
- Fully reusable core package with proper TypeScript definitions.  
- UI consuming SDK-core exactly as intended.

</details>

***

## 📊 Summary Table: Agent Performance \& Implementation Quality

| Agent | Accuracy | Time Taken | fetchSearchResults Extraction | Folder Structure Adherence | Redux/Keycloak Integration | Modularity |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Junie** | **100%** | 45min | ✅ Full \& correct | ✅ Full | ✅ Fully integrated | High |
| **Jules** | **50%** | 25min | 🔸 Partial, some logic in UI | 🔸 Incomplete, misexports | ❌ Mostly missing | Medium |
| **AMP** | **70%** | 20min | 🔹 Placeholder, not reusable | ❌ Minimal | ❌ Omitted/placeholder | Low |


***

## 💻 Visualized Code Differences — `fetchSearchResults` Extraction

### **1. Junie (Best Practice, SDK-Compliant)** ✅

```ts
// sdk-core/src/utils/fetchSearchResults.ts
export const fetchSearchResults = async (params: {
  keyword: string;
  page: number;
  domain: string;
  additionalParams?: string | null;
}) => {
  const response = await fetch('/api/search', {
    method: 'POST',
    body: JSON.stringify(params),
    headers: { 'Content-Type': 'application/json' },
  });
  return response.json();
};
```

**UI Usage:**

```ts
import { fetchSearchResults } from '@your-org/sdk-core';

const _searchResults = await fetchSearchResults({
  keyword: searchKeyword,
  page: _page,
  domain: encodeURI(domain),
  additionalParams: global.UDAGlobalConfig.enablePermissions
    ? encodeURI(JSON.stringify(global.UDAGlobalConfig.permissions))
    : null,
});
```


***

### **2. Jules (Partial Extraction)** 🔸

```ts
// sdk-core/src/utils/fetchSearchResults.ts
export const fetchSearchResults = (params) => {
  // Missing proper typing and structured implementation
  return fetch('/api/search', { method: 'POST' });
};
```

**UI Usage:**

```ts
// Sometimes duplicated fetch logic in UI
const res = await fetch('/api/search', { /* ... */ });
```


***

### **3. AMP (Prototype Placeholder)** 🔹

```ts
// sdk-core/src/utils/fetchSearchResults.ts
export function fetchSearchResults() {
  // TODO: Implement API fetch logic
  return Promise.resolve([]);
}
```

**UI Usage:**

```ts
// Developer must fill in TODO or duplicate in UI
await fetchSearchResults();
```


***

## 📂 Folder Structure Results

```text
@your-org/sdk-core
└── src
    ├── auth/
    ├── store/
    ├── hooks/
    ├── types/
    ├── utils/
    │    └── fetchSearchResults.ts  <-- Only Junie did this fully right
    └── index.ts
```


***

## 📈 Accuracy Chart

| Agent | Accuracy (%) |
| :-- | :-- |
| Junie | 100 |
| Jules | 50 |
| AMP | 70 |


***

## 🔍 Conclusions \& Recommendation

- **Junie**: Best for **production-grade refactoring** when accuracy and architecture compliance matter most.
- **Jules**: Faster but leaves gaps requiring manual fixes. Best for partial drafts.
- **AMP**: Fastest, good for early prototyping but not final implementation.