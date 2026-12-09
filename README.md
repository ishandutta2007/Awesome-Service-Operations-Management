# Awesome-Service-Operations-Management

# Top Service Operations Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Dispatch, Scheduling, Field Execution & Service Business Operations*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Service Operations Management**. These tools help field service businesses—HVAC, plumbing, electrical, pest control, landscaping, and general contracting—manage the full operational loop: job intake, scheduling and dispatch, technician execution in the field, quoting, invoicing, and payment collection.

**Examples** include Sage Service Operations, ServiceTitan, Housecall Pro, Jobber, Simpro, FieldEdge, ServiceM8, Workiz, Salesforce Field Service, ServiceNow FSM, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a growing but uneven open-source presence. **OpenFieldPro**, **OpenFieldService**, and **FieldOpt** are the most complete self-hosted options, covering scheduling, dispatch, CRM, and invoicing . **FlexDesk** adds a modern NestJS/React stack with offline-first mobile support . **Odoo Community + OCA Field Service** and **ERPNext** represent the ERP-first approach, where service workflows are one module among many . The gap versus SaaS is polish and depth: no open-source project matches ServiceTitan's pricebook automation or Salesforce Field Service's ecosystem breadth, and most require significant technical ownership to deploy and maintain.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[ServiceTitan](https://www.servicetitan.com/)**  
  The enterprise standard for home service businesses; covers dispatch, pricebook-driven quoting, marketing, payroll, and inventory. Deep vertical specialization for HVAC, plumbing, electrical, and pest control.

- **[Housecall Pro](https://www.housecallpro.com/)**  
  All-in-one field service platform for small-to-mid businesses; combines scheduling, dispatch, estimates, invoicing, and payment collection with a flat-rate price book and material markup tiers.

- **[Jobber](https://www.getjobber.com/)**  
  Quote-centric field service management for small teams; strong on client communication, scheduling, and invoicing, with supplier catalog integration (Home Depot) for material pricing during quoting.

- **[Simpro](https://www.simprogroup.com/)**  
  Enterprise field service platform with a configurable Price Book (pre-builds, labor rates, service fees), cost-centre-based quoting, and auto-calculated labor hours tied to service templates.

- **[FieldEdge](https://www.fieldedge.com/)**  
  Field service management built for HVAC, plumbing, and electrical contractors; emphasizes dispatch efficiency, flat-rate pricing, and QuickBooks integration.

- **[ServiceM8](https://www.servicem8.com/)**  
  Job management for small contractors with plan-based pricing (not per-user); includes quoting, invoicing, job forms, and reporting on revenue by category and material usage.

- **[Workiz](https://www.workiz.com/)**  
  Field service platform for locksmiths, garage door, appliance repair, and similar trades; includes scheduling, dispatch, invoicing, and call tracking.

- **[Salesforce Field Service](https://www.salesforce.com/products/field-service/)**  
  Enterprise field service management built on the Salesforce platform; strong for complex asset service, warranty management, and integration with CRM and ERP data. Heavy customization and implementation effort.

- **[ServiceNow FSM](https://www.servicenow.com/)**  
  Field service management within the ServiceNow platform; suited for IT service management and enterprise asset maintenance rather than trades contracting.

- **[Sage Service Operations](https://www.sage.com/)**  
  Service operations module within Sage's business management suite; covers job costing, scheduling, and field service workflows for Sage ERP customers.

## Open-Source GitHub Projects

- **[OpenFieldPro](https://github.com/niko4244/openfieldpro)**  
  Self-hostable, AGPL-licensed field service management platform with CRM, customers/properties, equipment history, scheduling and dispatch, work orders, estimates, invoicing, payments, documents, service plans, reviews, and reporting. Includes a **dispatcher board** with drag-and-drop assignment, technician lanes, conflict prevention, and a **closeout queue** for start/completion/pricing/invoice handoff. Technician mobile app foundation with offline support. Explicitly states the AGPL core is never limited by users, technicians, customers, jobs, or invoices .

- **[OpenFieldService](https://github.com/clawnify/OpenFieldService)**  
  Production-ready, TypeScript field service management for pest control, HVAC, plumbing, cleaning, landscaping, and more. Built with Preact + Hono + SQLite; runs entirely locally with zero cloud dependencies. Features job scheduling with weekly calendar, technician dispatch, customer CRM, service type catalog with default pricing, invoicing with line items, materials tracking, job checklists, and **offline read-only field access** for schedule and job packets. Positioned as an open-source ServiceTitan/Jobber/Housecall Pro alternative .

- **[FieldOpt](https://github.com/sys-ae/fieldopt)**  
  Enterprise-grade dispatch console designed for dispatchers and field service companies. Runs entirely inside Postgres (PostgREST + HTMX), deployable via Docker Compose, with a browser demo on PGlite. Features **auto-routing** with skill-based matching, capacity management, route criteria/management areas, and a split-pane dispatch console with drag-and-drop assignment, tech timeline, and detachable map. Routing engine evaluates skill, route zone, time availability, distance (haversine), and priority .

- **[FlexDesk](https://github.com/Paulo-BatistaFerraz/flexdesk)**  
  Open-source FSM platform (MIT) built with NestJS, Prisma, PostgreSQL, and React/Next.js. Features job management with status tracking and geofencing, client CRM with leads pipeline, invoicing with Stripe payments, weekly calendar with drag-and-drop scheduling, **offline-first** with IndexedDB sync manager, multi-tenant with row-level security, and Google Maps routing/distance calculations. Role-based access for Admin, Dispatcher, and Technician .

- **[Odoo Community + OCA Field Service](https://github.com/OCA/field-service)**  
  The closest thing to a true open-source FSM stack when Odoo's proprietary Enterprise edition is not an option. OCA modules are AGPL-3.0 and add field service orders, agreements, recurring work, routes, CRM, stock, expenses, signatures, and skills on top of Odoo Community (LGPL v3 core). Handles dispatch, scheduling, inventory, and invoicing in one database. Requires significant technical ownership: module selection, hosting, upgrades, and integrations are your responsibility .

- **[ERPNext](https://github.com/frappe/erpnext)**  
  Open-source ERP (GPL-3.0) that supports service operations through customers, equipment (serialized), maintenance schedules, support issues, stock, and accounting. Not a dispatch-first product: there is no polished dispatcher map, route optimization, or offline technician workflow documented in public sources. Best suited for ERP-first businesses that want service visits connected to sales, inventory, and accounts within one system .

### Additional Strong Open-Source Options

- **SiteTrackr** — FieldOps maintenance platform optimized for technicians working remote sites; features dynamic ticket templates, site-level metadata, visit logging with attachments, offline-first IndexedDB cache, and role-based permissions. Built for telecom/infrastructure rather than trades contracting .
- **Equipment Service for Claude Code** — Postgres database + agent commands (no web frontend) for equipment dealers and distributors managing service contracts, planned maintenance, breakdowns, and warranty claims. Explicitly positioned as an alternative to Salesforce Field Service for the dealer's own installed base, not trades job management .
- **Hibilon Field** — WordPress plugin providing bookings, CRM, quotes, invoices with PDF generation, and a staff Hub PWA. Self-hosted on WordPress with no license key or usage quota. Suitable for very small service businesses already on WordPress .

**Frameworks for building custom systems**: For a **production-ready self-hosted trades FSM**, **OpenFieldPro** (broadest feature set, AGPL) or **OpenFieldService** (simplest deployment, SQLite) are the primary choices. For **dispatch-heavy operations** with auto-routing and skill matching, **FieldOpt** runs entirely in Postgres and has the most sophisticated routing engine among open-source options . For **modern stack teams** wanting React/NestJS with offline mobile, **FlexDesk** provides a clean MIT-licensed foundation . For **ERP-integrated operations**, **Odoo + OCA** is closer to a complete FSM than ERPNext, but both require technical ownership that most small service businesses do not have .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source FSM is not turnkey**: Every project listed requires technical ownership—hosting, upgrades, backups, security, and support. As one comparison noted, "almost no open source project is a finished field service product" . Evaluate maintenance activity, license terms, and your team's capacity before committing.
- **Feature gaps are real**: None of the open-source projects match ServiceTitan's pricebook automation, Salesforce Field Service's asset/warranty depth, or ServiceNow's ITSM integration. OpenFieldPro and OpenFieldService cover the core scheduling-dispatch-invoicing loop; FieldOpt excels at dispatch routing; none provide the full operational depth of mature SaaS platforms.
- **Licensing varies**: OpenFieldPro is AGPL-3.0 (network copyleft implications if you modify and host) , FlexDesk is MIT , ERPNext is GPL-3.0, and OCA modules are AGPL-3.0 while Odoo Community core is LGPL v3 . Verify license compatibility with your distribution model.
- **SaaS platforms** listed have their own pricing, feature tiers, and implementation requirements—ServiceTitan and Salesforce Field Service are enterprise-grade with corresponding implementation costs; Jobber and Housecall Pro serve smaller businesses. Verify current terms before committing.

---

**Made for service business owners, operations managers, and developers evaluating field service management infrastructure.**  
Let's make service operations more open, self-hostable, and operationally transparent.
