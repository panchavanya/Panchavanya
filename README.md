# Pancha Vanya starter

This is a first-stage React/Vite starter, not the full production platform. It includes a nature-themed public site, category catalogue, farm project overview, enquiry form, Supabase mobile SMS OTP and email/password sign-in, profile editing and a minimal admin view with draft product creation. Checkout, payments, full farm ERP, multilingual content, editing/publishing products in the UI and deployment are not yet implemented.

## Run locally
Install Node.js 20.19+ or 22.12+, then run `npm install` and `npm run dev` in this directory.

## Supabase setup
1. Create a Supabase project. In SQL Editor run `supabase/001_initial.sql` once on a fresh project. Review policies before production.
2. Copy `.env.example` to `.env` and fill in your project URL and public anon/publishable key. Never put service-role keys in the frontend.
3. In Supabase Authentication, enable email/password authentication. Create the owner account in the Supabase dashboard and set a strong password. Disable public sign-ups if only administrators should sign in. Enable Phone in Authentication providers and configure an SMS provider supported by Supabase. Enable new user signups for customer registration. Configure SMS rate limits and CAPTCHA/abuse protection before launch. Test SMS delivery to Indian numbers and check applicable sender registration requirements. SMS charges may apply. Phone OTP creates a customer account for new numbers; admin access still requires a trusted role assignment.
4. In the trusted Supabase SQL editor, find the owner's auth.users ID, then insert an admin role: `insert into public.user_roles(user_id,role) values ('OWNER_UUID','admin');` Replace OWNER_UUID with the actual UUID. Never expose this operation publicly. Sign in with the owner email and password.
5. Admin can create draft products. For this starter, review and publish products using the Supabase dashboard. Farm projects are public planning records; do not put confidential data in them. Admin access to enquiries is restricted by RLS.

## Domain
No domain has been purchased or connected. Verify ownership of panchavanya.com first. Deploy the app to your chosen host with the public environment variables. For Lovable, import/rebuild the project as appropriate, publish it, then connect the domain via More > Domains (paid plan). Follow the DNS records shown by Lovable, preserving existing email records. Set the Supabase Auth site URL and allowed redirect URLs to your actual deployment domain. Test authentication before publishing.

## Before production
This starter is not a complete e-commerce application. Implement and test remaining modules from the master specification, including server-side checkout, payment verification, inventory, role permissions, administrator MFA, privacy policies and operational monitoring. Review all public content, stock photos and farm project descriptions. Images are illustrative remote Unsplash images, not actual farm photos. No database or deployment has been tested in this environment.
