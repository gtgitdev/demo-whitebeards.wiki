Install sourcemap explorer 
`npm install -g source-map-explorer`

Prod build with sourcemaps
`ng build "--prod" "--sourceMap=true"`

View relevant sourcemaps, where main.c… is the compiled js file
`source-map-explorer main.ce1f12eb162549fb41a5.js`

