# Odoo Custom Module Migration Guide (14.0 to 19.0)

This document provides a comprehensive technical guide for migrating custom Odoo modules from version 14.0 to 19.0. It lists and compares breaking changes, deprecations, and new behaviors relevant to custom module migration, with explicit guidance and code examples.

## Migration from Odoo 14.0 to 15.0

### Python & Backend Changes

*   **Python Version Upgrade:** Odoo 15.0 requires **Python 3.8 or later**. This is a breaking change from Odoo 14.0, which supported Python 3.6 and 3.7. Ensure your development and production environments are updated accordingly.

### ORM & Model Layer Changes

*   **`_name` Attribute is Now Mandatory:** In Odoo 15.0, the `_name` attribute is a **required** attribute for all models. Omitting it will cause an error during module installation.

    ***Before (Odoo 14.0):***
    ```python
    class MyModel(models.Model):
        _description = 'My Model'
    ```

    ***After (Odoo 15.0):***
    ```python
    class MyModel(models.Model):
        _name = 'my.model'
        _description = 'My Model'
    ```

*   **`Command` Namespace for x2many Operations:** A new `Command` namespace has been introduced to replace the old tuple-based commands for `x2many` fields, offering a more readable and explicit syntax.

    ***Before (Odoo 14.0):***
    ```python
    # Creating, updating, and unlinking records
    self.write({
        'child_ids': [
            (0, 0, {'name': 'New Child'}),
            (1, child_id_to_update, {'name': 'Updated Child'}),
            (3, child_id_to_unlink),
        ]
    })
    ```

    ***After (Odoo 15.0):***
    ```python
    from odoo import fields

    # Using the new Command namespace
    self.write({
        'child_ids': [
            fields.Command.create({'name': 'New Child'}),
            fields.Command.update(child_id_to_update, {'name': 'Updated Child'}),
            fields.Command.unlink(child_id_to_unlink),
        ]
    })
    ```

### JavaScript & Frontend Framework

*   **Deprecation of Legacy JavaScript Framework:** The old JavaScript framework (based on Widgets) is being deprecated in favor of the new OWL (Odoo Web Library) framework. A `legacy` directory has been introduced to house the old framework's code. While legacy code is still supported, all new development should use OWL.

### View & XML Syntax

*   **`active_test` Context Key:** The `active_test` context key, when set to `False`, allows a search to include archived records. This is now used in some internal views (e.g., to show inherited views, whether active or not). This is a feature to be aware of rather than a breaking change.

### Security & Access Control

*   **More Restrictive Access on `ir.model`:** The `ir.model`, `ir.model.data`, and `ir.model.fields` models now have more restrictive default access rights for the `base.group_user` group. If your custom modules need to read this data, you may need to add explicit access rights.

## Migration from Odoo 15.0 to 16.0

### JavaScript & Frontend Framework

*   **Complete Removal of the Legacy JavaScript Framework:** The legacy JavaScript framework has been **completely removed**. All custom JavaScript code, especially custom views and fields, **must** be rewritten using the OWL framework. This is the most significant breaking change in this version.

    ***Before (Odoo 15.0 - Legacy Widget):***
    ```javascript
    odoo.define('my_module.MyWidget', function (require) {
        "use strict";
        var AbstractField = require('web.AbstractField');
        var field_registry = require('web.field_registry');

        var MyWidget = AbstractField.extend({ /* ... */ });
        field_registry.add('my_widget', MyWidget);
        return MyWidget;
    });
    ```

    ***After (Odoo 16.0 - OWL Component):***
    ```javascript
    /** @odoo-module **/
    import { registry } from "@web/core/registry";
    import { CharField } from "@web/views/fields/char/char_field";

    export class MyField extends CharField {
        static template = "my_module.MyField";
        // ... OWL component logic
    }
    registry.category("fields").add("my_field", MyField);
    ```

### ORM & Model Layer Changes

*   **`_search` Method Signature Change:** The `_search` method signature has been changed to accept an optional `limit` parameter. If you have overridden the `_search` method, you must update its signature.

    ***Before (Odoo 15.0):***
    ```python
    def _search(self, domain, offset=0, order=None, **kwargs):
    ```

    ***After (Odoo 16.0):***
    ```python
    def _search(self, domain, offset=0, limit=None, order=None, **kwargs):
    ```

## Migration from Odoo 16.0 to 17.0

### Python & Backend Changes

*   **Python Version Upgrade:** Odoo 17.0 requires **Python 3.10 or later**.

### View & XML Syntax

*   **Replacement of Font Awesome Icons:** Font Awesome icons (classes starting with `fa-`) have been completely replaced with the Odoo Icons (`oi-`) library.

    ***Before (Odoo 16.0):***
    ```xml
    <button icon="fa-plus" ... />
    <i class="fa fa-pencil"/>
    ```

    ***After (Odoo 17.0):***
    ```xml
    <button icon="oi-plus" ... />
    <i class="oi oi-pencil"/>
    ```

### ORM & Model Layer Changes

*   **`_get_name` Method Removed:** The `_get_name` utility method (commonly used in `name_get` overrides) has been removed. Logic should be moved to a computed `display_name` field.

## Migration from Odoo 17.0 to 18.0

### ORM & Model Layer Changes

*   **Major ORM Refactoring:** This is the most significant change. The core ORM has been refactored into a new `odoo/orm/` directory. While Odoo provides aliases for backward compatibility (e.g., `odoo.models` points to `odoo.orm.models`), it is best practice to update your imports.
    *   `odoo.models` is now `odoo.orm.models`
    *   `odoo.fields` is now `odoo.orm.fields`
    *   `odoo.api` is now `odoo.orm.decorators`
*   **Simplified `super()` Calls:** When overriding methods like `create` and `write`, you no longer need to pass the class and `self` to `super()`.

    ***Before (Odoo 17.0):***
    ```python
    @api.model
    def create(self, vals):
        # ...
        return super(MyModel, self).create(vals)
    ```

    ***After (Odoo 18.0):***
    ```python
    @api.model
    def create(self, vals):
        # ...
        return super().create(vals)
    ```

### Field Definitions

*   **Removal of `ir.property`:** The `ir.property` model and its fields have been removed and replaced by the new "Properties" field type.

    ***Before (Odoo 17.0):***
    ```python
    property_field = fields.Many2one('ir.property', 'My Property')
    ```

    ***After (Odoo 18.0):***
    ```python
    property_field = fields.Properties('my.property.definition', string='My Properties')
    ```
    This requires a corresponding `ir.property.definition` model to define the available properties.

### API & Method Changes

*   **`safe_eval` Deprecation:** The `odoo.tools.safe_eval.safe_eval` function is deprecated. Use `odoo.tools.misc.str_to_py` instead for evaluating simple Python literals from strings.

## Migration from Odoo 18.0 to 19.0

### Python & Backend Changes

*   **Python Version Upgrade:** Odoo 19.0 requires **Python 3.10 to 3.12**. Support for versions outside this range may be dropped.

### ORM & Model Layer Changes

*   **Removal of `osv` Module:** The legacy `odoo/osv/` directory has been **completely removed**. Any module still inheriting from `osv.osv` or `osv.osv_memory` will fail. These must be refactored to use `models.Model` or `models.TransientModel`.

### API & Method Changes

*   **`_cron_commit_progress` Deprecation:** The `_cron_commit_progress` method in the `ir.cron` model has been deprecated in favor of `_commit_progress`.
