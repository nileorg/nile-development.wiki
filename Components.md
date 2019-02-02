# What is a component
As we explained in the previous section, components are defined in a json file and then published by nodes in the decentralized storage.

In order to declar a component you need to define the following standard properties:
* **type**: the type of the component
* **name**: the custom name of the component
* **key**: the unique identifier of the component (between the components of the same node)
* **data**: the initial state of the component

The type of the component is used to parse its data by the client into a specific UI.