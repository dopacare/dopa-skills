# Dopa Skills

Open Agent Skills that teach AI assistants to work with the [Dopa](https://dopa.care) clinic platform and its API.

[Website](https://dopa.care/index-en) · [API documentation](https://dopa.care/endpoints/api) · [Pricing](https://dopa.care/pricing) · [Help Center](https://dopa.care/help/) · [بالعربية](#بالعربية)

## About Dopa

Dopa Care is a cloud platform for running clinics and medical centers. It brings appointments, electronic health records, billing, insurance, inventory, reports and patient communication into one system. It is built Arabic-first and used on desktop, tablet and mobile.

With these skills, an AI assistant can use the Dopa API correctly to:

- Add online booking to a clinic's website or app, using the doctors' real free slots.
- Send leads from contact forms and ad campaigns to the clinic's CRM.
- Answer a manager's questions about bookings, revenue and stock.
- Show patients their appointments and results in a portal.

## Skills

| Skill | Use it to | Access |
|---|---|---|
| [`dopa-api-integration`](skills/dopa-api-integration/SKILL.md) | Connect, authenticate, and handle errors and limits | Setup |
| [`dopa-appointments`](skills/dopa-appointments/SKILL.md) | Find free slots; book, confirm, reschedule and cancel | Read and write |
| [`dopa-patient-management`](skills/dopa-patient-management/SKILL.md) | Look up, register and update patients | Read and write |
| [`dopa-clinical-records`](skills/dopa-clinical-records/SKILL.md) | Read medical records, prescriptions, vitals, labs and radiology | Read only |
| [`dopa-leads`](skills/dopa-leads/SKILL.md) | Register and follow up CRM leads | Read and write |
| [`dopa-clinic-management`](skills/dopa-clinic-management/SKILL.md) | Read clinics, doctors and summaries; manage services and prices | Read and write |
| [`dopa-clinic-finance`](skills/dopa-clinic-finance/SKILL.md) | Read invoices, balances, revenue and expenses | Read only |
| [`dopa-insurance`](skills/dopa-insurance/SKILL.md) | Read accepted insurers; know what the API does not cover | Read only |
| [`dopa-inventory`](skills/dopa-inventory/SKILL.md) | Read products, stock and expiry dates | Read only |
| [`dopa-digital-employees`](skills/dopa-digital-employees/SKILL.md) | Plan Dopa AI Employees inside the application | No API |

## Get started

1. Copy the skill folders you need into your assistant's skills directory. For Claude Code, that is `.claude/skills/` in your project or `~/.claude/skills/` for all projects. Other assistants can use a `SKILL.md` file as instructions.
2. Ask the clinic for a Dopa API credential with only the scopes you need.
3. Keep the credential in an environment variable and test it:

```bash
curl "https://dopa.care/endpoints/api/ping" -H "X-API-Key: $DOPA_API_KEY"
```

The skills do not grant API access by themselves.

## API reference

These skills were written against Dopa API version 1.6. The live [documentation](https://dopa.care/endpoints/api) and [schema](https://dopa.care/endpoints/api/schema) are authoritative. A summary is in [`endpoints.md`](skills/dopa-api-integration/references/endpoints.md).

## Safety

- Never commit API credentials, patient data or real clinic records.
- Confirm with the user before creating, changing or cancelling real records.
- A credential works for one branch and only for its granted scopes.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under the [MIT License](LICENSE).

## بالعربية

<div dir="rtl">

**دوبا** منصة سحابية لإدارة العيادات والمراكز الطبية. تجمع المواعيد والملفات الطبية والفواتير والتأمين والمخزون والتقارير والتواصل مع المرضى في نظام واحد.

يحتوي هذا المستودع على مهارات مفتوحة المصدر تعلّم المساعد الذكي كيف يستخدم واجهة دوبا البرمجية (API) بطريقة صحيحة وآمنة. ومن استخداماتها:

- إضافة الحجز أونلاين إلى موقع العيادة أو تطبيقها، حسب المواعيد المتاحة فعلًا عند الأطباء.
- إرسال العملاء المحتملين من نماذج التواصل والحملات الإعلانية إلى دوبا.
- الإجابة عن أسئلة الإدارة عن الحجوزات والإيرادات والمخزون.
- عرض المواعيد والنتائج للمريض في بوابة خاصة به.

للبدء، انسخ مجلد المهارة التي تحتاجها، واطلب من العيادة مفتاح API بالصلاحيات اللازمة فقط.

[موقع دوبا](https://dopa.care) · [الأسعار](https://dopa.care/pricing) · [تواصل معنا](https://dopa.care/contact-us)

</div>
