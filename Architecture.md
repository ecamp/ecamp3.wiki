<img align="right" src="https://github.com/user-attachments/assets/d5b98f40-e62d-450d-a2b8-e6d0cbb85549" alt="eCamp v3 architecture" />

eCamp v3 is made up of several parts or services, each responsible for a specific set of tasks within the application. ([image source](https://github.com/user-attachments/assets/d9840b02-9563-4a5f-b8a5-04f86e1f1041))

The **landing page** https://ecamp3.ch is maintained in a separate repository, and implemented using [Astro](https://astro.build/) and hosted separately from the rest of the application on [Netlify](https://www.netlify.com/).

The main user-facing application website which is visible when visiting https://app.ecamp3.ch is our **frontend** (in the [frontend](https://github.com/ecamp/ecamp3/tree/devel/frontend) directory in this repo). This service is written using [Vue.js](https://vuejs.org/) and the material design framework [Vuetify](https://vuetifyjs.com).
All displayed text in the frontend is translatable via [vue-i18n](https://kazupon.github.io/vue-i18n/).

The frontend itself cannot store any camp data, and can be seen as only a visual representation of the user's camps. All the camp data is retrieved from and stored into our separate backend service via an API. The frontend **interacts with the API** using a custom library called [halc](https://github.com/ecamp/halc). Using this library looks a little like this:
```js
// retrieve the motto property of the camp
this.camp.motto
// change the motto of the camp to 'Pirates'
this.camp.$patch({ motto: 'Pirates' })
// retrieve the color of the activity, given by its related category (e.g. JS, LP)
this.activity.category().color
```
On the last line, the halc library internally checks whether the activity's category has already been loaded from the API, and if so it uses a cached version of the category. This is one of many convenience features implemented in hal-json-vuex.

The **API** itself (and its OpenAPI documentation page) is reachable on the internet, at https://app.ecamp3.ch/api/. It is not open to external clients at the moment though. Of course, even via our frontend code, in order to retrieve or edit any relevant data, you need to be logged in. The easiest way to do that is to log in in the frontend, and then visit the API. The API follows the [HAL JSON](https://datatracker.ietf.org/doc/html/draft-kelly-json-hal) standard. In this format, the API responses allow easy traversal of relations such as from each activity to its respective category, as seen above. Also, in HAL JSON we use so-called URIs instead of IDs whereever practical. An example URI of a camp could look like this: `https://app.ecamp3.ch/api/camps/af8f0169b185`, so it just describes a complete API endpoint, instead of just a context-less ID.

We have a **varnish** caching service (config is in the [api/docker/varnish](https://github.com/ecamp/ecamp3/tree/devel/api/docker/varnish) directory in this repo) in front of the API, which helps to reduce the load and the request duration for a few select API endpoints.

The API is provided by our **backend** service (in the [api](https://github.com/ecamp/ecamp3/tree/devel/api) directory in this repo), implemented in PHP using the framework [API Platform](https://api-platform.com/), which itself is based on the PHP framework [Symfony](https://symfony.com/) and the [Doctrine ORM](https://www.doctrine-project.org/). The API is served by a [caddy reverse proxy](https://caddyserver.com/), which is just a simple PHP FPM webserver.
There are only a handful of translated strings in the backend, for all emails sent out by eCamp v3 as well as for some server side validation messages.

For **PDF printing**, we use parts of a library called [react-pdf](https://react-pdf.org/) to render the PDF directly in the user's browser. To acheive this, we run our code (in the [frontend/src/pdf](https://github.com/ecamp/ecamp3/tree/devel/frontend/src/pdf) directory in this repo) inside a [web worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers). Contrary to the name, we have replaced all parts of react-pdf which actually have to do with React with a Vue.js implementation, so this is also implemented in JavaScript and Vue.js, very similar to the frontend. We use a web worker, because running computationally intensive operations in a browser can lead to freezing UI if it is run on the main thread. A web worker is the best way to run things in a separate thread, so the page can stay responsive while generating a PDF.