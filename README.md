# Cosmetic & Liquid Manufacturing Engineering Calculators

Free, open-source browser calculators and an equipment URS checklist for cosmetic, personal care, daily chemical, and food manufacturing plants.

Built with zero external dependencies so production engineers, plant managers, and operations teams can run calculations offline or directly via GitHub Pages.

## What Is Included

### 1. Filling Line Labor Payback Calculator (`index.html`)
Estimates direct labor ROI when upgrading from manual or semi-automatic filling and capping to an automated packaging line:
- **Inputs:** daily bottle output, working days per year, shift hours, fully loaded hourly wage, current vs. automated headcount, and landed equipment investment.
- **Outputs:** annual direct labor savings, simple payback in months and years, 3-year net labor benefit, and direct labor cost per 1,000 bottles.

### 2. Batch Output & Overfill Giveaway Calculator (`index.html`)
Quantifies product giveaway loss when filling viscous creams, lotions, serums, or liquids with wide volumetric tolerance:
- **Inputs:** batch size (kg), batches per month, label net weight (g), bulk formula cost (USD/kg), current overfill margin (%), target precision margin (%), and tank/line hold-up loss (kg).
- **Outputs:** sellable units per batch before and after tightening tolerance, annual giveaway volume (kg) and cost (USD), and monthly/annual bulk formula savings.

### 3. Equipment URS Checklist (`templates/urs-checklist.md`)
A structured User Requirement Specification (URS) checklist covering formula viscosity, batch volume, wetted contact materials (304 vs. 316L stainless steel), heating/cooling utilities, container specs, and pre-shipment machine testing / FAT criteria.

## Quick Start

1. Download or clone this repository and open `index.html` in any modern web browser.
2. Or enable **GitHub Pages** (`Settings -> Pages -> Deploy from a branch -> main`) to host the calculators as a live static web tool.

## Engineering Reference Guides

These tools accompany practical engineering guides maintained by [StriversMachinery](https://striversmachinery.com/), a Guangzhou-based manufacturer of mixing, emulsifying, water treatment, and selected filling machinery:

- [Free Equipment URS Templates, FAT Checklists & Engineering Resources](https://striversmachinery.com/resources/)
- [How to Write a User Requirement Specification (URS) for Process Equipment](https://striversmachinery.com/knowledge-center/buying-guides/user-requirement-specification-for-process-equipment/)
- [Filling Accuracy Testing Methods for Liquid & Cream Lines](https://striversmachinery.com/knowledge-center/machine-technology-guides/filling-accuracy-testing-methods/)
- [304 vs 316L Stainless Steel for Cosmetic Equipment](https://striversmachinery.com/knowledge-center/buying-guides/304-vs-316l-stainless-steel-cosmetic-equipment/)
- [Inner vs Outer Circulation Vacuum Emulsifying Mixer Guide](https://striversmachinery.com/knowledge-center/machine-technology-guides/inner-outer-circulation-vacuum-emulsifying-mixer/)
- [Air Bubbles in Cosmetic Cream: Causes and Troubleshooting](https://striversmachinery.com/knowledge-center/industry-solutions/cream-contains-too-many-air-bubbles/)
- [Pre-Shipment Machine Testing & Factory Acceptance Test (FAT) Process](https://striversmachinery.com/factory-testing/)

## License

Released under the [MIT License](LICENSE). Contributions, pull requests, and additional process engineering formulas are welcome.
