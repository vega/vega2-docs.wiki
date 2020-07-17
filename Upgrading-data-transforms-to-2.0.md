**This wiki documents Vega version 2. For current Vega documentation, see [vega.github.io/vega](https://vega.github.io/vega/).**

_NOTE that there's [another
page](https://github.com/vega/vega/wiki/Upgrading-to-2.0) that describes
how to update v1 **specs** to work with Vega 2. This page describes changes
to Vega internals, particularly those related to data transforms._

## Upgrading Vega 1 Transforms

In addition to the [minor API changes noted
elsewhere](https://github.com/vega/vega/wiki/Upgrading-to-2.0), there have
been major changes to Vega internals for v2. This means that even a simple
transform will require fairly major revisions, as demonstrated by the
[old (v1)](https://github.com/vega/vega/blob/e8013b855ef8331d1a07b9ef266cc8fc2738e436/src/data/sort.js)
and
[new (v2)](https://github.com/vega/vega/blob/ad4d6d1929ebecd220c6f33dcf67dd2060b70df7/src/transforms/Sort.js)
versions of the basic Sort. Here are the salient differences in v2 that
pertain to data transforms:

 - Most JavaScript has been refactored into
   [CommonJS](http://www.commonjs.org/) modules. For a typical transform,
   this just means adding a few `require()` statements to assign any
   dependencies to local variables.

 - Each transform is embodied as a subclass of
   [Transform](https://github.com/vega/vega/blob/master/src/transforms/Transform.js),
   then registered by [exporting the subclass from the 'transforms'
   module](https://github.com/vega/vega/blob/ad4d6d1929ebecd220c6f33dcf67dd2060b70df7/src/transforms/index.js#L17) so that appears in your JS as, for example, `vg.transforms.Sort`.
   (See below for ways to add a new transform without rebuilding all of
   Vega or modifying its code.)

 - Incoming parameters are defined with `Transform.addParameters`, and
   assigned one of several types:
   ```javascript
   /* Types used in `addParam`, check out the vega 2 transforms to learn more
    * https://github.com/vega/vega/tree/master/src/transforms
    */
   {type: 'value'}         // a simple value (string, boolean, number)
   {type: 'data'}
   {type: 'expr'}           
   {type: 'field'}
   {type: 'custom'}                 // provide custom getter and setter
   {type: 'field', default: null}   // you can provide a default value
   {type: 'value', default: 0}
   {type: 'value', default: false}
   {type: 'array<value>'}
   {type: 'array<field>', default: ['data']}
   ```
   NOTE that there's a [different set of "primitive"
   types](http://json-schema.org/latest/json-schema-core.html#anchor8) used
   in the formal
   [JSON Schema](http://json-schema.org/) that more clearly [documents the expected
   parameters](https://github.com/vega/vega/blob/ad4d6d1929ebecd220c6f33dcf67dd2060b70df7/src/transforms/Sort.js#L25-L41),
   their default values, and any constraints. (Another, more readable intro to JSON
   Schemas is http://spacetelescope.github.io/understanding-json-schema/)

 - There are several flags available in each transform that help Vega to
   efficiently [traverse the graph of possible transforms](https://github.com/vega/vega-dataflow/blob/b319083d031ad1c677810f8682622e922af928f5/src/Graph.js#L164-L196). These are not
   well documented beyond [the code shown
   below](https://github.com/vega/vega-dataflow/blob/b319083d031ad1c677810f8682622e922af928f5/src/Node.js#L9-L14),
   but I've had good results with educated guesswork and examining [similar
   existing
   transforms](https://github.com/vega/vega/tree/ad4d6d1929ebecd220c6f33dcf67dd2060b70df7/src/transforms),
   as well as studying the code in
   [vega-dataflow](https://github.com/vega/vega-dataflow).
   ```javascript
   var Flags = Node.Flags = {
     Router:     0x01, // Responsible for propagating tuples, cannot be skipped.
     Collector:  0x02, // Holds a materialized dataset, pulse node to reflow.
     Produces:   0x04, // Produces new tuples. 
     Mutates:    0x08, // Sets properties of incoming tuples.
     Reflows:    0x10, // Forwards a reflow pulse.
     Batch:      0x20  // Performs batch data processing, needs collector.
   };
   ```
   These flags are false by default, but can be set to true by calling a
   series of corresponding functions on the transform before returning from
   your class's constructor function, for example:
   ```javascript
   return this.router(true).produces(true);
   ```
   ```javascript
   return this.router(true)
              .reflows(true)
              .mutates(true);
   ```

 - The heart of your v1 transform will become an inner function 
   `transform` assigned to its subclass [as shown here](https://github.com/vega/vega/blob/ad4d6d1929ebecd220c6f33dcf67dd2060b70df7/src/transforms/Sort.js#L14-L21). 

 - Most transforms will manipulate data in a new, [streaming
   form](https://github.com/vega/vega-dataflow/blob/master/README.md)
   instead of the simple "materialized" data used in v1. The `input` object
   passed to the inner `transform` function carries added tuples
   (`input.add`), modified tuples (`input.mod`) and removed typles
   (`input.rem`) that your code can manipulate and return.
   

## Additional Javascript Tools Required

If you're planning to make changes to Vega, _or_ to build compatible code
like data transforms, there are some tools you'll need to install for
bundling and managing its [CommonJS](http://www.commonjs.org/) modules.

 - [Node.js](https://nodejs.org/)
 - [npm (Node Package Manager)](https://www.npmjs.com/#getting-started)
 - [browserify](http://browserify.org/)
 - [watchify](https://github.com/substack/watchify) (if you want to
   auto-bundle modules after any code edits)
 - [package.json] (just a file, but it's a very important one)

There are lots of tutorials on the web for these tools -- [here's one I
particularly
like](http://spapas.github.io/2015/05/27/using-browserify-watchify/) -- so
we won't go into great detail here. But once you have the general idea,
it's useful to see a [working package.json
file](https://github.com/OpenTreeOfLife/tree-illustrator/blob/master/stylist/package.json)
for an app that includes custom transforms. This makes it easy to install
all the required dependencies with npm, including "shims" for JS scripts that
weren't written as CommonJS modules.


## Using Transforms With Prebuilt Vega

There is apparently a plugin system in the works for transforms, but for
now the general assumption is that you'd add them to vega's source code and
bundle it with browserify.

But if you'd rather not fork Vega to add your own transforms, it's still
possible to build and use "third-party" transforms separately, by taking
advantage of CommonJS modules. Simply [include vega and your transforms
using `require()`, then register your custom transforms with vega](https://github.com/OpenTreeOfLife/tree-illustrator/blob/806b88d9008cc041f129d12de107309e52f84ebd/stylist/src/stylist.js#L8-L23).


