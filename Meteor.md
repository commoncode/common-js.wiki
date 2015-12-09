TODO

## Keeping templates DRY with Iron Router

It's easy for Meteor templates to start to repeat themselves, particularly in regards to 

```
// note the recurrence of the Programs.findOne() call...

Template.myTemplate.helpers({
    programName: function(){
        var program = Programs.findOne(foobar);
        return program.name;
    },

    programUsers: function(){
        var program = Programs.findOne(foobar);
        var programUsers = Users.find({
            programId: program.id
        });
        return programUsers;
    }
}
  
```

This isn't necessarily a performance issue, but style-wise you're repeating yourself a lot. 


If your project's using [Iron Router](https://iron-meteor.github.io/iron-router), you can use the `data` parameter when configuring your routes to do the call once. 
Note that we're effectively caching the variable at the route level here, so you only want to apply this to vars that aren't 
going to change during the lifecycle of a single route. 

As a nice bonus, if you're using the `dataNotFound` plugin ([see here](https://iron-meteor.github.io/iron-router/#plugins)), returning a falsy value from your `data` function will trigger a 404.

```
// in your route config...
Router.map(function(){
    this.route('programView', {
        path: '/program/:id',
        
        // here we can cache things we're going to re-use during the lifecycle of the route
        data: function(){
            var program = Programs.findOne(this.params.id);
            // remember, return a falsy value here to trigger a 404
            return program && {
                program: program,
                somethingElse: 'here is some other arbitrary data'
            };
        }
    }) 
});
```

So now your template's got access to the cached variable via the `data` property, like so:

```
Template.myTemplate.onCreated(function(){
    console.log('myTemplate created for program ' + this.data.program.title);
});

Template.myTemplate.helpers({
    programName: function(){
        console.log(Template.instance().data.program); // have to use Template.instance() inside a helper
    }
});

Template.myTemplate.events({
    'click .button': function(evt, template){
        console.log(template.data.program); 
    }
})
```



See also
--------

* [Pub-Sub](Pub-Sub)