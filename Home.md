# Set up
### CLI
Run command `npm install -g @vue/cli`
To make a project `vue create <my-project>`
### online
`<script type="text/javascript" src="https://unpkg.com/vue@2.6.8/dist/vue.js">`

# Basics
## quick start
At the core of Vue.js is a system that enables us to declaratively render data to the DOM using straightforward template syntax:

**data** The data object for the Vue instance. Vue will recursively convert its properties into getter/setters to make it “reactive”.

**el** Provide the Vue instance an existing DOM element to mount on. It can be a CSS selector string or an actual HTMLElement.

```html
<div id="app">
  {{ message }}
</div>
```

```javascript
var app = new Vue({
  el: '#app',
  data: {
    message: 'Hello Vue!'
  }
})
```

**methods** Methods to be mixed into the Vue instance. You can access these methods directly on the VM instance, or use them in directive expressions.

exemple:

```html
<h1>{{ msg }}</h1>
<h1>{{ getId() }}</h1>
<h1>{{ Former('daka', 'khaled').name }}</h1>
```

```javascript
new Vue({
  el: '#app',
  data:{
    msg: 'Hello Duds',
    id: 5
  },
  methods: {
    getId: function() {
      return this.id;
    },
    Former: function(name,family) {
      return{
        name: name + ' ' + family
      };
    }
  }
});
```

**Computed** properties are triggered if there properties has changed.

exemple:

```html
<p>{{counter}}</p>
<p>{{fullname}}</p>
<button v-on:click="counter++">Inc counter</button>
<button v-on:click="name='Merah'">Change Name</button>
```

```javascript
new Vue({
  el: '#app',
  data:{
    counter: 0,
    name: "Soheyb"
  },
  computed: {
    fullname: function(){
      alert("assembling full name...");
      return this.name;
    }
  }
});
```

**filters** A hash of filters to be made available to the Vue instance.
* Declaring the filters globaly by `Vue.filter('<name>',<function>);`
* Declaring the filters lcoaly:
exemple:

```html
<div id="app">
  <p>
    {{ title1 | upper }}
  </p>
  <p>
    {{ title2 | low }}
  </p>
</div>
```

```javascript
//globaly
Vue.filter('low',function(s){
  return s.toLowerCase();
});

new Vue({
  el: '#app',
  data:{
    title1: "hello",
    title2: "GEN"
  },
  //localy
  filters: {
    upper: function(s){
      return s.toUpperCase();
    }
  }
})
```
**template** A string template to be used as the markup for the Vue instance. The template will replace the mounted element, If the string starts with # it will be used as a querySelector and use the selected element’s innerHTML as the template string.

exemple:

```html
<div id="app">
</div>
```

```javascript
var vm = new Vue({
	template: `<div> Hello </div>`,
});

// using DOM element
vm.$mount('#app');

//using the querySelector
//**vm.$el**: The root DOM element that the Vue instance is managing.
document.getElementById('app').appendChild(vm.$el);

```
## Directives:

```html
<a v-bind:href=Urll('google')>test</a>
```

```javascript
new Vue({
  el: '#app',
  methods: {
    Urll: function (domine) {
      return 'http://www.'+ domine + '.com';
    }
  }
});
```

### Directives List

**v-<Directive>:<Event>.<Modifiers>="<Method/Data>"**

* `v-bind:"<html_atribute>"` Shorthand: `:` Dynamically bind one or more attributes, or a component prop to an expression.
* `v-on` Shorthand: `@`
** `v-on:click="method"` Attaches an event listener to the element.
** `v-on:click.stop="method"` stop propagation.
** `v-on:click.once="method"` the click event will be triggered once.
** `v-on:click.prevent="method"` prevent default.
** `v-on:keyup.enter="method"` key modifier using [keyAlias](https://keycode.info/).
* `v-model="<data>"` Create a two-way binding on a form **input** element or a component.
** `v-model.trim="<data>"` trim input.
** `v-model.lazy="<data>"` listen to **change** events instead of **input**.
* `v-html="<html_tag>"` Render html tag.
* `v-once` Render the element and component once only.
* `v-if="<boolean>"` `v-else-if="<boolean>"` `v-else="<boolean>"`
** If the element is a **<template>** element, its content will be extracted as the conditional block.
* `v-show="true/false"` show/hide elements.
* `v-cloak` This directive will remain on the element until the associated Vue instance finishes compilation. Combined with CSS rules such as [v-cloak] { display: none }, this directive can be used to hide un-compiled mustache bindings until the Vue instance is ready.

exemple:

```html
<h1 v-cloak>{{ msg }}</h1>
```

```css
[v-cloak]{
  display: none;
}
```

* `v-for="<var> in <array>"` For each loop like java.
** `v-for="(<var>, <index>) in <array>"` array element "<var>" and it index "<index>".
** `v-for="(<var>, <prop>) in <object>"` object value "<var>" and it key "<prop>".

##  Lifecycle Hooks

* **beforeCreate** Called synchronously immediately after the instance has been initialized, **before** data observation and event/watcher setup.
* **created** Called synchronously after the instance is created However, the mounting phase has not been started, and the $el property will not be available yet.
* **beforeMount** The render function is about to be called for the first time.
* **mounted** Called after the instance has been mounted.
* **beforeUpdate** Called when data changes, before the DOM is patched.
* **update** Called after a data change causes the virtual DOM to be re-rendered and patched.
* **beforeDestroy** Called right before a Vue instance is destroyed. At this stage the instance is still fully functional.
* **destroyed** Called after a Vue instance has been destroyed. When this hook is called, all directives of the Vue instance have been unbound, all event listeners have been removed, and all child Vue instances have also been destroyed.

**note**: NO ES6 ARROW FUNCTION.

## Vue.component
* `Vue.component( id, [definition] )` Register or retrieve a global component. Registration also automatically sets the component’s name with the given id.
* Data prop must be **function**.

exemple:

```html
<div id="app">
  <contact></contact>
</div>
```

```javascript
Vue.component('contact',{
  data:function() {
    return {
      email: 'test@test.com'
    };
  },
  template: `
  <div>
  <h1>Contact Us</h1>
  <p>email: {{email}}</p>
  </div>
  `
});

new Vue({
  el: '#app'
});
```

We can store the component into a varibale then use  **components**:

```javascript
var contactUs = {
  data:function() {
    return {
      email: 'test@test.com'
    };
  },
  template: `
  <div>
  <h1>Contact Us</h1>
  <p>email: {{email}}</p>
  </div>
  `
};

new Vue({
  el: '#app',
  components:{
    'contact': contactUs
  }
});
```

To make a Vue **component**, it is better to put each one on separated files:

```javascript
<template lang="html">

</template>

<script>
export default {
}
</script>

<style lang="css" scoped>
</style>
```

Then we Should import it in main.js, since we are using the **export default** we can name whatever we want `import <Aname> from './<path>'`, to Register it `Vue.component('<Bname>',<Aname>)`.

In the **App.vue** `< <Bname> > ... </ <Bname> >`.

* Passing data to components

Auth.vue:
```javascript
<template lang="html">
  <div>
    <p>Author: {{ author.lname }} {{ author.fname }}</p>
  </div>
</template>

<script>
export default {
  props: ['author']
}
</script>
```

Article.vue:
```javascript
<template lang="html">
  <div class="article">
    <appAuth :author="author"></appAuth>
  </div>
</template>

import Auth from './Auth.vue';

export default {
  data() { return {
      author: { lname: 'soheyb', fname: 'merah' }
    };
  },
  components: { 'appAuth': Auth }
}
```

## Events
* `vm.$emit( eventName, […args] )` Trigger an event on the current instance. Any additional arguments will be passed into the listener’s callback function.

Social.vue:
```javascript
<template lang="html">
  <button type="button" name="button" @click="<eventFunc>">...</button>
</template>

<script>
export default {
  methods: {
    <eventFunc>() {
      this.$emit('eventName', {
        <var>: <value>
      });
    }
  }
}
</script>
```

Article.vue:
```javascript
<template lang="html">
  <div class="article">
    <appSocial @<eventFunc>="<func>"></appSocial>
  </div>
</template>

<script>
import Social from './Social.vue'

export default {
  data() { return { ... };
  },
  methods: {
    <func>: function(eventData) {
      return ...,
    }
  },
  components: { 'appSocial': Social }
}
</script>
```

* `vm.$on( event, callback )` Listen for a custom event on the current vm. Events can be triggered by vm.$emit. The callback will receive all the additional arguments passed into these event-triggering methods.

in **main.js** we make a bus: `export const eventBus = new Vue();`.

in Social.vue we define the bus data and event:
```javascript
methods: {
  share() {
    eventBus.$emit('<eventName>', {
      <var>: '<value>'
    });
  }
}
```

in Auth.vue we setup an event listener:
```javascript
created() {
  eventBus.$on('<eventName>', (data) => {
    ...
  });
}
```

## Slots

Vue implements a content distribution API inspired by the Web Components spec draft, using the <slot> element to serve as distribution outlets for content.

This allows you to compose components like this:

```html
<navigation-link url="/profile">
  Your Profile
</navigation-link>
```

Then in the template for **<navigation-link>**, you might have:
```html
<template>
  <a v-bind:href="url" class="nav-link">
    <slot></slot>
  </a>
</template>
```

When the component renders, **<slot></slot>** will be replaced by “Your Profile”. Slots can contain any template code, including HTML:
```html
  Your Profile
```

if **<slot>...</slot>** are not empty it will render there content.
```html
<template>
  <a v-bind:href="url" class="nav-link">
    <slot>Slot Profile</slot>
  </a>
</template>
```

```html
  Slot Profile
```

## API calls
```javascript
axios.get('<api_link>')
  .then(function (response) {
    <var> = <response>
  })
```
## Tips

* updating array values: `Vue.set(this.<array>,<index>,<value>)`.

```html
```

```javascript
```
