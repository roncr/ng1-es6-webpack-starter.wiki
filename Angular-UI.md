#Adding Angualar UI Bootstrap

In order to add [Angular UI](https://angular-ui.github.io/bootstrap/), do the following:

1. Make sure to first [add bootstrap](https://github.com/roncr/ng1-es6-webpack-starter/wiki/Bootstrap).
2. Download Angular UI Bootstrap:

        npm install --save angular-ui-bootstrap

3. Go to `app.js` and import Angular UI:

        import uiBootstrap from 'angular-ui-bootstrap';

        angular.module('app', [
            uiBootstrap
        ])


3. Done. You can try to add a Angular IU component to verify.

        //index.html
        <div uib-dropdown>
            <a href id="simple-dropdown" uib-dropdown-toggle>
                Simple dropdown
            </a>
            <ul class="dropdown-menu" uib-dropdown-menu>
                <li>Item A</li>
                <li>Item A</li>
                <li>Item A</li>
            </ul>
        </div>