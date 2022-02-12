A .skript file is the main file type for skripts saved in Skriptus. They are basically JSON files, with a specific structure. Let's take a look at a shortened version of the default startup.skript file, located at `config/startup.skript`:

```json
{
	"name": "Example Skript",
	"GUID": "00000000000000000000000000000000",
	"content": [
		{
			"type": "scene",
			"text": "INT. At the dinner table"
		},
		{
			"type": "character",
			"text": "Mark"
		},
		{
			"type": "dialogue",
			"text": "Hey."
		}
	]
}
```

To understand how .json files work, take a look at [this tutorial](https://www.w3schools.com/js/js_json_intro.asp) or [json.org](json.org).
At the root of the json object, there is some information about the skript itself, for example its `name`, `GUID` and its `content`. The `content` object stores all of the written text, for example scenes, characters and dialogues. We conveniently call the elements stored in `content` "elements". Every element has a `type` and a `text` attribute. This structure makes it more easy to extend Skriptus. To find out more about the types used in skripts, take a look at [Types in Skriptus](https://github.com/nojasm/skriptus/wiki/Types-in-Skriptus)