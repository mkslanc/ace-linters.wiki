This page provides detailed instructions on how to integrate and use the JSON language service with Ace Linters in the Ace Editor. The JSON language service, based on the **VSCode JSON language service**, brings features like autocompletion, validation, and schema-based suggestions to JSON editing in the Ace environment.

#### Introduction

The JSON language service enhances the functionality of editing JSON files by providing real-time code analysis and essential features for productive JSON editing. This includes support for code completion, schema validation, and real-time diagnostics. Leveraging the robust capabilities of the **VSCode JSON language service**, it ensures high compatibility and performance.

#### Configuration

To configure the JSON language service with Ace Linters, you can set it up using module bundlers or directly in the browser using CDN links.

**Option 1: Using Module Bundlers**

Here is an example configuration using module bundlers like Webpack:

```javascript
import * as ace from "ace-code";
import {Mode as JSONMode} from "ace-code/src/mode/json";
import {LanguageProvider} from "ace-linters/build/ace-linters";

// Create a web worker
let worker = new Worker(new URL('./webworker.js', import.meta.url));

// Create an Ace editor
let editor = ace.edit("container", {
    mode: new JSONMode(), // Set the mode of the editor to JSON
    enableBasicAutocompletion: true,
    enableLiveAutocompletion: true
});

// Create a language provider for the web worker
let languageProvider = LanguageProvider.create(worker);

// Register the editor with the language provider
languageProvider.registerEditor(editor);
```

##### Setting Up the Web Worker

To enable the JSON language service in your Ace Editor, you need to configure your `webworker.js` file to register the JSON service.

Here is how you can set up your `webworker.js`:

```javascript
import {ServiceManager} from "ace-linters/build/service-manager";

let manager = new ServiceManager(self);

// Register the JSON service
manager.registerService("json", {
    module: () => import("ace-linters/build/json-service"),
    className: "JsonService",
    modes: "json",
});

// Register the JSON5 service
manager.registerService("json5", {
    module: () => import("ace-linters/build/json-service"),
    className: "JsonService",
    modes: "json5",
});
```

This configuration registers the JSON service for the `json` and `json5` modes, allowing the editor to provide autocompletion, validation, and other language features for JSON files.

**Option 2: Using CDN**

You can also set up the editor directly in the browser using CDN links. Here's an example:

```html
<!-- Include Ace Editor from CDN -->
<script src="https://www.unpkg.com/ace-builds@latest/src-noconflict/ace.js"></script>
<script src="https://www.unpkg.com/ace-builds@latest/src-noconflict/ext-language_tools.js"></script>

<!-- Include Ace Linters from CDN -->
<script src="https://www.unpkg.com/ace-linters@latest/build/ace-linters.js"></script>

<!-- Editor Container -->
<div id="editor" style="height: 200px;">{}</div>

<!-- Initialize the editor -->
<script>
    // Enable autocompletion
    ace.require("ace/ext/language_tools");

    // Create an Ace editor
    var editor = ace.edit("editor", {
        mode: "ace/mode/json", // Set the mode of the editor to JSON
        enableBasicAutocompletion: true,
        enableLiveAutocompletion: true
    });

    // Create a language provider from CDN
    var provider = LanguageProvider.fromCdn("https://www.unpkg.com/ace-linters@latest/build/");

    // Register the editor with the language provider
    provider.registerEditor(editor);
</script>
```

#### Schema Configuration

To enable schema validation and code completion based on JSON schemas, you can configure the language provider in several ways:

**Option 1: Add `$schema` Property in JSON**

Include a `$schema` property at the root of your JSON document to automatically fetch the schema from the specified URL.

```json
{
    "$schema": "https://example.com/path/to/your/schema.json",
    "property1": "value1",
    "property2": "value2"
}
```

**Option 2: Set Global Schemas**

Configure global schemas that will be used across all sessions.
`schema` must be a JSON string, not a JavaScript object. If you have an in-memory schema object, stringify it.

```javascript
provider.setGlobalOptions("json", {
    schemas: [
        {
            uri: "common-form.schema.json",
            // Pass the schema JSON as a string
            schema: JSON.stringify(yourJsonSchemaObject)
        }
    ]
});
```
**Tip:** If your schema already exists as a .json file, load its text (string) rather than parsing it before passing to schema.


Then, link a specific editor session to a schema by its URI:

```javascript
provider.setSessionOptions(editor.session, {
    schemaUri: "common-form.schema.json"
});
```

**Option 3: Set Session Schema URI**

Configure global schemas that will be used across all sessions.

```javascript
provider.setGlobalOptions("json", {
    schemas: [
        {
            uri: "https://example.com/path/to/your/schema.json",
        }
    ]
});
```

Set the schema URI directly for a specific editor session to fetch the schema from the internet:

```javascript
provider.setSessionOptions(editor.session, {
    schemaUri: "https://example.com/path/to/your/schema.json" //this uri should be registered in global options of json service
});
```

#### Usage Examples

Here's how to set up a basic editor instance with the JSON language service in Ace Linters, including schema configuration:

**Using CDN:**

```html
<!-- Include Ace Editor and Ace Linters from CDN -->
<script src="https://www.unpkg.com/ace-builds@latest/src-noconflict/ace.js"></script>
<script src="https://www.unpkg.com/ace-builds@latest/src-noconflict/ext-language_tools.js"></script>
<script src="https://www.unpkg.com/ace-linters@latest/build/ace-linters.js"></script>

<!-- Editor Container -->
<div id="editor" style="height: 200px;">{}</div>

<!-- Initialize the editor -->
<script>
    // Enable autocompletion
    ace.require("ace/ext/language_tools");

    // Create an Ace editor
    var editor = ace.edit("editor", {
        mode: "ace/mode/json", // Set the mode of the editor to JSON
        enableBasicAutocompletion: true,
        enableLiveAutocompletion: true
    });

    // Create a language provider from CDN
    var provider = LanguageProvider.fromCdn("https://www.unpkg.com/ace-linters@latest/build/");

    // Register the editor with the language provider
    provider.registerEditor(editor);
    
    // Register schema uri to use later
    provider.setGlobalOptions("json", {
        schemas: [
            {
                uri: "https://example.com/path/to/your/schema.json",
            }
        ]
    });

    // Optionally, set up schemas
    provider.setSessionOptions(editor.session, {
        schemaUri: "https://example.com/path/to/your/schema.json"
    });
</script>
```

[Dynamic example in sandbox](https://mkslanc.github.io/ace-playground/#validation-against-json-schema)
 
<img src="https://github.com/user-attachments/assets/29ddeb26-c960-42fa-85e2-fec7f2d6ad59" height=400>

#### Troubleshooting

- **Schema Fetching Issues:** Ensure that the schema URL is correct and accessible from your environment. Check for network issues or CORS policies that might prevent fetching schemas from certain domains.

- **Validation Errors:** If validation isn't working as expected, verify that the schema is correctly defined and that the JSON document adheres to the schema's structure.

- **Feature Limitations:** Some features might not perform optimally in the browser due to network delays or configuration issues.

#### Additional Resources

- [JSON Schema Documentation](https://json-schema.org/) - Official JSON Schema website for understanding schema definitions.

- [VSCode JSON Language Service](https://github.com/microsoft/vscode-json-languageservice) - The JSON language service used by VSCode, providing rich language features for JSON.

- [Ace Editor Documentation](https://ace.c9.io/#nav=howto) - Official Ace Editor documentation for further customization and configuration options.
