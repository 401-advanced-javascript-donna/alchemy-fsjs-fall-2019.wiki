# Delegation / Differential Inheritance

A delegate prototype is an object that serves as a base for another object. When you inherit from a delegate prototype, the new object gets a reference to the prototype.

``` class Greeter {
  constructor (name) {
    this.name = name;
  }
  hello () {
    return `Hello, my name is ${ this.name }`;
  }
}

const donna = new Greeter('Donna');

const msg = donna.hello();

console.log(msg); // Hello, my name is Donna 
```

# Concatenative Inheritance / Cloning / Mixins

Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects. It relies on JavaScript’s dynamic object extension feature.

```
const proto = {
  hello: function hello() {
    return `Hello, my name is ${ this.name }`;
  }
};

const donna = Object.assign({}, proto, {name: 'Donna'});

const msg = donna.hello();

console.log(msg); // Hello, my name is Donna
```

# Functional Inheritance

Functional inheritance makes use of a factory function, and then tacks on new properties using concatenative inheritance.

```
import Events from 'eventemitter3';

const rawMixin = function () {
  const attrs = {};

  return Object.assign(this, {
    set (name, value) {
      attrs[name] = value;

      this.emit('change', {
        prop: name,
        value: value
      });
    },

    get (name) {
      return attrs[name];
    }
  }, Events.prototype);
};

const mixinModel = (target) => rawMixin.call(target);

const donna = { name: 'donna' };
const model = mixinModel(donna);

model.on('change', data => console.log(data));

model.set('name', 'Maddi');
/*
{
  prop: 'name',
  value: 'Maddi'
}
*/
```