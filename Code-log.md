# Splitting up the code using a bundler
As part of the last feedback session for functional programming, Danny recommended splitting up the code in different modules or utilities. That will be the first part of improving my application. I started off installing the Parcel bundler, which gave me an error right away saying:
```
map.js:52 Uncaught ReferenceError: regeneratorRuntime is not defined
```
After some research, apparently Babel, which is used by Parcel doesn't support async await. By adding `import "babel-polyfill";` this could easily be fixed.

