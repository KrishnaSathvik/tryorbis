# Credits to Free Reports + Waitlist Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the credits-based usage system with 2 free reports + a $19/mo waitlist paywall, so we can measure purchase intent before building billing.

**Architecture:** Repurpose existing `credits` column (max=2, no refill). New `waitlist` table in Supabase. New `UpgradeModal` component shown when reports exhausted. UI copy changes from "credits" to "reports" throughout.

**Tech Stack:** React, TypeScript, Supabase (Postgres + RLS), shadcn/ui Dialog, Sonner toasts, Lucide icons

---

## File Map

| File | Action | Responsibility |
|------|--------|---------------|
| `supabase/migrations/20260326100000_free_reports_waitlist.sql` | Create | Migration: cap credits to 2, remove refill from RPC, create waitlist table |
| `src/hooks/useCredits.ts` | Modify | Remove refill/timer logic, add `reportsUsed` and `maxReports` |
| `src/components/UpgradeModal.tsx` | Create | Paywall modal with waitlist signup |
| `src/contexts/AuthContext.tsx` | Modify | Change credit allocations from 5/20 to 2/2 |
| `src/components/ProfileSheet.tsx` | Modify | Rename credits to reports, remove timer |
| `src/components/ResearchModeToggle.tsx` | Modify | Remove credit cost labels |
| `src/pages/GenerateIdeas.tsx` | Modify | Remove credit labels, wire UpgradeModal |
| `src/pages/ValidateIdea.tsx` | Modify | Remove credit labels, wire UpgradeModal |
| `src/pages/Landing.tsx` | Modify | Add waitlist button to pricing section |
| `src/integrations/supabase/types.ts` | Modify | Add `waitlist` table type |

---

### Task 1: Supabase Migration — Cap Credits + Waitlist Table

**Files:**
- Create: `supabase/migrations/20260326100000_free_reports_waitlist.sql`

- [ ] **Step 1: Create the migration file**

```sql
-- 1. Cap all existing users to 2 free reports
UPDATE public.profiles SET max_credits = 2, credits = LEAST(credits, 2), credits_reset_at = NULL;

-- 2. Change default for new users
ALTER TABLE public.profiles ALTER COLUMN max_credits SET DEFAULT 2;
ALTER TABLE public.profiles ALTER COLUMN credits SET DEFAULT 2;

-- 3. Replace handle_new_user — both guests and registered get 2 reports
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path TO 'public'
AS $function$
DECLARE
  _display_name text;
BEGIN
  _display_name := COALESCE(NEW.raw_user_meta_data->>'display_name', 'Anonymous');

  INSERT INTO public.profiles (user_id, display_name, email, credits, max_credits)
  VALUES (NEW.id, _display_name, NEW.email, 2, 2);

  RETURN NEW;
END;
$function$;

-- 4. Replace try_deduct_credits — no auto-refill, no reset timer
CREATE OR REPLACE FUNCTION public.try_deduct_credits(p_user_id uuid, p_amount integer DEFAULT 1)
RETURNS boolean
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path TO 'public'
AS $function$
DECLARE
  _current_credits integer;
BEGIN
  SELECT credits
  INTO _current_credits
  FROM profiles
  WHERE user_id = p_user_id
  FOR UPDATE;

  IF NOT FOUND THEN
    RETURN false;
  END IF;

  IF _current_credits < p_amount THEN
    RETURN false;
  END IF;

  UPDATE profiles
  SET credits = credits - p_amount
  WHERE user_id = p_user_id;

  RETURN true;
END;
$function$;

-- 5. try_deduct_credit wrapper stays the same (calls try_deduct_credits with 1)
-- No change needed — it already delegates.

-- 6. Create waitlist table
CREATE TABLE IF NOT EXISTS public.waitlist (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  email text NOT NULL,
  user_id uuid REFERENCES auth.users(id),
  created_at timestamptz DEFAULT now()
);

ALTER TABLE public.waitlist ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Authenticated users can join waitlist"
  ON public.waitlist
  FOR INSERT
  TO authenticated
  WITH CHECK (true);

CREATE POLICY "Anon users can join waitlist"
  ON public.waitlist
  FOR INSERT
  TO anon
  WITH CHECK (true);
```

- [ ] **Step 2: Apply the migration locally**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npx supabase db push`
(Or apply via Supabase Dashboard SQL editor if using hosted Supabase directly)

- [ ] **Step 3: Commit**

```bash
git add supabase/migrations/20260326100000_free_reports_waitlist.sql
git commit -m "feat: migration to cap credits at 2, remove refill, add waitlist table"
```

---

### Task 2: Simplify `useCredits` Hook

**Files:**
- Modify: `src/hooks/useCredits.ts`

- [ ] **Step 1: Rewrite the hook to remove refill/timer logic**

Replace the entire file with:

```typescript
import { useState, useEffect, useCallback } from "react";
import { supabase } from "@/integrations/supabase/client";
import { useAuth } from "@/contexts/AuthContext";

export function useCredits() {
  const { user } = useAuth();
  const [credits, setCredits] = useState<number | null>(null);
  const [maxCredits, setMaxCredits] = useState<number>(2);
  const [loading, setLoading] = useState(true);

  const fetchCredits = useCallback(async () => {
    if (!user) { setCredits(null); setLoading(false); return; }
    const { data } = await supabase
      .from("profiles")
      .select("credits, max_credits")
      .eq("user_id", user.id)
      .single();
    if (data) {
      setCredits(data.credits ?? 0);
      setMaxCredits(data.max_credits ?? 2);
    }
    setLoading(false);
  }, [user]);

  useEffect(() => { fetchCredits(); }, [fetchCredits]);

  const deductCredit = useCallback(async () => {
    if (!user || credits === null || credits <= 0) return false;
    const { data: deducted, error } = await supabase.rpc('try_deduct_credit', { p_user_id: user.id });
    if (error || !deducted) return false;
    setCredits(prev => (prev !== null ? prev - 1 : null));
    setTimeout(() => fetchCredits(), 100);
    return true;
  }, [user, credits, fetchCredits]);

  const refreshCredits = useCallback(() => fetchCredits(), [fetchCredits]);

  return {
    credits: credits ?? 0,
    maxCredits,
    reportsUsed: maxCredits - (credits ?? 0),
    maxReports: maxCredits,
    loading,
    hasCredits: (credits ?? 0) > 0,
    deductCredit,
    refreshCredits,
  };
}
```

- [ ] **Step 2: Verify the app still compiles**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run build 2>&1 | head -30`
Expected: May show errors in ProfileSheet (references `timeLeft`) — that's expected, fixed in Task 5.

- [ ] **Step 3: Commit**

```bash
git add src/hooks/useCredits.ts
git commit -m "refactor: simplify useCredits hook — remove refill timer, add reportsUsed"
```

---

### Task 3: Create `UpgradeModal` Component

**Files:**
- Create: `src/components/UpgradeModal.tsx`

- [ ] **Step 1: Create the paywall modal**

```tsx
import { useState } from "react";
import { Dialog, DialogContent, DialogHeader, DialogTitle } from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { useAuth } from "@/contexts/AuthContext";
import { supabase } from "@/integrations/supabase/client";
import { toast } from "sonner";
import { Sparkles, ArrowRight } from "lucide-react";

interface UpgradeModalProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;
}

export function UpgradeModal({ open, onOpenChange }: UpgradeModalProps) {
  const { user, profile, isGuest } = useAuth();
  const [email, setEmail] = useState("");
  const [loading, setLoading] = useState(false);
  const [joined, setJoined] = useState(false);

  const handleJoinWaitlist = async () => {
    const waitlistEmail = isGuest || !profile?.email ? email.trim() : profile.email;
    if (!waitlistEmail) {
      toast.error("Please enter your email");
      return;
    }

    setLoading(true);
    try {
      const { error } = await supabase.from("waitlist").insert({
        email: waitlistEmail,
        user_id: user?.id ?? null,
      });
      if (error) throw error;
      setJoined(true);
      toast.success("You're on the list! We'll notify you when unlimited launches.");
    } catch (err: any) {
      if (err.message?.includes("duplicate")) {
        toast.info("You're already on the waitlist!");
        setJoined(true);
      } else {
        toast.error("Something went wrong. Please try again.");
      }
    } finally {
      setLoading(false);
    }
  };

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent className="sm:max-w-md rounded-[24px]">
        <DialogHeader>
          <DialogTitle className="font-nunito text-xl text-center">
            You've used your 2 free reports
          </DialogTitle>
        </DialogHeader>

        <div className="space-y-6 pt-2">
          {/* Pricing display */}
          <div className="rounded-2xl border border-border/60 bg-secondary/30 p-6 text-center space-y-3">
            <div className="h-12 w-12 rounded-2xl bg-primary/10 flex items-center justify-center mx-auto">
              <Sparkles className="h-6 w-6 text-primary" />
            </div>
            <div>
              <div className="flex items-baseline justify-center gap-1">
                <span className="text-3xl font-extrabold font-nunito">$19</span>
                <span className="text-muted-foreground text-sm">/month</span>
              </div>
              <p className="text-sm text-muted-foreground mt-1">
                Unlimited reports, AI advisor, idea backlog
              </p>
            </div>
          </div>

          {/* Email input for guests / users without email */}
          {(isGuest || !profile?.email) && !joined && (
            <div className="space-y-1.5">
              <label className="text-sm font-medium">Your email</label>
              <Input
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="you@example.com"
                className="rounded-xl"
              />
            </div>
          )}

          {/* CTA */}
          {joined ? (
            <div className="text-center space-y-2">
              <p className="text-sm font-medium text-primary">You're on the waitlist!</p>
              <p className="text-xs text-muted-foreground">We'll email you when unlimited access launches.</p>
              <Button
                variant="outline"
                className="w-full rounded-full mt-2"
                onClick={() => onOpenChange(false)}
              >
                Got it
              </Button>
            </div>
          ) : (
            <Button
              onClick={handleJoinWaitlist}
              disabled={loading}
              className="w-full rounded-full bg-foreground text-background hover:bg-foreground/90 gap-2 text-base hover:-translate-y-0.5 transition-all shadow-lg"
            >
              {loading ? "Joining..." : "Join the waitlist for unlimited access"}
              {!loading && <ArrowRight className="h-4 w-4" />}
            </Button>
          )}

          <p className="text-[11px] text-muted-foreground text-center">
            Coming soon. No charge until launch.
          </p>
        </div>
      </DialogContent>
    </Dialog>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add src/components/UpgradeModal.tsx
git commit -m "feat: add UpgradeModal paywall with waitlist signup"
```

---

### Task 4: Update `AuthContext` — Set Credits to 2 for All Users

**Files:**
- Modify: `src/contexts/AuthContext.tsx`

- [ ] **Step 1: Simplify the `upgradeGuest` function**

In `src/contexts/AuthContext.tsx`, replace the `upgradeGuest` function (lines 168-193) with:

```typescript
  const upgradeGuest = async (email: string, password: string) => {
    const { error } = await supabase.auth.updateUser({
      email,
      password,
    });
    if (error) throw error;
    if (user) {
      await supabase
        .from("profiles")
        .update({ email })
        .eq("user_id", user.id);
    }
  };
```

This removes the credit manipulation — upgrading now just links an email, preserving whatever report count the user has.

- [ ] **Step 2: Verify the app compiles**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run build 2>&1 | head -30`

- [ ] **Step 3: Commit**

```bash
git add src/contexts/AuthContext.tsx
git commit -m "refactor: simplify upgradeGuest — just link email, preserve report count"
```

---

### Task 5: Update `ProfileSheet` — Credits to Reports

**Files:**
- Modify: `src/components/ProfileSheet.tsx`

- [ ] **Step 1: Update the imports**

In `src/components/ProfileSheet.tsx`, replace the icon imports (lines 11-20) with:

```typescript
import {
  Mail,
  FileText,
  ArrowUpCircle,
  MessageSquareText,
  Trash2,
  LogOut,
  Shield,
} from "lucide-react";
```

(Removed `Zap` and `Clock`, added `FileText`)

- [ ] **Step 2: Update the hook usage**

Replace line 40:

```typescript
  const { credits, maxCredits, timeLeft } = useCredits();
```

With:

```typescript
  const { reportsUsed, maxReports, credits } = useCredits();
```

- [ ] **Step 3: Update the progress calculation**

Replace line 55:

```typescript
  const creditPercent = maxCredits > 0 ? (credits / maxCredits) * 100 : 0;
```

With:

```typescript
  const reportPercent = maxReports > 0 ? (reportsUsed / maxReports) * 100 : 0;
```

- [ ] **Step 4: Replace the Credits Section UI**

Replace lines 120-141 (the entire `{/* Credits Section */}` div) with:

```tsx
          {/* Reports Section */}
          <div className="px-6 py-5 space-y-3">
            <div className="flex items-center justify-between">
              <div className="flex items-center gap-2 text-sm font-medium">
                <FileText className="h-4 w-4 text-primary" />
                Free Reports
              </div>
              <span className="text-sm font-bold text-primary">
                {reportsUsed} / {maxReports} used
              </span>
            </div>
            <Progress value={reportPercent} className="h-2 rounded-full" />
            <p className="text-[11px] text-muted-foreground leading-relaxed">
              You get 2 free reports. Upgrade for unlimited access.
            </p>
          </div>
```

- [ ] **Step 5: Update the account type display**

Replace line 160:

```tsx
              <span>{isGuest ? "Guest (5 credits)" : "Registered (20 credits)"}</span>
```

With:

```tsx
              <span>Free Plan (2 reports)</span>
```

- [ ] **Step 6: Update the delete account description**

Replace line 216 (the `<li>` that mentions credits):

```tsx
                      <li>Your profile and credits</li>
```

With:

```tsx
                      <li>Your profile data</li>
```

- [ ] **Step 7: Verify the app compiles**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run build 2>&1 | head -30`
Expected: PASS

- [ ] **Step 8: Commit**

```bash
git add src/components/ProfileSheet.tsx
git commit -m "feat: update ProfileSheet — credits renamed to reports, remove timer"
```

---

### Task 6: Update `ResearchModeToggle` — Remove Credit Cost Labels

**Files:**
- Modify: `src/components/ResearchModeToggle.tsx`

- [ ] **Step 1: Remove the credit cost spans**

Replace line 26:

```tsx
            <span className="text-[10px] opacity-60">1 credit</span>
```

With nothing (delete the line).

Replace line 47:

```tsx
            <span className="text-[10px] opacity-60">3 credits</span>
```

With nothing (delete the line).

- [ ] **Step 2: Commit**

```bash
git add src/components/ResearchModeToggle.tsx
git commit -m "refactor: remove credit cost labels from research mode toggle"
```

---

### Task 7: Update `GenerateIdeas` — Wire UpgradeModal, Remove Credit Labels

**Files:**
- Modify: `src/pages/GenerateIdeas.tsx`

- [ ] **Step 1: Add UpgradeModal import and state**

Add import at the top of `src/pages/GenerateIdeas.tsx`:

```typescript
import { UpgradeModal } from "@/components/UpgradeModal";
```

Add state after the existing state declarations (near line 53):

```typescript
  const [upgradeOpen, setUpgradeOpen] = useState(false);
```

Also add `useState` to the react import if not already present.

- [ ] **Step 2: Replace the credit-exhausted toast with the modal**

Replace line 132:

```typescript
    if (!hasCredits) { toast.error("You're out of credits. Contact support to get more."); return; }
```

With:

```typescript
    if (!hasCredits) { setUpgradeOpen(true); return; }
```

Also find line 109 and replace:

```typescript
          toast.error("AI usage limit reached. Please add credits to continue.");
```

With:

```typescript
          toast.error("AI usage limit reached. Please try again later.");
```

- [ ] **Step 3: Remove credit cost from the Start Research button**

Replace line 231:

```tsx
                <Rocket className="h-3.5 w-3.5 mr-1" /> Start Research {researchMode === 'deep' ? '(3 credits)' : '(1 credit)'}
```

With:

```tsx
                <Rocket className="h-3.5 w-3.5 mr-1" /> Start Research
```

- [ ] **Step 4: Add the UpgradeModal to the JSX**

Add just before the closing `</>` or closing wrapper div of the component's return statement:

```tsx
      <UpgradeModal open={upgradeOpen} onOpenChange={setUpgradeOpen} />
```

- [ ] **Step 5: Verify the app compiles**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run build 2>&1 | head -30`
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add src/pages/GenerateIdeas.tsx
git commit -m "feat: wire UpgradeModal to GenerateIdeas, remove credit labels"
```

---

### Task 8: Update `ValidateIdea` — Wire UpgradeModal, Remove Credit Labels

**Files:**
- Modify: `src/pages/ValidateIdea.tsx`

- [ ] **Step 1: Add UpgradeModal import and state**

Add import at the top of `src/pages/ValidateIdea.tsx`:

```typescript
import { UpgradeModal } from "@/components/UpgradeModal";
```

Add state after the existing state declarations (near line 88):

```typescript
  const [upgradeOpen, setUpgradeOpen] = useState(false);
```

- [ ] **Step 2: Replace the credit-exhausted toast with the modal**

Replace line 167:

```typescript
    if (!hasCredits) { toast.error("You're out of credits. Contact support to get more."); return; }
```

With:

```typescript
    if (!hasCredits) { setUpgradeOpen(true); return; }
```

Also find line 145 and replace:

```typescript
          toast.error("AI usage limit reached. Please add credits to continue.");
```

With:

```typescript
          toast.error("AI usage limit reached. Please try again later.");
```

- [ ] **Step 3: Remove credit cost from the Start Validation button**

Replace line 271:

```tsx
                <Search className="h-3.5 w-3.5 mr-1" /> Start Validation {researchMode === 'deep' ? '(3 credits)' : '(1 credit)'}
```

With:

```tsx
                <Search className="h-3.5 w-3.5 mr-1" /> Start Validation
```

- [ ] **Step 4: Add the UpgradeModal to the JSX**

Add just before the closing `</>` or closing wrapper div of the component's return statement:

```tsx
      <UpgradeModal open={upgradeOpen} onOpenChange={setUpgradeOpen} />
```

- [ ] **Step 5: Verify the app compiles**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run build 2>&1 | head -30`
Expected: PASS

- [ ] **Step 6: Commit**

```bash
git add src/pages/ValidateIdea.tsx
git commit -m "feat: wire UpgradeModal to ValidateIdea, remove credit labels"
```

---

### Task 9: Update `Landing.tsx` — Add Waitlist Button to Pricing Section

**Files:**
- Modify: `src/pages/Landing.tsx`

- [ ] **Step 1: Add waitlist state and handler**

Add these imports at the top of `src/pages/Landing.tsx`:

```typescript
import { Input } from "@/components/ui/input";
```

Add state inside the `Landing` component (after line 208):

```typescript
  const [waitlistEmail, setWaitlistEmail] = useState("");
  const [waitlistLoading, setWaitlistLoading] = useState(false);
  const [waitlistJoined, setWaitlistJoined] = useState(false);
```

Add this import at the top (if `supabase` is not already imported):

```typescript
import { supabase } from "@/integrations/supabase/client";
import { toast } from "sonner";
```

Add handler inside the component:

```typescript
  const handleWaitlist = async () => {
    if (!waitlistEmail.trim()) { toast.error("Please enter your email"); return; }
    setWaitlistLoading(true);
    try {
      const { error } = await supabase.from("waitlist").insert({ email: waitlistEmail.trim(), user_id: user?.id ?? null });
      if (error) throw error;
      setWaitlistJoined(true);
      toast.success("You're on the list! We'll notify you when unlimited launches.");
    } catch (err: any) {
      if (err.message?.includes("duplicate")) {
        toast.info("You're already on the waitlist!");
        setWaitlistJoined(true);
      } else {
        toast.error("Something went wrong. Please try again.");
      }
    } finally {
      setWaitlistLoading(false);
    }
  };
```

- [ ] **Step 2: Replace the pricing section**

Replace lines 451-479 (the entire `{/* ── PRICING — SIMPLE ── */}` section) with:

```tsx
      {/* ── PRICING — SIMPLE ── */}
      <section className="py-16">
        <div className="max-w-md mx-auto px-6 text-center space-y-6">
          <h2 className="text-2xl sm:text-3xl font-bold font-nunito">Simple pricing.</h2>
          <div className="rounded-2xl border border-border/60 bg-card p-8 space-y-4 shadow-lg">
            <div>
              <p className="text-xs font-bold tracking-widest uppercase text-muted-foreground mb-2">Start Free</p>
              <p className="text-4xl font-extrabold font-nunito">2 reports free</p>
              <p className="text-sm text-muted-foreground mt-1">No credit card required</p>
            </div>
            <div className="h-px bg-border/50" />
            <div>
              <p className="text-xs font-bold tracking-widest uppercase text-muted-foreground mb-2">Unlimited</p>
              <div className="flex items-baseline justify-center gap-1">
                <span className="text-4xl font-extrabold font-nunito">$19</span>
                <span className="text-muted-foreground text-sm">/month</span>
              </div>
              <p className="text-sm text-muted-foreground mt-1">Unlimited reports, AI advisor, idea backlog</p>
            </div>
            <Button
              size="lg"
              onClick={handleCta}
              className="w-full rounded-full bg-foreground text-background hover:bg-foreground/90 gap-2 text-base hover:-translate-y-0.5 transition-all shadow-lg mt-2"
            >
              Get Started Free <ArrowRight className="h-4 w-4" />
            </Button>
            <div className="h-px bg-border/50" />
            {waitlistJoined ? (
              <p className="text-sm font-medium text-primary">You're on the waitlist!</p>
            ) : (
              <div className="space-y-2">
                <p className="text-xs text-muted-foreground">Want unlimited access? Join the waitlist.</p>
                <div className="flex gap-2">
                  <Input
                    type="email"
                    value={waitlistEmail}
                    onChange={(e) => setWaitlistEmail(e.target.value)}
                    placeholder="you@example.com"
                    className="rounded-full text-sm"
                    onKeyDown={(e) => e.key === 'Enter' && handleWaitlist()}
                  />
                  <Button
                    variant="outline"
                    onClick={handleWaitlist}
                    disabled={waitlistLoading}
                    className="rounded-full shrink-0 text-sm"
                  >
                    {waitlistLoading ? "..." : "Join"}
                  </Button>
                </div>
              </div>
            )}
          </div>
        </div>
      </section>
```

- [ ] **Step 3: Verify the app compiles**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run build 2>&1 | head -30`
Expected: PASS

- [ ] **Step 4: Commit**

```bash
git add src/pages/Landing.tsx
git commit -m "feat: add waitlist email signup to landing page pricing section"
```

---

### Task 10: Final Build Verification + Cleanup

**Files:**
- All modified files

- [ ] **Step 1: Full build check**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run build`
Expected: Build succeeds with no errors

- [ ] **Step 2: Manual smoke test checklist**

Run: `cd /Users/krishnasathvikmantripragada/tryorbis && npm run dev`

Verify in browser:
1. Landing page pricing section shows "2 reports free" and "$19/mo" with a waitlist email input
2. Sign up as guest — ProfileSheet shows "0 / 2 used" under "Free Reports"
3. Run a Generate or Validate — report count goes to "1 / 2 used"
4. Run a second one — count goes to "2 / 2 used"
5. Try a third — UpgradeModal appears with "$19/mo" pricing and "Join the waitlist" button
6. Enter email in modal → success toast, modal shows "You're on the waitlist!"
7. ResearchModeToggle shows "Regular" and "Deep Research" without credit costs
8. No countdown timer anywhere

- [ ] **Step 3: Commit any cleanup**

```bash
git add -A
git commit -m "chore: final cleanup for credits-to-free-reports migration"
```
