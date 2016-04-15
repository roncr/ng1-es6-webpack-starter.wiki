#Adding Bootstrap

In order to add [Bootstrap](http://getbootstrap.com/), just CSS, do the following:

1. Download bootstrap:

        npm install --save bootstrap

2. Go to `app.js` and import font awesome:

        import 'bootstrap/dist/css/bootstrap-theme.min.css';

3. Done.


## Troubleshooting
If you have issues loading the font files, make sure you have the appropiate loaders:
        
        { 
             test: /\.(eot|svg|ttf|woff(2)?)(\?v=\d+\.\d+\.\d+)?/, 
             loader: 'file', 
             query: { name: 'fonts/[name][hash].[ext]'} 
        }