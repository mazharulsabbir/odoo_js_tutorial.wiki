To create a badge counter on the menu in Odoo 16 using JavaScript, you can follow these steps:

1. First, you need to create a new module in Odoo 16. You can do this by going to the Odoo developer mode and creating a new module from the "Apps" menu.

2. Once you have created the module, you can add a new JavaScript file to the module. You can do this by adding the following code to the module's manifest file:

```
{
    ...
    "assets": {
        "web.assets_backend": [
            "your_module_name/static/src/js/your_js_file.js"
        ]
    },
    ...
}
```

Replace `your_module_name` with the actual name of your module and `your_js_file.js` with the name of your JavaScript file.

3. Next, you can add the following code to your JavaScript file to count the number of records:

```
odoo.define('your_module_name.your_js_file', function (require) {
    'use strict';

    var WebClient = require('web.WebClient');
    var session = require('web.session');
    var rpc = require('web.rpc');

    WebClient.include({
        start: function () {
            var self = this;
            rpc.query({
                model: 'your_model_name',
                method: 'search_count',
                args: [[]],
            }).then(function (count) {
                self.set("badgeCount", count);
                self.renderElement();
            });
            return this._super.apply(this, arguments);
        },
    });
});
```

Replace `your_module_name` with the actual name of your module and `your_model_name` with the name of the model you want to count the records for.

4. Finally, you can add the badge counter to the menu by adding the following code to the module's XML file:

```
<template id="assets_backend" name="your_module_name assets" inherit_id="web.assets_backend">
    <xpath expr="." position="inside">
        <script type="text/javascript" src="/your_module_name/static/src/js/your_js_file.js"></script>
    </xpath>
</template>

<template id="web_menu_custom" inherit_id="web.menu">
    <xpath expr="//ul[@id='menuapps']/li[@data-menu-xmlid='your_module_name.menu_root']" position="after">
        <li>
            <a href="#" class="oe_menu_toggler" data-menu-xmlid="your_module_name.menu_root">
                <span class="oe_menu_text">Your Menu Name</span>
                <span class="badge" t-attf-data-count="#{badgeCount}">#</span>
            </a>
        </li>
    </xpath>
</template>
```

Replace `your_module_name` with the actual name of your module and `your_js_file.js` with the name of your JavaScript file. Also, replace `Your Menu Name` with the name you want to display in the menu.

With these steps, you should now have a badge counter on the menu in Odoo 16 that displays the number of records in your model.