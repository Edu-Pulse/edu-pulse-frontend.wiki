# Undestanding Folder Structure

The project is structured in this way:
```
├── node_modules
├── public  
├── src
│   ├── components
│   ├── assets
│   ├── layouts
│   ├── lib
|   └── pages
├── posts
├── .eslint.cjs
├── .gitignore
├── index.html
├── package.json
├── postcss.config.js
├── readme.md
├── tailwind.config.js
├── vite.config.js
└── yarn.lock
```

## node_modules directory
This is where we store the packages and libraries what is used in the project, **do not touch this folder**

## public directory
This is where we store statics element for the website such as logo, icon, images, videos, etc.

## src directory
This is the source directory where we store all the code that is necessary for the website
* assets: similar to public
* components: store the individual components for the website, divided into several sub-folder based on the page. One special folder called /UI/ is where we store the components that is used all across the website.
* layouts: store the layout file for each user flow
* lib: store the necessary helper function
* pages: store the page file for react-router