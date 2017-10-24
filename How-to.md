## Customize parameters

```js
const
  powcss =require('powcss'),
  context =require('powcss/lib/context'),
  Color = require('color');

  powcss().run(
    'div\ color: ${Color('#7743CE').alpha(0.5).lighten(0.5).rgb().string()}',
    'ctx,Color',       // parameters
    [context(), Color] // arguments
  );

```