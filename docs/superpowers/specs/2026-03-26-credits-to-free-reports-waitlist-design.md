# Credits to Free Reports + Waitlist

## Summary

Replace the credits-based usage system (5/20 credits, 24h auto-refill, variable cost per mode) with a simple "2 free reports" model. After the 2 free reports, show a paywall modal with $19/mo pricing and a "join the waitlist" CTA. No Stripe integration — the waitlist measures purchase intent before building billing.

## Approach

Repurpose the existing credits system. Set `max_credits = 2` for all users, remove auto-refill, make every action cost 1 credit. Rename "credits" to "reports" in UI only. The DB column stays as `credits` to avoid unnecessary migration complexity.

## What Counts as a Report

- Generate Ideas = 1 report (regardless of regular/deep mode)
- Validate Idea = 1 report (regardless of regular/deep mode)
- Both guests and registered users get 2 free reports

---

## Section 1: Database & Backend

### Migration (new SQL file)

```sql
-- Cap all existing users at 2 reports
UPDATE profiles SET max_credits = 2, credits = LEAST(credits, 2);

-- Waitlist table
CREATE TABLE waitlist (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  email TEXT NOT NULL,
  user_id UUID REFERENCES auth.users(id),
  created_at TIMESTAMPTZ DEFAULT now()
);

-- RLS: authenticated users can insert
ALTER TABLE waitlist ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can join waitlist" ON waitlist FOR INSERT TO authenticated WITH CHECK (true);
```

### Modify `try_deduct_credit` / `try_deduct_credits` RPC functions

Remove the 24h auto-refill logic. The functions should:
1. Check if credits > 0
2. Decrement by 1
3. Return true/false
4. Do NOT set `credits_reset_at`

### AuthContext changes

- Guest signup: `max_credits = 2` (was 5)
- Registered signup: `max_credits = 2` (was 20)
- `upgradeGuest`: stop resetting credits to 20. Just update email/password, preserve current report count as-is. Remove `credits`, `max_credits`, `credits_reset_at` from the update call.

---

## Section 2: Hook Changes (`useCredits.ts`)

### Remove
- `resetAt` state and `credits_reset_at` fetch from DB query
- Entire countdown timer `useEffect`
- Client-side auto-refill check (the block that resets credits if `credits_reset_at` has passed)
- `resetAt` and `timeLeft` from returned object

### Keep
- `credits`, `maxCredits`, `loading`, `hasCredits`, `deductCredit`, `refreshCredits`

### Add
- `reportsUsed: maxCredits - credits` (convenience for UI)
- `maxReports: maxCredits` (alias for clarity)

---

## Section 3: Research Mode Toggle (`ResearchModeToggle.tsx`)

- Remove the `1 credit` and `3 credits` labels from Regular and Deep buttons
- Keep the toggle itself — mode selection is still a feature

---

## Section 4: Paywall Modal (new component)

### New file: `src/components/UpgradeModal.tsx`

Triggers when a user with 0 credits tries to Generate or Validate.

**Contents:**
- Header: "You've used your 2 free reports"
- Pricing display: "$19/mo — Unlimited reports, AI advisor, idea backlog"
- CTA: "Join the waitlist for unlimited access"
- If guest (no email on profile): show email input field before the button
- If registered: auto-use profile email, one-click join

**Behavior:**
- On click: insert email + user_id into `waitlist` table
- Show success toast: "You're on the list! We'll notify you when unlimited launches."
- Close modal

**Integration:**
- `GenerateIdeas.tsx` and `ValidateIdea.tsx`: replace `toast.error("You're out of credits...")` with opening the UpgradeModal
- Modal receives `open` / `onOpenChange` props, controlled by parent

---

## Section 5: UI Updates

### ProfileSheet.tsx
- Rename "Credits" to "Free Reports"
- Change display from `{credits} / {maxCredits}` to `{maxCredits - credits} / {maxCredits} used`
- Remove countdown timer section
- Replace explanation text: "You get 2 free reports. Upgrade for unlimited access."
- Change account type from "Guest (5 credits)" / "Registered (20 credits)" to "Free Plan (2 reports)"
- Remove `Clock` icon import

### Landing.tsx (pricing section, lines ~451-479)
- Keep existing pricing card (already shows "2 reports free" and "$19/month")
- Add a secondary "Join the waitlist" button below the pricing card for users who want to signal paid interest

### GenerateIdeas.tsx and ValidateIdea.tsx
- Remove `(1 credit)` / `(3 credits)` from button labels
- Just show "Start Research" and "Start Validation"

### GuestUpgradeBanner.tsx
- No changes needed

---

## Files Changed

| File | Change Type |
|------|------------|
| New Supabase migration | New |
| `src/components/UpgradeModal.tsx` | New |
| `src/hooks/useCredits.ts` | Edit — remove refill/timer logic, add convenience fields |
| `src/contexts/AuthContext.tsx` | Edit — change credit allocations to 2 |
| `src/components/ProfileSheet.tsx` | Edit — rename credits to reports, remove timer |
| `src/components/ResearchModeToggle.tsx` | Edit — remove credit cost labels |
| `src/pages/GenerateIdeas.tsx` | Edit — remove credit label, add paywall modal |
| `src/pages/ValidateIdea.tsx` | Edit — remove credit label, add paywall modal |
| `src/pages/Landing.tsx` | Edit — add waitlist button to pricing section |
| `try_deduct_credit` RPC (Supabase) | Edit — remove auto-refill logic |

## Out of Scope

- Stripe integration / payment processing
- Subscription management
- Feature gating (deep research as Pro-only)
- Email notifications to waitlist members
