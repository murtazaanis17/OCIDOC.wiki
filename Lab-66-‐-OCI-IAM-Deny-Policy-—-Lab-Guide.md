## Overview

OCI IAM normally works on a **default-deny, explicit-allow** model — nothing is permitted unless an `Allow` policy grants it.

**Deny policies** add an explicit block on top of that. They use the same syntax style as allow policies, reuse the same verbs (`manage`, `use`, `read`, `inspect`), but subtract permissions instead of granting them:

```
Deny <subject> to <verb> <resource-type> in <scope> [where <conditions>]
```

### Key facts

| Fact | Detail |
|---|---|
| Opt-in | Disabled by default; only a tenancy admin can enable it |
| Enable action | One-time, done via Console; **cannot be undone from the UI** |
| Default protection | Creates a root-level policy restricting who can author deny statements |
| Exempt group | The **default administrators group** is always exempt from deny — prevents total lockout |
| Evaluation order | **Deny is evaluated before Allow** — deny always wins on conflict |
| Granularity | Works at verb tier (`manage` > `use` > `read` > `inspect`), not per individual API call |

> ⚠️ **Warning:** Overly broad deny statements (e.g. `deny any-user to inspect any-resource`) can cause tenancy-wide outages by locking out admins, sub-admins, and applications. Always test narrow, in a sandbox, before widening scope.

---

## Lab Objectives

- Enable IAM Deny policies (tenancy-wide, one-time)
- Create an isolated sandbox compartment + test group
- Write an `Allow` policy granting broad access
- Write a `Deny` policy that overrides part of it
- Verify the deny using the Policy Simulator and/or a real test user
- Review Audit Logs for the denied call
- Clean up all lab resources

**Time:** ~30–40 min
**Prerequisites:** Tenancy Administrator access

---

## Step 1 — Enable IAM Deny Policies

> One-time, tenancy-wide, irreversible from the UI. Do this in a non-prod tenancy if possible.

1. Console → **Identity & Security → Policies**
2. **Actions → Policy Settings**
3. Click **Enable IAM Deny Policy**
4. Confirm

This auto-creates a root-level guardrail policy limiting who can author deny statements going forward.

---

## Step 2 — Create a Sandbox Compartment

1. Console → **Identity & Security → Compartments → Create Compartment**
2. **Name:** `deny-lab-compartment`
3. **Description:** `Sandbox for testing IAM deny policies`
4. **Create**

---

## Step 3 — Create a Test Group

1. Console → **Identity & Security → Domains → Default domain → Groups → Create Group**
2. **Name:** `deny-lab-testers`
3. (Optional) Add a spare test user to this group. If none available, use the Policy Simulator in Step 6 instead.

---

## Step 4 — Create the Allow Policy

**Console path:** Identity & Security → Policies → Create Policy

| Field | Value |
|---|---|
| Compartment | `deny-lab-compartment` |
| Policy name | `allow-lab-policy` |

**Statement (copy-paste):**
```
Allow group deny-lab-testers to manage instance-family in compartment deny-lab-compartment
```

---

## Step 5 — Create the Deny Policy

**Console path:** Identity & Security → Policies → Create Policy

| Field | Value |
|---|---|
| Compartment | `deny-lab-compartment` |
| Policy name | `deny-lab-policy` |

**Statement — basic version (copy-paste):**
```
Deny group deny-lab-testers to use instance-family in compartment deny-lab-compartment
```

Effect: `manage`-tier is still allowed by the earlier policy, but since `use` is denied and `manage` sits above `use`, all `use`-and-above actions are blocked; `read`/`inspect` actions (listing, viewing) still work.

**Statement — regional guardrail variant (optional, copy-paste):**
```
Deny group deny-lab-testers to manage instance-family in compartment deny-lab-compartment
  where request.region != 'us-ashburn-1'
```
Effect: management actions are allowed only in `us-ashburn-1`, denied in every other region — a common real-world guardrail pattern.

---

## Step 6 — Test the Deny

### Option A — Policy Simulator (no real user required)

1. Console → **Identity & Security → Policies → Policy Simulator**
2. Group: `deny-lab-testers`
3. Resource type: `instance`
4. Test actions: `ListInstances`, `LaunchInstance`, `TerminateInstance`
5. Run

**Expected result:**

| Action | Verb tier | Result |
|---|---|---|
| `ListInstances` | read/inspect | ✅ Allowed |
| `LaunchInstance` | use/manage | ❌ Denied |
| `TerminateInstance` | use/manage | ❌ Denied |

### Option B — Real test user

1. Sign in as a member of `deny-lab-testers`
2. Run `ListInstances` in the sandbox compartment → should succeed
3. Attempt to launch/terminate an instance → should fail with an authorization error

> ⏱ Wait ~60 seconds after any policy change before retesting — propagation isn't instant.

---

## Step 7 — Check Audit Logs

1. Console → **Observability & Management → Audit**
2. Filter: sandbox compartment + test timeframe
3. Confirm the denied API call appears as unauthorized

---

## Step 8 — Cleanup

Run in this order:

1. Delete `deny-lab-policy`
2. Delete `allow-lab-policy`
3. Delete group `deny-lab-testers`
4. Delete compartment `deny-lab-compartment` (must be empty first)

> ℹ️ The tenancy-wide "IAM Deny Policies" **feature toggle** itself cannot be disabled once enabled — only individual deny policies can be deleted.

---

## Key Takeaways

- Deny is **opt-in**, **permanent once enabled**, and always evaluated **before** allow.
- The **default administrators group** is exempt — you can't fully lock yourself out.
- Deny operates at **verb-tier granularity**, not per individual API action.
- Always run the **Policy Simulator** before applying deny policies in real environments.
- Check **Audit Logs** if access unexpectedly breaks after a deny policy is added.
- Real-world incidents have come from overly broad denies (e.g. `deny any-user to inspect any-resource`) causing tenancy-wide outages — scope narrow, test in a sandbox, then widen deliberately.
