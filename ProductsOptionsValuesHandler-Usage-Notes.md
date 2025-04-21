The `ProductsOptionsValuesHandler` supports the import and export of product's' options' values fields for your Zen Cart.

_**Note**_: This handler and its I/O requirements were changed in DbIo v2.0.2. See [this](https://github.com/lat9/dbio/issues/225) GitHub issue for more information.

| Feature Name                             | Comments                                       |
| ---------------------------------------- | ---------------------------------------------- |
| Export/Import                            | Both                                           |
| Customized Fields for Export             | &cross;                                        |
| Export Filters                           | None                                           |
| Required Columns (aka Fields) for Import | `v_products_options_values_id`, `v_language_id`, `v_products_options_values_name`, `v_products_options_id`,  `v_products_options_values_sort_order` |
| Database Tables Affected                 | `products_options_values`, `products_options_values_to_products_options` |
| DbIo Commands                            | Not supported                                  |

## Importing Products' Options' Values

For the import, the CSV **must** contain all the required columns/fields noted above.

1. When importing new records for a multi-language store, the import should be run once per language value.   Otherwise, the `products_options_values_id ` will get "out-of-sync" between the multiple languages.
2. On an import:
   1.  If the `products_options_values_id` value is 0, the import is forced to be an insert. The record is inserted using the specified `language_id` and a `products_options_values_id` that is  calculated as the table's current maximum value (+1).
   2. If the associated `language_id` is not valid for the store, the record's import will be denied.