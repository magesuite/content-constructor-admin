# MageSuite_ContentConstructorAdmin

## Overview

- Module: `MageSuite_ContentConstructorAdmin`
- Namespace: `MageSuite\ContentConstructorAdmin`
- Package: `creativestyle/magesuite-content-constructor-admin`
- GitLab repo: `magesuite/content-constructor-admin`
- Project: reusable MageSuite module (core of the Content Constructor, "CC", MageSuite's replacement for Page Builder)
- Depends on:
  - `MageSuite_ContentConstructorFrontend`: `content_constructor_content` columns on `cms_page`/`cms_block` (its `db_schema.xml`), `Block\Component`, `Service\MediaResolver`, sort/filter pools, `ProductCarouselDataProvider`, config helper
  - `MageSuite_ContentConstructorAsset`: `Service\AssetLocator` injected into the editor block (legacy, see that package's AGENTS.md)
  - `Smile_ElasticsuiteVirtualCategory` / `Smile_ElasticsuiteCatalogRule`: product condition class and special attributes for product carousel/grid conditions
  - `Magento_Cms`, `Magento_Catalog`, `Magento_Integration` (admin REST token), `Magento_Widget` / `Magento_CatalogWidget` (widget form preference, condition tree)
  - `MageSuite_BrandManagement` (not declared): plugin on `BrandsInterface`, brand configuration provider, `brand_prepare_save` observer
  - `MageSuite_CmsTagManager` (not declared): tags for the CMS Pages Teaser configurator
- Admin config: none of its own (reads `catalog/frontend/grid_per_page`, `admin/url/custom_path`, `design/theme/theme_id`)
- ACL: none of its own; controllers use `Magento_Backend::admin` or `Magento_Catalog::products`
- Config reader: `Helper/Configuration.php`

## Summary

Admin side of the Content Constructor: a Vue 1 page builder (TypeScript sources in `view/adminhtml/src`, compiled bundle committed in `view/adminhtml/web`) embedded in the CMS page, CMS block, product, category and brand edit forms, with a component picker, per-component configurators and previews, custom fields and custom components defined per project, product conditions for carousels and grids, pins (shoppable images), a clipboard and image loading hints. It stores the component list as JSON in `content_constructor_content` (CMS columns, product/category EAV attributes), supports per-store-view overrides with a "use default" switch, and renders an unsaved preview on the storefront through a token-protected controller.

Areas not covered in this file (large module, read from `etc/`, PHP entry points and their direct callees only): the TypeScript/Vue sources of individual configurators and previews, `view/adminhtml/templates/components/configurators/*.phtml` beyond spot checks, `docs/*.md` content, `Test/Functional` and most unit tests.

## Features

### 1. Editor embedding and configuration

- Entry: `Block/Adminhtml/ContentConstructor/Constructor.php` (template `constructor.phtml`), used through virtual types `...\ContentConstructor\{CmsPage,CmsBlock,Product,Category,Brand}` (`etc/di.xml`) that inject `Model/ConfigurationProvider/*`
- Entry: `view/adminhtml/ui_component/{cms_page_form,cms_block_form,product_form}.xml` add the block and a hidden `components` field; category and brand forms are added by `magesuite-content-constructor-category-page` (`category_form.xml`) and `magesuite-brand-management` (`brands_edit_form.xml`)
- Entry: layouts `cms_page_edit`, `cms_block_edit`, `catalog_product_edit/new`, `catalog_category_edit/add` load `css/content-constructor.css` and `js/content-constructor.js`
- Logic:
  - the page type string (`cms_page_form.cms_page_form`, `category_form.category_form`, `brands_edit_form.brands_edit_form`, ...) from the configuration provider tells the JS which sections exist
  - category and brand pages start with a `magento-product-grid-teasers` component in section `grid` when empty
  - project CC settings (columns, breakpoints, custom fields, custom sections) come from the theme's compiled `etc/view.json` (`DataProviders/ContentConstructorConfigDataProvider.php`): first file found walking the default-scope theme (`design/theme/theme_id`) up its parents, no merging
  - `{{media}}` directives in stored data get a resolved `image` URL for the editor (`Helper/ConfigurationMediaResolver.php`)
  - `Plugin/RemapSortingFields.php` (`afterGetExistingComponentsConfiguration`, global, sortOrder 1) maps legacy `order_by` values (`creation_date`, `bestsellers_amount`, `newest_products`) on load
- Gotchas:
  - Vue 1.0.26 and vue-resource are loaded from cdnjs (`view/adminhtml/requirejs-config.js`); `etc/csp_whitelist.xml` allows `cdnjs.cloudflare.com` (MGS-5336: CC missing in admin without it)
  - other packages plug into this block and its config: content-constructor-ai (`afterToHtml`, `afterGetConfig`), content-constructor-scheduler and -visibility (`afterGetConfig` custom fields)

### 2. Component pool and configurators

- Entry: `Model/ComponentsPool.php`, DI `data.components` in `etc/di.xml` (type key → block class, picker name, description)
- Entry: `Controller/Adminhtml/Component/Configurator.php`, `content-constructor/component/configurator/type/<type>` renders the block's `templates/components/configurators/*.phtml` (raw HTML loaded into the Vue modal)
- Logic:
  - picker (`Block/Adminhtml/Picker.php`) lists only entries with a `name`; `picker` and `magento-product-grid-teasers` are hidden
  - product carousel and grid configurators get `ViewModel/ProductConditions.php` (`etc/adminhtml/di.xml`) as `product_conditions_view_model`
  - `magento-widget` (PROS-242) opens `adminhtml/widget/index`; preference `Block/Adminhtml/Widget/Form.php` for `Magento\Widget\Block\Adminhtml\Widget\Form` (global) filters the widget list by the `filter_widgets` request parameter
- Gotchas:
  - a new component needs a DI pool entry, a block, a configurator template, and Vue configurator + preview components registered in `content-constructor.ts`, plus storefront rendering in content-constructor-frontend (see `README.md`)
  - `Configurator`, `Category/Provider`, `Image/Show`, `Token/Generator` and `Token/PreviewSecret` declare no `ADMIN_RESOURCE` and no HTTP method interface

### 3. Build and custom components (NKD-2903, NPW-48)

- Entry: `gulpfile.js`, `gulp/config/*`; `yarn build` (production) bundles `view/adminhtml/src/content-constructor.ts` with rollup into `view/adminhtml/web/js/content-constructor.js`, styles into `web/css`, SVG sprites into `web/images/sprites.svg`
- Logic:
  - `copyCustomComponents` copies every `vendor/**/magesuite-custom-content-constructor-components/` folder into `src/custom-components/` (defaults in `src/_custom-components/`); see `docs/custom-components.md`
  - custom fields per component are declared in the theme's `view.xml` (`docs/custom-fields.md`)
- Gotchas:
  - the compiled bundle is committed; a change in `src/` is live only after `yarn build` and committing `view/adminhtml/web`
  - projects with custom components must build this package themselves, which overwrites the committed bundle in their vendor copy

### 4. Saving components

- Entry: `Observers/PageEditObserver.php` (`cms_page_prepare_save`), `Observers/CategoryEditObserver.php` (`catalog_category_prepare_save`), `Observers/BrandEditObserver.php` (`brand_prepare_save`), all `etc/adminhtml/events.xml`
- Entry: `Plugin/ProductEdit.php`, `aroundInitializeFromData` on `Magento\Catalog\Controller\Adminhtml\Product\Initialization\Helper` (global, sortOrder 1)
- Entry: `Plugin/Cms/Model/Block/AddContentConstructorOnBlockSave.php`, `beforeSetData` on `Magento\Cms\Model\Block` (global, sortOrder 10) copies `components` to `content_constructor_content`
- DB: `cms_page.content_constructor_content`, `cms_block.content_constructor_content` (declared in content-constructor-frontend); EAV `content_constructor_content` (text, store scope) on product and category (`Setup/Patch/Data/AddContentConstructorContentAttribute.php`); product attribute `use_default_components` (`UseDefaultComponentsAttribute.php`)
- Logic:
  - JSON from the hidden `components` field is stored as is; CMS pages also get `content` set to `''`
  - product/category/brand skip the write when `use_default_components` is posted
  - `BrandEditObserver` does nothing for brand-management >= 2.0.0 (that module saves CC content itself)
- Gotchas:
  - the observers and configuration providers still inject the XML mappers without using them (leftover of the layout-XML era)
  - `Setup/Patch/Data/RemoveLayoutUpdateXmlBackupAttribute.php` removed the product/category `layout_update_xml_backup` attribute (MGS-5749)

### 5. Store-view "use default" (MGS-3221, IPET-3582)

- Why: editors must be able to drop a store-view override and fall back to the default CC content
- Entry: `Plugin/Catalog/Model/{Category,Product}/RemoveContentConstructorStoreData.php` and `Plugin/BrandManagement/Model/Brands/RemoveContentConstructorStoreData.php`, `afterAfterSave` on `CategoryInterface`, `ProductInterface`, `BrandsInterface` (global, sortOrder 1) → `Service/RemoveContentConstructorStoreData.php` → `Model/ResourceModel/ContentConstructorAttribute.php`
- Entry: `UiComponents/DataProvider/Product/Form/Modifier/DisableUseDefaultComponentsField.php` (product form modifier pool, `etc/adminhtml/di.xml`, sortOrder 20) shows the checkbox only in store-view scope
- Logic:
  - deletes the EAV value row for `store_id` + `attribute_id` + link field (`row_id` on Adobe Commerce via `MetadataPool`)
  - product reads `product[use_default_components]`, category/brand read top-level `use_default_components` and `store_id`
- Gotchas:
  - runs on every save of the entity in that request; IPET-3582 (English category content lost) was a missing entity filter in this delete, so keep the link-field condition
  - failures are swallowed and logged at `debug` level only
  - for brands it targets `layout_update_xml`, which brand-management 2.x removed; on 2.x this path is a silent no-op (the integration test is skipped there)

### 6. Storefront preview

- Entry: `Block/Adminhtml/Page/Edit/PreviewButton.php` (CMS page form button) → `previewContentConstructor()` in `constructor.phtml`
- Entry: `Controller/Adminhtml/Token/PreviewSecret.php` returns `sha256(<preview secret><configuration>)` (`Service/PreviewSecretProvider.php`); `Controller/Preview/View.php` (frontend route `content-constructor/preview/view`, POST, CSRF check disabled) renders it
- Config: `magesuite/content_constructor_admin/preview_secret`, generated once by `Setup/Patch/Data/GenerateSecretPreviewToken.php`
- Logic:
  - the configuration is turned into layout XML by `Repository/Xml/ComponentConfigurationToXmlMapper.php`, added to a `cms_page_view` page with `1column` layout; the layout cache key includes the configuration hash
  - a wrong token forwards to `noroute`
- Gotchas:
  - the XML mappers survive only for this preview (and for `magesuite-cms-duplicate`)

### 7. Admin REST token for paragraph blocks

- Entry: `Controller/Adminhtml/Token/Generator.php` returns the current admin user's OAuth token, recreated when older than the admin token lifetime (`Service/TokenValidator.php`)
- Logic:
  - the Paragraph component keeps its text in a CMS block; the JS reads it via `rest/all/V1/cmsBlock/<id>` and deletes it via `rest/V1/cmsBlock/<id>` with that bearer token

### 8. Product conditions for carousel and grid (MGS-5798)

- Entry: `Model/ProductConditions/AttributeCatalog.php`, `ViewModel/ProductConditions.php`, Vue `src/components/_product-conditions`
- Logic:
  - attributes, operators (without `<=>`) and options come from `Smile\ElasticsuiteVirtualCategory\Model\Rule\WidgetCondition\Product`; Elasticsuite special attributes with a hidden value element become fixed `== 1` flags
  - stored as a `Magento\CatalogWidget` condition tree in the component's `conditions`; applied on the storefront by content-constructor-frontend (`Model/Product/ConditionsApplier.php`)
- Gotchas:
  - `MageSuite_ContentConstructorAi` reuses `AttributeCatalog` for its prompts and validation; changing its array keys breaks that package

### 9. Editor helpers in the Vue app

- Pins / shoppable images for teaser-based components (KRG-3515, no-fill and outline colours KRG-3557): `src/components/_teaser/pins`
- Clipboard: copy/paste components between pages and environments (MGS-5397): `src/utils/clipboard`
- Image loading hints (RK-2521): advisory badges and one-click fixes for lazy-loaded top images and eager images further down, `src/utils/above-the-fold`; admin only, no storefront effect; no hints on product pages and CMS blocks
- Product teaser data: `Controller/Adminhtml/Component/ProductTeaserData.php` (GET, `Magento_Catalog::products`) loads product tile data by SKU in default-store frontend emulation; `ProductChooser.php` renders a product grid chooser
- Category tree for pickers: `Controller/Adminhtml/Category/Provider.php` → `DataProviders/CategoryPickerDataProvider.php` (one collection query, HAAR-5165; alphabetical sorting per frontend config)

### 10. Logo SVG upload

- Entry: `Plugin/GetAllowedExtensionTypes.php`, `afterGetAllowedExtensions` on `Magento\Theme\Model\Design\Backend\Logo` (`etc/adminhtml/di.xml`, sortOrder 1) and `view/adminhtml/ui_component/design_config_form.xml`
- Logic: allows `svg` for the header logo in Design Configuration (unrelated to CC)

## Dead code

No caller found in `vendor/creativestyle` and `app/code` (PHP, XML, PHTML, TS) for:

- `Block/Adminhtml/CategoryPicker.php` + `templates/category_picker.phtml`, `UiComponents/CategoryPickerProvider.php`, `Service/UiComponentRenderer.php`, `view/adminhtml/ui_component/categories_picker.xml` and its `Model/DataProvider.php` (the Vue category picker uses `Category/Provider` instead)
- `Template/Locator.php` (only `tests/TemplateLocatorTest.php`)
- `Repository/Xml/XmlToComponentConfigurationMapper.php` is injected but unused in production code (only `magesuite-cms-duplicate` and tests use it)
- `Test/Functional/` (Magento MTF, no longer run)

## Known inaccuracies

- `etc/module.xml` lacks `MageSuite_BrandManagement`, `MageSuite_CmsTagManager`, `Smile_ElasticsuiteCatalogRule`, `Magento_Integration`, `Magento_Widget`, `Magento_CatalogWidget`, although classes from them are used; `composer.json` declares no requirements at all
- `Test/Unit/Service/Upgrade/LayoutUpdateCleanerTest.php` tests `Service\Upgrade\LayoutUpdateCleaner`, which no longer exists (removed with the XML migration, MGS-5749)
- `Test/Integration/Helper/ConfigurationTests.php` ends in `Tests.php`, so PHPUnit does not pick it up
- `etc/changelog.xml` ends at 4.19.0 and has no entries for the Magento widget, pins, product conditions and image loading hints
- `package.json` repository URL and name (`content-constructor-frontend`) are stale

## Tests

- `Test/Integration/`: configurator controller, product teaser data, admin token, preview (`Controller/Preview/ViewTest.php`), use-default for product/category/brand, page save observer, CMS block plugin, `AttributeCatalog`, `ProductConditions` view model, data providers, Magento widget block
- `Test/Unit/`: XML mappers, `RemapSortingFields`, config data provider, media resolver, configuration providers
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-content-constructor-admin/Test/Integration/` (run as in `mgs-cli`)
- `yarn lint` for the TypeScript/SCSS sources; the Vue app has no automated tests
