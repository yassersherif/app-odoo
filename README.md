# app-odoo Module Collection (Odoo 20)

> A collection of **55 Odoo 20 modules** from [odooai.cn](https://www.odooai.cn).
>
> Each module directory contains a `__manifest__.py` file and a `static/description/` directory containing application store descriptions, banners, screenshots, and related resources.

## Directory Structure

```text
app-odoo/
  app_xxx/
    __manifest__.py
    models/
    views/
    data/
    security/
    static/description/
      index.html
      index_cn.html
      banner.png
      banner_cn.png
```

## Module List

Modules are grouped by Odoo application category. Descriptions are based on the `summary` field in each module's `__manifest__.py`.

### Sales

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_sale_product_multi_add` | Sales Order Multi Product Add | Add multiple products to sales orders in one operation, with filtering, grouping, and detailed line entry. | 20.0.24.12.03 |

### Inventory

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_purchase_product_multi_add` | Purchase Order Multi Product Add | Add multiple products to purchase orders with filtering, grouping, and detailed line entry. | 20.0.24.12.03 |
| `app_stock_picking_product_multi_add` | Stock Transfer Multi Product Add | Add multiple products to stock transfers in one operation. | 20.0.24.12.03 |
| `app_stock_superbar` | Stock Superbar | Navigate inventory locations and types using a hierarchical tree. Supports transfers, lots, and move lines. | 20.0.25.09.08 |
| `app_stock_superbar_pro` | Stock Superbar Pro | Advanced inventory search with date filtering and hierarchical navigation. | 20.0.25.09.08 |

### Accounting

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_account_invoice_product_multi_add` | Account Invoice Product Multi Add | Add multiple products to customer invoices and vendor bills with filtering and grouping. | 20.0.24.12.03 |
| `app_account_superbar` | Account Superbar Navigator | Hierarchical chart of accounts navigation for journals, journal items, and analytic accounting. | 20.0.26.08.21 |
| `app_account_ztree` | Account Multi-Level Chart Tree | Multi-level parent-child chart of accounts selector using the zTree widget. | 20.0.26.10.08 |
| `l10n_cn_standard_latest` | 2027 Latest China Chart of Accounts | Updated 2027 Chinese chart of accounts, including small-scale taxpayer accounts and multi-level account support. | 20.0.26.10.28 |

### Human Resources

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_hr_expense_superbar` | HR Expense Superbar | Browse employee expenses by department or analytic account. Supports list, kanban, pivot, and graph views. | 20.0.26.05.20 |
| `app_hr_expense_superbar_pro` | HR Expense Superbar Pro | Enhanced HR expense navigation with advanced search capabilities. | 20.0.26.10.23 |
| `app_hr_superbar` | HR Employee Department Navigator | Browse employees by department using hierarchical navigation, advanced search, and organizational charts. | 20.0.24.11.12 |

### Website

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_ai_bard` | Google Gemini AI Integration | Integrates Google Gemini AI into the Odoo AI Center, supporting multiple AI assistants and training. | 20.0.26.10.21 |
| `app_chatgpt` | AI Service Center | Integrates ChatGPT, DeepSeek, Alibaba Qwen, Baidu ERNIE, and other AI services into Odoo. | 20.0.26.10.12 |
| `app_claude` | Claude AI Integration | Adds Claude models, including Opus, Sonnet, and Haiku, to the Odoo AI Service Center. | 20.0.26.10.12 |
| `app_deepseek` | DeepSeek AI Integration | Integrates DeepSeek models, including V3 and R1, for conversational AI. | 20.0.26.10.12 |
| `app_website_blog_editor` | Website Blog Source Code Editor | Edit website pages and blog posts using source code, with bulk editing and SEO optimization. | 20.0.26.10.21 |
| `app_website_blog_superbar` | Website Blog Superbar | Advanced blog search and hierarchical navigation for website blog posts. | 20.0.24.11.12 |
| `app_website_sale_editor` | E-commerce Product Source Code Editor | Edit e-commerce product pages through source code and perform bulk SEO optimization. | 20.0.26.10.14 |

### Point of Sale (POS)

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_pos_superbar` | POS Order Navigator | Browse POS orders by store, salesperson, and status using advanced Superbar search. | 20.0.25.06.10 |

### Technical

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_odoo_sync` | Odoo Instance Data Sync (Odoo 18 to 20) | Read-only synchronization of users and business contacts from an Odoo 18 instance, preserving IDs and XML IDs, supporting incremental and repeatable synchronization. | 20.0.26.10.31 |

### Extra Tools

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_odoo_customize` | Odoo 20 Customization and Enhancement Suite | More than 60 Odoo enhancements covering branding, UI customization, performance, security, development tools, and AI employee features. | 20.0.26.10.29 |
| `app_auto_backup` | Database Auto Backup and Download | Automated Odoo database backups, remote SFTP backups, manual backups, and backup file management. | 20.0.26.09.20 |
| `app_base_company_zchart` | Group Company Multi-Level Chart | Multi-level hierarchical chart for group companies using the zChart widget. | 20.0.25.06.10 |
| `app_base_superbar` | Easy Admin Navigator | Quick hierarchical navigation for menus, views, fields, actions, users, and other administrative items. | 20.0.26.09.15 |
| `app_common` | Odoo AI Common Utilities and Dashboard | Core module providing common utilities, functions, and dashboards for the odooai.cn application suite. | 20.0.26.10.13 |
| `app_contacts_superbar` | Contacts Superbar Navigator | Browse contacts by company, category, and industry using hierarchical navigation. | 20.0.26.10.15 |
| `app_contacts_superbar_pro` | Contacts Superbar Pro | Enhanced contact navigation with company type and date range search. | 20.0.24.12.04 |
| `app_crm_superbar` | CRM Leads and Opportunities Superbar | Browse CRM leads and opportunities by stage, team, and marketing campaign. | 20.0.24.11.12 |
| `app_event_superbar` | Event Advanced Search Superbar | Browse events using hierarchical navigation by event stage and tags. | 20.0.25.06.10 |
| `app_event_superbar_pro` | Event Advanced Search Pro | Advanced event navigation by stage and date using a Superbar sidebar. | 20.0.26.10.25 |
| `app_hr_ztree` | HR Department Tree Component | Parent-child tree selector for HR departments and employees using the zTree component. | 20.0.24.12.09 |
| `app_mail_superbar` | Mail Advanced Search | Browse and search emails using multiple categories and advanced Superbar navigation. | 20.0.24.11.12 |
| `app_module_superbar` | Application Module Navigator | Browse applications and modules using hierarchical category navigation. | 20.0.24.11.12 |
| `app_mrp_superbar` | MRP Manufacturing Order Navigator | Browse manufacturing orders by material availability and work center using advanced search. | 20.0.25.06.10 |
| `app_product_category_zchart` | Product Category Hierarchy Chart | Multi-level product category hierarchy chart supporting N+1 and N+2 level displays. | 20.0.25.02.27 |
| `app_product_superbar` | Product Category Navigator | Browse products by category using hierarchical navigation and advanced search. | 20.0.26.09.09 |
| `app_product_superbar_pro` | Product Category Navigator Pro | Enhanced product category navigation with additional advanced search features. | 20.0.25.04.19 |
| `app_product_ztree` | Product Category Tree Component | Parent-child product category selector using the zTree component. | 20.0.24.12.09 |
| `app_project_superbar` | Project Task Navigator | Browse projects and tasks by company, customer, user, and stage. | 20.0.26.08.18 |
| `app_purchase_superbar` | Purchase Superbar Navigator | Browse purchase orders by vendor using hierarchical navigation. Supports list, kanban, pivot, and graph views. | 20.0.26.08.19 |
| `app_purchase_superbar_pro` | Purchase Order Superbar Pro | Advanced purchase order search by date and vendor. | 20.0.24.12.04 |
| `app_sale_superbar` | Sales Order Superbar | Browse sales orders by customer and sales channel using hierarchical navigation. | 20.0.26.10.31 |
| `app_sale_superbar_pro` | Sales Order Superbar Pro | Advanced sales order navigation by customer and sales channel, with instant and delayed search modes. | 20.0.24.12.04 |
| `app_stock_ztree` | Stock Location Tree Component | Parent-child stock location selector for Many2one fields with hierarchical display. | 20.0.24.12.09 |
| `app_web_enterprise` | Odoo Enterprise UI Enhancement | Enterprise interface enhancements, including a green theme, menu arrows, field underlines, and table separators. | 20.0.26.10.15 |
| `app_web_fullwidth` | Full-Width Form View | Display forms in full-screen, full-width mode with customizable chatter positioning. | 20.0.25.04.05 |
| `app_website_product_superbar` | Website Product Category Superbar | Browse website products by category using hierarchical navigation. | 20.0.24.11.12 |

### Base

| Technical Name | Module Name | Description | Version |
|---|---|---|---|
| `app_base_chinese` | Odoo Chinese Localization Enhancement Suite | Comprehensive Chinese localization enhancements with ready-to-use defaults. | 20.0.26.09.27 |
| `app_mixin_name_en` | Product English Name Mixin | Adds a unified English name field to products using a reusable Mixin approach, along with additional localization defaults. | 20.0.26.05.13 |
| `app_mrp_bom_product_multi_add` | MRP BOM Multi Product Add | Add multiple products to manufacturing bills of materials with filtering and grouping. | 20.0.25.09.16 |
| `app_mrp_production_zchart` | MRP Production Hierarchy Chart | Multi-level manufacturing order hierarchy chart supporting N+1 and N+2 direct subordinate levels. | 20.0.25.08.26 |
| `app_odoo_doc` | Odoo User and Developer Documentation | Provides quick access to Odoo user and developer documentation. | 20.0.26.10.25 |
| `app_saas` | SaaS Cloud Service Client | Provides SaaS services, unified social login (SSO), access to translations, and online module updates. | 20.0.26.10.27 |
| `app_sample` | Odoo Module Development Template | Odoo module development template with more than 170 widget examples and usage samples. | 20.0.24.12.26 |

## Installation Instructions

1. Add this directory to the `addons_path` configuration in your Odoo configuration file.
2. Restart the Odoo service.
3. Open the **Apps** menu and enable Developer Mode.
4. Click **Update Apps List**.
5. Search for the required module using its technical name.
6. Click **Install**. Required dependencies will be installed automatically when available.
7. Some modules may require Odoo Enterprise Edition or additional third-party modules. Always review the module documentation and dependencies before installation.

## Licensing and Support

- **Author:** odooai.cn
- **Official Website:** https://www.odooai.cn
- **Demo Website:** https://demo.odooapp.cn
- **Support Email:** odoo@china.com
- **License:** Determined individually by each module's `license` field in its `__manifest__.py` file (e.g. LGPL-3, OPL-1).

## Important Notes

- This collection contains modules targeting Odoo 20.
- Module compatibility should be verified against the exact Odoo 20 build in use.
- Review dependencies, access rights, security rules, and external integrations before installing.
- Test modules in a development or staging environment before deploying them to production.
- Always create a complete database backup before installing or upgrading modules.
- The module descriptions in this README are summaries and do not replace the official technical documentation.
