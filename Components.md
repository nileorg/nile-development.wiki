# What is a component
As we explained in the previous section, components are defined in a json file and then published by nodes in the decentralized storage.

In order to declar a component you need to define the following standard properties:
* **type**: the type of the component
* **name**: the human readable name of the component
* **key**: the unique identifier of the component (between the components of the same node)
* **data**: the initial state of the component

The type of the component is used to parse its data by the client into a specific UI.

# State of component
The state of the component can be change by both the node and the client. 

## Client
The client parse the json file into a list of graphical component, these graphical components are binding to the data object of the component. Each time the user graphically interact with the component, the state is automatically updated (just on the client). The client can use a "request" component to send the whole state or specific state's variables to the node.

## Node
The node can reply with a specific message to change the state of the component. The message has the following properties:
* **channel**: `node.to.client`
* **recipient**: the recipient of the message
* **action**: setState
* **properties**:
  * **key**: the unique identifier of the component
  * **data**: the new state of the component

# An example
In order to better explain how components work, read the following example:

A node publishes the following components
```json
{
  "type": "input",
  "name": "Hello"
}
```