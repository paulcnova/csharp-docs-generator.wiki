
Creating your own premade template is a lot like [customizing the template](https://github.com/FuLagann/csharp-docs-generator/wiki/Customizing-the-Template), but much more involved. The difference is that you must provide templates for the entire [Template URIs JSON](https://github.com/FuLagann/csharp-docs-generator/wiki/Template-URIs-JSON-Format) (`template.json` file). This custom premade template cannot rely on another template as it is essentially the backbone where customizations can also occur, and you need to keep that in mind. If any other part of the template pages is missing, then building documentation will fail.

Once you're done creating every file needed to fulfill the Template URIs JSON and are ready for deployment, zip all the files up into a `.zip` folder. Structure should look as such:

```
v  Template.zip
+--v  css
|  +--> (All CSS files that will get used by the template)
+--v  js
|  +--> (All JS files that will get used by the template)
+--> base.ejs
+--> constructor-compact.ejs
+--> constructor-full.ejs
+--> event-compact.ejs
+--> event-full.ejs
+--> field-compact.ejs
+--> field-full.ejs
+--> footer.ejs
+--> header.ejs
+--> method-compact.ejs
+--> method-full.ejs
+--> namespace.ejs
+--> navigation.ejs
+--> property-compact.ejs
+--> property-full.ejs
+--> template.json
+--> type.ejs
```

Once the zip file has been created, to use it place it online, anywhere that is publically accessible and copy the URL of where it is stored. Using that URL in the `template` input will make the action use your custom premade template.
