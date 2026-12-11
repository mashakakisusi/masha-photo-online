MASHA PHOTO ONLINE - WHATSAPP ORDER UPDATE PREPARATION

This update adds:
- Optional WhatsApp consent checkbox to the customer order form.
- Saving the customer's choice in orders.whatsapp_opt_in.
- Admin visibility of consent and a send button that stays disabled while the Meta template is pending.
- Supabase Edge Function source in ../supabase/functions/send-whatsapp/index.ts.

IMPORTANT CURRENT STATE
The Meta template order_update is still Pending. Do not enable sending until Meta shows Approved.
The admin page currently has WHATSAPP_TEMPLATE_APPROVED=false on purpose.

NEXT STEPS
1. Replace the existing index.html and admin.html on your website with the updated versions in this package. Keep your existing config.js unchanged.
2. New customer orders can then record WhatsApp consent. Existing orders default to false and must not be messaged unless the customer gives consent.
3. In Supabase Edge Functions, update/deploy send-whatsapp using the TypeScript file in ../supabase/functions/send-whatsapp/index.ts.
4. Confirm function secrets include the existing WhatsApp secrets and WHATSAPP_API_VERSION. Supabase provides SUPABASE_URL and SUPABASE_ANON_KEY to Edge Functions in standard projects.
5. Wait for Meta to approve order_update. Confirm the exact language code shown in WhatsApp Manager is `sw`; if Meta displays a different code, update language.code in the function source to match exactly.
6. After approval, change WHATSAPP_TEMPLATE_APPROVED=false to true in admin.html and redeploy the website.
7. Test only with a consenting test recipient first.

SECURITY
- Never place the WhatsApp access token or Supabase service-role key in config.js or browser code.
- The Edge Function uses the signed-in admin JWT and RLS; it does not require a service-role key.
- The customer must explicitly opt in before WhatsApp updates are sent.
