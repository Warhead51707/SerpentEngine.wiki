# Class Component

Component is the base class for all components, and includes the base properties and methods for one.

## Properties


### GameObject
The parent game object of the component.

`public GameObject GameObject { get; private set; }`


### SubComponents
List of the component's sub components.

`public ComponentList SubComponents { get; private set; } = new ComponentList();`



### Enabled
Whether the component is enabled.

`public bool Enabled { get; set; } = true;`

### Visible
Whether the component is visible.

`public bool Visible { get; private set; } = true;`


