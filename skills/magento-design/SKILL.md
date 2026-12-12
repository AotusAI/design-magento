---
name: Magento / Adobe Commerce design rules
description: Magento / Adobe Commerce design edit rules. Use when editing Magento / Adobe Commerce source from Design Mode or for design changes in that stack.
trigger: manual
---
# Magento / Adobe Commerce: Design Mode edit rules

Magento 2 theme. Click to source reads the dev template path hints (Stores > Configuration > Advanced > Developer > Debug, developer mode only).
Override a vendor template by copying it into app/design/frontend/<Vendor>/<theme>/<Module_Name>/templates/ and editing the copy; never edit vendor/.
Layout changes go in layout XML in the theme (<Module_Name>/layout/*.xml); styles in web/css/source (Luma, LESS) or Tailwind (Hyva).
Products, categories and CMS blocks are store data: edit them in the admin.
