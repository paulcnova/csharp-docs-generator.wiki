
## Table of Contents

* [Template API](#template-api)
* [Base (Namespace) Template API](#base-namespace-template-api)
  * [NamespaceDetails](#namespacedetails)
* [Base (Type) Template API](#base-type-template-api)
* [Event Template API](#event-template-api)
* [Field Template API](#field-template-api)
* [Footer Template API](#footer-template-api)
* [Header Template API](#header-template-api)
* [Method Template API](#method-template-api)
* [Namespace Template API](#namespace-template-api)
* [Navigation Template API](#navigation-template-api)
  * [SidebarView](#sidebarview)
* [Property Template API](#property-template-api)
* [Type Template API](#type-template-api)
  * [MemberList](#memberlist)

## Template API

Each subsection holds it's own global variables available for .ejs templates, with each subsection detailing the name of the variables along with it's type and description.

## Base (Namespace) Template API

The base template that holds the baseline HTML code, setting up the header, footer, CSS links, JS scripts, navigation, and type/namespace. Should share the [type template](#base-type-template-api) template code. `isNamespace` will be false, meaning the template should render `namespace` information.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`isNamespace` as (boolean):** Set to true, this is so that the `namespace` template gets rendered.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`typePath` as (string):** The path to the namespace.

**`types` as ([NamespaceDetails](#namespacedetails)):** The list of types witihn the namespace with it's details and documentation.

**`uris` as (object):** An object containing links to files for further templating.

* **`css` as (string[]):** The list of CSS file links to link in the HTML.
* **`footer` as (string):** The link to the `footer` .ejs file to continue templating for the `footer`.
* **`header` as (string):** The link to the `header` .ejs file to continue templating for the `header`.
* **`namespace` as (string):** The link to the `namespace` .ejs file to continue templating for the `namespace`.
* **`navigation` as (string):** The link to the `navigation` HTML file, returns `--navigation.html` (although the input for output extension will change the extention of this uri).
* **`scripts` as (string[]):** The list of JS file links to link in the HTML.
* **`type` as (string):** The link to the `type` .ejs file to continue templating for the `type`.

### NamespaceDetails

This format is used to give more details for namespace's list of types and their documentation.

**`typeDocs` as ([XmlDocItems](https://github.com/FuLagann/csharp-docs-generator/wiki/XML-Documentation-Items-JSON-Format#xml-documentation-items-xmldocitems)):** The XML comment documentation on the `type`.

**`typeInfo` as ([QuickTypeInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#quicktypeinfo)):** The type information of the `type`.


## Base (Type) Template API

The base template that holds the baseline HTML code, setting up the header, footer, CSS links, JS scripts, navigation, and type/namespace. Should share the [namespace template](#base-namespace-template-api) template code. `isNamespace` will be false, meaning the template should render `type` information.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`isNamespace` as (boolean):** Set to false, this is so that the `type` template gets rendered.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`typePath` as (string):** The type path used to check the type's code and gather the xml documentation.

**`uris` as (object):** An object containing links to files for further templating.

* **`css` as (string[]):** The list of CSS file links to link in the HTML.
* **`footer` as (string):** The link to the `footer` .ejs file to continue templating for the `footer`.
* **`header` as (string):** The link to the `header` .ejs file to continue templating for the `header`.
* **`namespace` as (string):** The link to the `namespace` .ejs file to continue templating for the `namespace`.
* **`navigation` as (string):** The link to the `navigation` HTML file, returns `--navigation.html` (although the input for output extension will change the extention of this uri).
* **`scripts` as (string[]):** The list of JS file links to link in the HTML.
* **`type` as (string):** The link to the `type` .ejs file to continue templating for the `type`.
## Event Template API

The partial template view that revolves around displaying information of `event` members of the `type`.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`codeDeclaration` as (string):** The HTML friendly code for displaying the declaration of the `event` as it would appear in the code.

**`details` as ([FieldInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#fieldinfo)):** The details of the event's code.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`typeInfo` as ([QuickTypeInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#quicktypeinfo)):** The type information of the type where the event resides in.

**`xmlDocs` as ([XmlDocItems](https://github.com/FuLagann/csharp-docs-generator/wiki/XML-Documentation-Items-JSON-Format#xml-documentation-items-xmldocitems)):** The XML comment documentation for the `event` member.

## Field Template API

The partial template view that revolves around displaying information of `field` members of the `type`.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`codeDeclaration` as (string):** The HTML friendly code for displaying the declaration of the `field` as it would appear in the code.

**`details` as ([FieldInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#fieldinfo)):** The details of the field's code.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`typeInfo` as ([QuickTypeInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#quicktypeinfo)):** The type information of the type where the field resides in.

**`xmlDocs` as ([XmlDocItems](https://github.com/FuLagann/csharp-docs-generator/wiki/XML-Documentation-Items-JSON-Format#xml-documentation-items-xmldocitems)):** The XML comment documentation for the `field` member.

## Footer Template API

The partial template view that displays the `footer` content for the `base` template.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`uris` as (object):** An object containing links to files for further templating.

* **`css` as (string[]):** The list of CSS file links to link in the HTML.
* **`scripts` as (string[]):** The list of JS file links to link in the HTML.

## Header Template API

The partial template view that displays the `header` content for the `base` template.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`uris` as (object):** An object containing links to files for further templating.

* **`css` as (string[]):** The list of CSS file links to link in the HTML.
* **`scripts` as (string[]):** The list of JS file links to link in the HTML.

## Method Template API

The partial template view that revolves around displaying information of `method` members of the `type`.

**NOTE:** This Template API also includes constructors.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`codeDeclaration` as (string):** The HTML friendly code for displaying the declaration of the `method` as it would appear in the code.

**`details` as ([FieldInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#fieldinfo)):** The details of the method's code.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`typeInfo` as ([QuickTypeInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#quicktypeinfo)):** The type information of the type where the method resides in.

**`xmlDocs` as ([XmlDocItems](https://github.com/FuLagann/csharp-docs-generator/wiki/XML-Documentation-Items-JSON-Format#xml-documentation-items-xmldocitems)):** The XML comment documentation for the `method` member.

## Namespace Template API

The template that displays the list of types and their descriptions that are contained within the namespace.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`namespacePath` as (string):** The path of the namespace.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`types` as ([NamespaceDetails](#namespacedetails)[]):** The namespace's list of types it contains with details and documentation.

**`uris` as (object):** An object containing links to files for further templating.

* **`css` as (string[]):** The list of CSS file links to link in the HTML.
* **`scripts` as (string[]):** The list of JS file links to link in the HTML.

## Navigation Template API

A template that displays the navigation of all the namespaces and types contained with the API. It does not use the `base` template, this is to set up the CSS links and JS scripts where using the `base` template would include the header and footer in the navigation.

**NOTE:** This template is the only one with an exclusive function ( `displaySidebar` ) that goes through the `sidebarView` and generates the HTML code to display the sidebar.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`displaySidebar` as ([displaySidebar](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#display-sidebar) (function)):** Generates the html code for the sidebar tree view. This will only be available for navigation templates.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`sidebarView` as ([SidebarView](#sidebarview)):** The navigation tree view to generate from.

**`uris` as (object):** An object containing links to files for further templating.

* **`css` as (string[]):** The list of CSS file links to link in the HTML.
* **`scripts` as (string[]):** The list of JS file links to link in the HTML.

### SidebarView

A tree that holds the information for search.js and navigation.

**`children` as ([SidebarView](#sidebarview)[]):** The list of children that will be nested underneath the current SidebarView.

**`link` as (string):** The link to the actual namespace, type, or member.

**`name` as (string):** The name of the namespace, type, or member that the navigation will show.

**`tag` as (string):** The tag used for the searching JS feature, mainly used for internal use.

## Property Template API

The partial template view that revolves around displaying information of `property` members of the `type`.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`codeDeclaration` as (string):** The HTML friendly code for displaying the declaration of the `property` as it would appear in the code.

**`details` as ([FieldInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#fieldinfo)):** The details of the property's code.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`typeInfo` as ([QuickTypeInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#quicktypeinfo)):** The type information of the type where the property resides in.

**`xmlDocs` as ([XmlDocItems](https://github.com/FuLagann/csharp-docs-generator/wiki/XML-Documentation-Items-JSON-Format#xml-documentation-items-xmldocitems)):** The XML comment documentation for the `property` member.

## Type Template API

The partial view template that generates all the information on the `type` that gets built upon the `base` template.

**Helper Functions:** The following are all the helper functions that the template can use.

* **`capitalize` as ([capitalize](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#capitalize) (function)):** Capitalizes the given string, turning hello-world to Hello World.
* **`createAnchorToType` as ([createAnchorToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-anchor-to-type) (function)):** Creates an anchor tag to the type (includes using the type name).
* **`createLinkToType` as ([createLinkToType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-link-to-type) (function)):** Creates a internal or external link to the given type.
* **`createPartial` as ([createPartial](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#create-partial) (function)):** Creates a partial using the type and location to the template file.
* **`getIdFrom` as ([getIdFrom](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-id-from) (function)):** Gets the id from the given details.
* **`getParameterType` as ([getParameterType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#get-parameter-type) (function)):** Gets the parameter type from the given name.
* **`isGenericType` as ([isGenericType](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-API-Helper-Functions#is-generic-type) (function)):** Finds if the given parameter's type is a generic type.

**`codeDeclaration` as (string):** The compiled code declaration of the type so that it can be color coded as if it was on an IDE.

**`details` as ([TypeInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#typeinfo)):** The details of the type that shows the code details and it's members.

**`members` as ([MemberList](#memberlist)):** The list of members used for rendering the members of the type.

**`project` as ([ProjectDetails](https://github.com/FuLagann/csharp-docs-generator/wiki/Project-Details-JSON-Format)):** The content of the project details JSON.

**`uris` as (object):** An object containing links to files for further templating.

* **`constructors` as (string):** The link to the `constructor` .ejs file to continue templating for the `constructor` members of the `type`.
* **`events` as (string):** The link to the `event` .ejs file to continue templating for the `event` members of the `type`.
* **`fields` as (string):** The link to the `field` .ejs file to continue templating for the `field` member of the `type`.
* **`methods` as (string):** The link to the `method` .ejs file to continue templating for the `method` member of the `type`.
* **`properties` as (string):** The link to the `property` .ejs file to continue templating for the `property` member of the `type`.

**`xmlDocs` as ([XmlDocItems](https://github.com/FuLagann/csharp-docs-generator/wiki/XML-Documentation-Items-JSON-Format#xml-documentation-items-xmldocitems)):** The XML comment documentation of the type.

### MemberList

This format is meant to hold the list of members, the type it's a part of, anchored name links to send the user to the top of the list, and a compact-full uris for further templating.

**`linkName` as (string):** The name of the anchor link, used to id the section.

**`list` as ([FieldInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#fieldinfo)[] or [PropertyInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#propertyinfo)[] or [EventInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#eventinfo)[] or [MethodInfo](https://github.com/FuLagann/csharp-docs-generator/wiki/SharpChecker-JSON-Formats#methodinfo)[]):** The list of members used to go through and render the partial view template.

**`type` as (string):** The full named type where the members comes from.

**`uris` as ([CompactFullUris](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-URIs-JSON-Format#compact-full-uris-json-compactfulluris)):** The compact and full partial view templates used for rendering.
