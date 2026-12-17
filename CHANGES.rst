Changelog
=========

3.0.0 (unreleased)
------------------

- Migrated to Plone 6.2, Python 3 only (Plone 4 support dropped), based on the work started by @sgeulette on `Plone61`.
  [sgeulette, boulch, chris-adam]
- Replaced RelatedDocs field widget by ContentBrowserWidgetFieldWidget.
  [chris-adam]
- Display the back references of related documents again (RelatedDocsWidget).
  [chris-adam]
- Fixed Plone 6.2 leftovers: SearchableText indexer on Python 3, action icons, batch integer division, select2 upgrade.
  [chris-adam]
- Fixed Plone 6.2 regressions found by the tests: default category created on a GET form, external edit action always shown, registry lists purged, versions table column order, edit form tabs hiding the fields.
  [chris-adam]
- Fixed the related documents links hidden in display mode by the related items pattern (Plone 6.2).
  [chris-adam]
- Added plone.meta configuration (tox, pre-commit, GitHub Actions).
  [chris-adam]
- Switched to PEP 420 native namespace packages.
  [chris-adam]
- Removed the select2 pattern class from the recipient groups display (mockup "query function not defined" error).
  [chris-adam]
- Dropped support for Plone versions below 6.2.
  [chris-adam]
- Dropped support for Python 3.10.
  [chris-adam]
- Rebased the document view template on the Plone 6.2 container view: the clearing divs no longer wrap the appendix viewlet.
  [chris-adam]
- Replaced the image icons with @@iconresolver icons: content types (`plone.icon.contenttype/<type>` records), external edit and view element actions; removed the unused images.
  [chris-adam]
- Added an uninstall profile: external edit action, content type icon records, the dms file types added to the registry lists and to the external editor types.
  [chris-adam]
- Removed what only served Plone versions below 6.2: the Zope 2 `initialize()`, the upgrade steps (profile version 1000).
  [chris-adam]


2.0.3 (2026-03-26)
------------------

- Added view element action on files.
  [cheris-adam]
- Improved document view to add a extra legend content
  [sgeulette]

2.0.2 (2026-03-03)
------------------

- Hidden description on IDmsFile and IDmsAppendixFile.
  [sgeulette]
- Removed duplicate download action
  [chris-adam]

2.0.1 (2026-01-15)
------------------

- Hidden label, show title.
  [chris-adam]

2.0.0 (2026-01-15)
------------------

- Blacked an isorted files
  [sgeulette]
- Made IDmsFile based on IAnnex
  [chris-adam,sgeulette]
- Refactored VersionsTable into an iconified Categorizedtable.
  [chris-adam]

1.13 (2024-03-01)
-----------------

- Removed `collective.z3cform.chosen` dependency.
  [sgeulette]
- Removed grok from viewlets. Commented `dms.changetitle` viewlet definition.
  [sgeulette]
- Removed grok from columns, batch adapter, vocabularies, index.
  [sgeulette]

1.12 (2023-05-12)
-----------------

- Customised dmsdocument view template so the description is inside a span. So it can be displayed as multilines by
  using dms-description class.
  [sgeulette]

1.11 (2023-03-29)
-----------------

- Replaced subscriber grok declaration by zcml.
  [sgeulette]
- Replaced collective.z3cform.chosen widget by collective.z3cform.select2.
  Must remove "chosen" packages in next release.
  [sgeulette]

1.10 (2022-10-28)
-----------------

- Removed pdbpp as dependency.
  [sgeulette]

1.9 (2022-10-28)
----------------

- Made buildout running again.
  [sgeulette]
- Added `DmsDocument.get_mainfiles` to get dmsmainfiles
  [sgeulette]

1.8 (2022-07-01)
----------------

- Corrected UnicodeEncodeError.
  [sgeulette]

1.7 (2022-06-21)
----------------

- Updated columns to work with z3c.table 2.2. Escaped rendering special characters to avoid xss.
  [sgeulette]

1.6 (2021-04-20)
----------------

- RelatedDocs field can handle object_provides criteria.
  [sgeulette]

1.5 (2019-11-25)
----------------

- Added css on some columns.
  [sgeulette]

1.4 (2019-09-20)
----------------

- Made class inheritance clearer.
  [sgeulette]

1.3 (2018-09-24)
----------------

- Use a fade edit pencil to dissuade user click on it.
  [sgeulette]

1.2 (2018-09-05)
----------------

- Changed french translation to avoid confusion.
  [sgeulette]

1.1 (2018-07-23)
----------------

- Remove filerepresentation adapters.
  They are not needed for collective.zopeedit > 1.0.0
  [gotcha]
- Replace restrictedTraverse by getMultiAdapter
  [sgeulette]
- Display related docs with list
  [sgeulette]

1.0 (2017-06-02)
----------------

- Replace collective.z3cform.rolefield by dexterity.localrolesfield. Manual configuration needed. See readme...
  [sgeulette]

0.7 (2017-05-30)
----------------

- Move the signed attribute to collective.dms.scanbehavior.
  [mpeeters]

0.6 (2015-11-24)
----------------

- Removed old sorting attribute. Added dependency. Changed travis config.
  [sgeulette]

0.5 (2015-06-02)
----------------

- Added div with id to fix fields display in edit mode
  [sgeulette]
- Added treating_groups and recipient_groups catalog index.
  [sgeulette]
- Added treating_groups and recipient_groups in p.a.collection columns
  [sgeulette]
- Cleaning on task old stuff
  [cmessiant]
- Don't use AjaxChosenMultiFieldWidget for treating_groups field
  [cmessiant]

0.4 (2015-03-13)
----------------

- Fix fields width to 50% to keep fields on the left of the scan preview
  [sgeulette]
- Test attribute existence to resolve a recatalog problem
  [sgeulette]

0.3 (2014-10-24)
----------------

- Correct wrong metadata name in column
  [sgeulette]
- Add a dmsdocument edit view including documentviewer to complete attributes after batch import.
  [sgeulette]

0.2 (2014-02-26)
----------------

- Update the LocalRolesToPrincipals fields to use zope.schemaevent
  [mpeeters]
- Integrated documentviewer
  [vincentfretin]
- Add signed version
  [vincentfretin, cedricmessiant]
- New default view for all documents
  [vincentfretin, cedricmessiant]
- Allow tasks to be added to document
  [fpeters, vincentfretin, cedricmessiant]

0.1.1 (2013-03-08)
------------------

- Corrected MANIFEST.in

0.1 (2013-03-06)
----------------

- Package created using templer
  [cedricmessiant]
- Added portal types
  [sgeulette]
- Related field
  [davidconvent]
- LocalRolesToPrincipals field
  [gauthierbastien]
