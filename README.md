# Technical Maintenance Request Management System v2.0.0

## Quick Start
Double-click src/index.html - works immediately, no server.

## Login (username saved only, password NEVER saved)
- admin / Admin123! - مدير نظام
- manager / Manager123! - مدير إدارة
- head / Head123! - رئيس قسم
- eng1 / Eng123! - مهندس
- tech1 / Tech123! - فني
- emp1 / Emp123! - موظف

On logout, username stays filled, password is cleared. On login, password field is cleared.

## 6 Main Screens (permission-based)
1 Dashboard - stats for all screens, indicators, improvement suggestions, XLSX/PDF export
2 Control Panel - Company Data (logo shows in header + login + print), Theme (primary/secondary/font, instant), Users & Permissions (5 types), Permissions matrix (add/edit/delete/export/view), Departments/Sections/Units/Branches, Maintenance Types, Groups, Printers & Inks, Form Design & Printing
3 Maintenance Requests - New Request, My Requests, Distribute (manager assigns to engineer/technician), Assigned Tasks (done vs pending)
4 Reports - global filters (date, status, priority, branch, category, technician, search), form template from Control Panel, Local Print / Print to PDF, XLSX/PDF, paper A4/A5/A3
5 Backup - Full DB export (all screens/windows/data) JSON + XLSX summary + Restore
6 Executive Summary & Help + AI Diagnostics tool (error log, fix)
+ Assets - Add/Edit/Delete + print/export

## Printing (all screens)
Paper selector A4/A5/A3 -> Local Print (local printer) or Print to PDF (Save as PDF). Header = company data + logo. Footer = tagline centered + IT Dept right + form/report name left.

## XLSX / PDF
Every screen: Export XLSX (Excel-compatible) + Export PDF (via print). Import XLSX via CSV file picker in Control Panel lists.

## Structure
src/index.html, src/assets/css/style.css, src/assets/js/store.js (only localStorage), utils.js, ai-diagnostics.js, app.js
Version 2.0.0 - November 2026 - Offline Intranet
