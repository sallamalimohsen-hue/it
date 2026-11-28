# Technical Maintenance Request Management System v1.0.0
# نظام إدارة طلبات الصيانة الفنية

## تشغيل فوري / Quick Start
1. فك الضغط / Unzip System_Package.zip
2. افتح / Open: src/index.html  (double-click)
3. لا يحتاج سيرفر - يعمل مباشرة / No server needed - works directly in browser
4. للشبكة الداخلية / Intranet: انسخ مجلد src إلى IIS / Nginx وافتح http://helpdesk/

## حسابات تجريبية للاختبار / Demo Accounts (hidden from login - type manually)
- Admin: admin / Admin123!
- Technician: tech1 / Tech123!
- Employee: emp1 / Emp123!
Login screen shows NO demo users - by design (showDemoOnLogin=false).

## البنية / Structure
- src/index.html - التطبيق الكامل
- src/assets/css/style.css - RTL + Arabic + English
- src/assets/js/store.js - LocalStorage isolated (only file touching localStorage)
- src/assets/js/utils.js - normalizeArabic, toCSV, download, storageSize
- src/assets/js/ai-diagnostics.js - AI Diagnostics + Global Error Catcher + Auto-Fix
- src/assets/js/app.js - Full app logic: auth, requests, users, equipment, parts, PM, assets, branches, approvals, reports, backup, i18n, AD simulation, SMTP simulation
- docs/ - Master Handover, CHANGELOG, Build Guide

## المميزات / Features
Login + AD simulation + Fallback, Roles (Admin/Technician/Employee), Requests lifecycle New>Assigned>In Progress>Closed, SLA, Dashboard + Filters, Users + Import, Reports + KPI + CSV, Backup/Restore, Equipment + QR, PM, Parts, Assets + Depreciation + Warranty, Multi-Branch, Approvals, Email/WhatsApp simulation, Mobile, Bilingual RTL, AI Diagnostics.

## ملاحظات أمان / Security
- No demo hints on login. One generic login failure message.
- Break-glass Admin exists. AD Fallback enabled.
- Auto-Fix: backup first, confirm, quarantine - never deletes user data.

## الترحيل / Migration
See docs/Master_Handover_Document - Part 7: store.js contract preserved, DB schema + Node/Python servers ready.
Version: 1.0.0 | Build: November 2026 | Offline Intranet Ready
