# Frontend - Architecture
![img](https://raw.githubusercontent.com/Karrier-Team/Karrier-Front/73ff523cd24e5fd6933e20e2a996d26865496434/src/images/Frontend-Structure.png)

# Description
- public: public images, favicon etc..
- src: contains every business logic
- apis: apis for the communication with backend server through HTTP
- common: common JSX components (footer, header,,)
- components: containing React JSX Components (atoms - molecules - organisms - template - pages)
- configs: configs for DB Addresses etc
- contexts: containing createContext, contextProvider
- font: containing fonts
- hooks: containing react custom hooks
- images: containing images in React app
- routes: handling routes 
- utils: custom functions that requires a little bit of code typing & want to make it simpler (ex: function randNumber(start, end))
- App.jsx: every route go through this App.jsx and routes to each file in routes folder.
- index.jsx: provide context & start point of reqeust.
