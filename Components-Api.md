#a-interface

This is the primary wrapping Layer around your component based application. 
Example: 
```html
<a-interface 
             direction="row || column"             
             router.bind="router"
             bar.bind="navBar"
             aside.bind="rightAside">

</a-interface>
```
The AInterfaceCustomElement has an api for accessing the global navigation properties

The Idea here may be some what redundant, because we now have the Global Container. 

This is however, how I used to do it in Angular. 

I would set this up, because we may 
have an `aside` toggle button within the `ai-aside-nav` or the `ai-bar-nav`

#####direction row || column
 - The direction property will change the outer most element's flex-direction property

#####router
 - Pass the router Object in so we can toggle the views from within the `ai-interface`

#####aside
 - The aside property will take in an Aside Object, 
 - Contains the configurations for the  `ai-nav-aside`
 - defaults:` {side:'right', size:'sm', open:'false', fixed:'true', header:'path/to/aside/header'}

#####bar
 - The bar property is similar to **aside** Property, However the defaults are different
 - defaults: `{size:'sm', expand:false, fixed:true, brand:'path/to/brand/view'}

#####_ai.styl

```styl
.a-interface
    position        : relative
    flex-direction  : column
    background-color: $grey.lighten-4
    flex-container()
    min-max-height(100%)
    min-max-width(100%)

    &.is-row
        flex-direction row
    &.is-column
        flex-direction column
```


# ai-nav


## ai-nav-bar

## ai-nav-aside




