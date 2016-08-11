1. Component should have a `ROOT/components/<com_componentname>/helpers/association.php` Example [here](https://github.com/joomla/joomla-cms/blob/staging/components/com_content/helpers/association.php)

2. `ROOT/component/<component_name>/helpers/association.php` needs to load `route.php`:
`JLoader::register(<ComponentName>'HelperRoute', JPATH_SITE . '/components/<com_componentname>/helpers/route.php');` Example [here](https://github.com/joomla/joomla-cms/blob/staging/components/com_content/helpers/association.php#L13)

3. Component using Categories with associations should have the method `getCategoryAssociations` in `ROOT/component/<component_name>/helpers/association.php`. Example [here](https://github.com/joomla/joomla-cms/blob/staging/components/com_content/helpers/association.php#L33)

4. Component with associated items should have `$associationsContext` and `$typeAlias` defined in the model concerned. Example [here](https://github.com/joomla/joomla-cms/blob/staging/administrator/components/com_content/models/article.php#L35) and [here](https://github.com/joomla/joomla-cms/blob/staging/administrator/components/com_content/models/article.php#L43)

5. Component should have a `ROOT/administrator/components/<com_componentname>/helpers/html/"item".php` with the method `association()`. Example [here](https://github.com/joomla/joomla-cms/blob/staging/administrator/components/com_content/helpers/html/contentadministrator.php#L28)

6. Component should have in back-end specific `modal_associations.php` views for the item, parallel to the edit view. Example [here](https://github.com/joomla/joomla-cms/tree/staging/administrator/components/com_content/views/article/tmpl)

7. The item's `view.html.php` should make readonly the language and catid (when present) when the modal is used.
Example [here](https://github.com/joomla/joomla-cms/blob/staging/administrator/components/com_content/views/article/view.html.php#L61)

8. Edit modals have to use `&tmpl=component` by implementing an EDIT functionnality in `ROOT/administrator/components/<com_componentname>/models/fields/modal/<item>`, not only a Select. Example: [here](https://github.com/joomla/joomla-cms/tree/staging/administrator/components/com_content/models/fields/modal)
