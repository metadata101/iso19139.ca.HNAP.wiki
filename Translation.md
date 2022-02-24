Correcting a translation is an example of a quick pull-request that can be made directly in GitHub.

1. Login in to GitHub, you will need an account.
2. Navigate to the file you wish to change and click the *edit* icon
3. Use the editor to modify the file.
4. Scroll to the bottom of the page, provide a commit comment and submit.
   
   GitHub will:

   * Create a fork and submit a pull request on your behalf; or
   * Immediately make the change for those with commit access

Although small corrections like this are non-functional you are asked to respect and agree to project [contributing](https://github.com/geonetwork/core-geonetwork/blob/main/CONTRIBUTING.md) polices.

## Presentation of values

* [iso19139.ca.HNAP/loc/eng/codelists.xml](https://github.com/metadata101/iso19139.ca.HNAP/blob/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/eng/codelists.xml)
* [iso19139/loc/eng/codelists.xml](https://github.com/geonetwork/core-geonetwork/blob/main/schemas/iso19139/src/main/plugin/iso19139/loc/eng/codelists.xml)

* [iso19139.ca.HNAP/loc/fre/codelists.xml](https://github.com/metadata101/iso19139.ca.HNAP/blob/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/fre/codelists.xml)
* [iso19139/loc/fre/codelists.xml](https://github.com/geonetwork/core-geonetwork/blob/main/schemas/iso19139/src/main/plugin/iso19139/loc/fre/codelists.xml)

These definitions are formally defined by a third-party, however if using war-overlay technique you may wish to customize these descriptions with additional clarifications for your organization.

Example:
```
    <entry>
      <code>publication</code>
      <label>Publication</label>
      <description>Date identifies when the resource was issued</description>
    </entry>
```
```
    <entry>
      <code>publication</code>
      <label>Publication</label>
      <description>Date à laquelle la ressource est publiée</description>
    </entry>
```

## Translation of plugin labels and tooltips

Internationalization of plugin contents is managed in the `plugin/iso19139.ca.HNAP/loc` folder:

* [iso19139.ca.HNAP/loc/eng](https://github.com/metadata101/iso19139.ca.HNAP/tree/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/eng)
* [iso19139.ca.HNAP/loc/eng/labels.xml](https://github.com/metadata101/iso19139.ca.HNAP/blob/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/eng/labels.xml)
* [iso19139.ca.HNAP/loc/eng/strings.xml](https://github.com/metadata101/iso19139.ca.HNAP/blob/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/eng/strings.xml)

* [iso19139.ca.HNAP/loc/fre](https://github.com/metadata101/iso19139.ca.HNAP/tree/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/fre)
* [iso19139.ca.HNAP/loc/fre/labels.xml](https://github.com/metadata101/iso19139.ca.HNAP/blob/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/fre/labels.xml)
* [iso19139.ca.HNAP/loc/fre/strings.xml](https://github.com/metadata101/iso19139.ca.HNAP/blob/3.12.x/src/main/plugin/iso19139.ca.HNAP/loc/fre/strings.xml)

The iso19139.ca.HNAP values above supplement and override the core-geonetwork `plugin/iso19139/loc/` contents:

* [iso19139/loc/eng](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/eng)
* [iso19139/loc/eng/labels.xml](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/eng/labels.xml)
* [iso19139/loc/eng/strings.xml](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/eng/strings.xml)

* [iso19139/loc/fre](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/fre)
* [iso19139/loc/fre/labels.xml](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/fre/labels.xml)
* [iso19139/loc/fre/strings.xml](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/fre/strings.xml)

Example strings.xml:
```
  <relatedResources>Related services and linked data</relatedResources>
```
```
  <relatedResources>Service disponible et données associées</relatedResources>
```
Example labels.xml:
```
  <element name="code">
    <label>System code</label>
    <description>Code. i.e. EPSG code.</description>
  </element>
```
```
  <element name="code">
    <label>Code du système</label>
    <description>Code. Par exemple, le code epsg.</description>
  </element>
```

## Translation of error messages and warnings 

Check `loc` folders for `schematron-rules-*` files containing error messages and warnings:

* [iso19139/loc/eng](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/eng)
* [iso19139/loc/fre](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/fre)

The iso19139.ca.HNAP `schematron-rules-*` files supplement and override the iso19139 error messages and warnings:

* [iso19139/loc/eng](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/eng)
* [iso19139/loc/fre](https://github.com/geonetwork/core-geonetwork/tree/main/schemas/iso19139/src/main/plugin/iso19139/loc/fre)

Example:
```
  <invalidURLCheck>Online Resource Link Check</invalidURLCheck>
```
```
  <invalidURLCheck>Vérification des URLs</invalidURLCheck>
```
