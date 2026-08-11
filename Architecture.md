<img align="right" src="https://github.com/user-attachments/assets/4a119afd-3690-4789-9abf-fd0cd5142b12" alt="eCamp v3 architecture" />

eCamp v3 is made up of several parts or services, each responsible for a specific set of tasks within the application. ([image source](https://github.com/user-attachments/assets/9995661d-f47d-4b18-a0c0-7e770f614f22))

The **landing page** https://ecamp3.ch is maintained in a separate repository, and implemented using [Astro](https://astro.build/) and hosted separately from the rest of the application on [Netlify](https://www.netlify.com/).

The main user-facing application website which is visible when visiting https://app.ecamp3.ch is our **frontend** (in the [frontend](https://github.com/ecamp/ecamp3/tree/devel/frontend) directory in this repo). This service is written using [Vue.js](https://vuejs.org/) and the material design framework [Vuetify](https://vuetifyjs.com).
All displayed text in the frontend is translatable via [vue-i18n](https://kazupon.github.io/vue-i18n/).

The frontend itself cannot store any camp data, and can be seen as only a visual representation of the user's camps. All the camp data is retrieved from and stored into our separate backend service via an API. The frontend **interacts with the API** using a custom library called [hal-json-vuex](https://github.com/ecamp/hal-json-vuex). Using this library looks a little like this:
```js
// retrieve the motto property of the camp
this.camp.motto
// change the motto of the camp to 'Pirates'
this.camp.$patch({ motto: 'Pirates' })
// retrieve the color of the activity, given by its related category (e.g. LS, LA, LP)
this.activity.category().color
```
On the last line, the hal-json-vuex library internally checks whether the activity's category has already been loaded from the API, and if so it uses a cached version of the category. This is one of many convenience features implemented in hal-json-vuex.

The **API** itself (and its OpenAPI documentation page) is reachable publicly on the internet, at https://app.ecamp3.ch/api/. Of course, in order to retrieve or edit any relevant data, you need to be logged in. The easiest way to do that is to log in in the frontend, and then visit the API. The API follows the [HAL JSON](https://datatracker.ietf.org/doc/html/draft-kelly-json-hal) standard. In this format, the API responses allow easy traversal of relations such as from each activity to its respective category, as seen above. Also, in HAL JSON we use so-called URIs instead of IDs whereever practical. An example URI of a camp could look like this: `https://app.ecamp3.ch/api/camps/af8f0169b185`, so it just describes a complete API endpoint, instead of just a context-less ID.

We have a **varnish** caching service (config is in the [api/docker/varnish](https://github.com/ecamp/ecamp3/tree/devel/api/docker/varnish) directory in this repo) in front of the API, which helps to reduce the load and the request duration for a few select API endpoints.

The API is provided by our **backend** service (in the [api](https://github.com/ecamp/ecamp3/tree/devel/api) directory in this repo), implemented in PHP using the framework [API Platform](https://api-platform.com/), which itself is based on the PHP framework [Symfony](https://symfony.com/) and the [Doctrine ORM](https://www.doctrine-project.org/). The API is served by a [caddy reverse proxy](https://caddyserver.com/), which is just a simple FPM webserver.
There are only a handful of translated strings in the backend, for all emails sent out by eCamp v3 as well as for some server side validation messages.

For **PDF printing**, we are still evaluating two completely different tech stacks, exposed to the user as Print Layout #1 and Print Layout #2.

**Print Layout #1** (which we also call **nuxt print**, code in the [print](https://github.com/ecamp/ecamp3/tree/devel/print) directory in this repo) renders the PDF on the server, by generating a HTML page in a server-side [Nuxt](https://nuxt.com/) app, and then converting this HTML page to PDF using a headless chrome browser called [browserless](https://www.browserless.io/), which also runs on the server. Nuxt is a Vue.js framework, so this is implemented in JavaScript and Vue.js, similar to the frontend.

**Print Layout #2** (which we also call **client print**, code in the [frontend/src/pdf](https://github.com/ecamp/ecamp3/tree/devel/frontend/src/pdf) directory in this repo) renders the PDF directly in the user's browser. To acheive this, we run [react-pdf](https://react-pdf.org/) inside a [web worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers). However, we have replaced all parts of react-pdf which actually have to do with React with a Vue.js implementation, so this is also implemented in JavaScript and Vue.js. We run this code in a web worker, because running computationally intensive operations in a browser can lead to freezing UI if it is run on the main thread. A web worker is the best way to run things in a separate thread, so the page can stay responsive while generating a PDF.

Sometimes we find that some of our code can be shared between the frontend and the nuxt print service. In this case, we extract that code to a **common** directory ([common](https://github.com/ecamp/ecamp3/tree/devel/common) in this repo). This currently contains some business logic such as the computation of user initials, as well as some shared translation strings.