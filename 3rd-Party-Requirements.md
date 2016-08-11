1. Component should have a `ROOT/components/<com_componentname>/helpers/association.php`

2. Component using Categories with associations should have the method `getCategoryAssociations` in that helper.

3. Component with associated items should have `$associationsContext` and `$typeAlias` defined in the model concerned.

4. Component should have a `ROOT/administrator/components/<com_componentname>/helpers/html/"item".php` with the method `association()`.

5. Component should have in back-end specific `modal_associations.php` views for the item, parallel to the edit view. The `view.html.php` should make readonly the catid (when present) when the modal is used.

6. Edit modals have to use `&tmpl=component` by implementing an EDIT functionnality in `ROOT/administrator/components/<com_componentname>/models/fields/modal/<item>`, not only a Select. Example: [here](https://github.com/joomla/joomla-cms/tree/staging/administrator/components/com_content/models/fields/modal)

7. `ROOT/component/<component_name>/helpers/association.php` needs to load `route.php`:
`JLoader::register(<ComponentName>'HelperRoute', JPATH_SITE . '/components/<com_componentname>/helpers/route.php');`

