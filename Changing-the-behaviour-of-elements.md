The behaviour of an element is described in the `getElements()` function in `src/js/utils.js`. The structure of the returning object is quite simple: It is an array in which every item is a type. Let's take a look at one of these items:

```json
{
	"name": "scene",
	"prettyName": "Scene",
	"class": "skript__scene",
	"nextElement": "character"
}
```
## Structure
### Name
The name is used for identifying this type. Because of this, there should be only one type with this name, otherwise the other elements with the same name will not work correctly.

### PrettyName
This is the text that is displayed in, for example (currently the only example btw.) the context menu, when right-clicking on an element. It can contain emojies, special characters, etc.

### Class
This is the class used by CSS and added to every element when rendering the skript. Should (like `name`) only be used once.

### nextElement
The type (`name`) of the new element to insert when pressing enter at the end of an element. For example, after writing a `scene`, it will automatically insert a `character` and after that a `dialogue`, etc.

## Important note
However, I do not recommend editing these by yourself, but rather opening an issue for a feature request, because if you work with your newly-added element and want to share your skript with other editors, their elements would have to be changed manually too.