_You might be also interested in our [ANY Company](https://github.com/profimedica/Templater/wiki/Ajuro-Template-Processor) - A company listing website._

_You might be also interested in our [Euro Jobit](https://github.com/profimedica/Templater/wiki/Ajuro-Template-Processor) - A job listing website._

_You might be also interested in our [THEY Network](https://github.com/profimedica/Templater/wiki/Ajuro-Template-Processor) - A professional news feed._

_You might be also interested in our [OTB Expert IT](https://github.com/profimedica/Templater/wiki/Ajuro-Template-Processor) - One of thousends of IT companies._

Version 1.0

***
_**For all Developers Community licenced by OTB Expert Business Cloud for free non-commercial use**_
***
### What is this?

A small tool to generate UI for a given JSON. Let your imagination play and think about it.

### How it works?

Drop a JSON !
That's it.

`---------------------------------------------------------------`

Let me create a logical conection before talking about the Drop-a-JSON.

Have you worked with grids? Each column has a presenter and an editor. You can create a Date-type column-editor as a DatePicker, a Boolean-type column-editor like checkboxes. With grids is easy if you know the structure of data you are expecting.

Now let us go back to JSON objects. We want to create a UI compozition based on the structure of any given JSON. We need content agnostic UIs. Think about the advantages: no time spent on dom, styling, copy-paste into template. Now, the UI grows around the JSON. The JSON data gets decorated with UI elements resulting a **UI contained JSON**. Or in other words we just created a **JSON decorator**.

### How it works?

JSON has 6 data types: Object, Array, String, Numeric, Boolean and null.

We travers the first-level elements of the object (the properties of the pbject). The property key has a presenter taht is added to the UI for the name of the key. The value of the same property is re-processed to decide how to consume it based on it's type. This seqvential resursion give us freedom. Our code can work from now on with any JSON of any structure.

### Planned
 For the moment we manually create basic templates and uplod them with a short desctiption so that users can choos them for their own use. You can also submit your templates or templates to we@otb.expert. Next version will be able tou automatically generate the best UI with the intelligence accumulated from hundred of ther web pages.
