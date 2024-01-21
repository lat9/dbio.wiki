The `ProductsAttribsBasicHandler` supports the import and export of products' option-combinations for your Zen Cart.

| Feature Name                             | Comments                                                     |
| ---------------------------------------- | ------------------------------------------------------------ |
| Export/Import                            | Both                                                         |
| Customized Fields for Export             | &cross;                                                      |
| Export Filters                           | None                                                         |
| Required Columns (aka Fields) for Import |`v_products_model`, `v_products_options_type`, `v_products_options_name`, `v_products_options_values_name`       |
| Database Tables Affected                 | `products_attributes` |
| DbIo Commands                            | &cross;                                                    |

## CSV Column Definitions

This handler's export supplies the following information in each of CSV column:

| Field Name                     | Description                                                  |
| ------------------------------ | ------------------------------------------------------------ |
| v_products_model               | The 'products_model'  associated with the attribute's `products_id`.  Used on import to 'find' the `products_id`. |
| v_products_options_type        | The integer value identifying the 'option_type' defined for `v_products_options_name` . |
| v_products_options_name        | The 'name' associated with the attribute's 'option'. Used on import to 'find' the `options_id`.    |
| v_products_options_values_name | A list (separated by `^`) of currently-defined option-values' names for the named option for the product. Used on import to 'find' the `options_values_id` values. |

## Import Processing

This handler is used to import *new* attribute option-combinations for a product; any option-combinations already present for a product are ignored. For an option-combination to be successfully inserted for a product:

1. There must be a product associated with the specified `v_products_model`.
2. There must be a product-option with the name `v_products_options_name` (of type `v_products_options_type`) in the site's _default_ language.
3. For _each_ of the options' values' names identified in `v_products_options_values_name`:
   - There must be a product-option-value with that name in the site's _default_ language.
   - The option-value must be associated (in the `products_options_values_to_products_options` table) to the named option.

If the above validations are successful for a CSV record, all option-combinations _not currently present_ for the associated product are inserted into the `products_attributes` table, using default values for all fields other than `products_id`, `options_id` and `options_values_id`.