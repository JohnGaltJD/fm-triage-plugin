---
name: fm-triage:setup
description: Configure the FM Triage plugin for your building or portfolio. Set custom SLAs, vendor contacts, cost adjustments, and building-specific routing rules.
---

# Setup FM Triage

Configure the plugin for your specific facility or portfolio.

## Usage

```
/setup                           # Interactive setup wizard
/setup sla                       # Configure custom SLA response times
/setup vendors                   # Set up vendor contact routing
/setup building                  # Define building-specific details
```

## Interactive Setup

Walk the user through these configuration questions:

### Building Profile
1. **Building type:** Office, industrial, retail, mixed-use, medical, educational?
2. **Size:** Approximate square footage and number of floors
3. **Tenants:** Single-tenant or multi-tenant? How many?
4. **Operating hours:** When is the building occupied? 24/7 or business hours?
5. **Location/market:** City and state (affects cost estimates)

### SLA Configuration
1. **Critical response time:** Default 15 min. Custom?
2. **High response time:** Default 2 hours. Custom?
3. **Medium response time:** Default 24 hours. Custom?
4. **Low response time:** Default 5 business days. Custom?
5. **After-hours policy:** Dispatch for Critical only? Critical + High?

### Vendor Routing
For each maintenance category, ask:
1. **Primary vendor/team name**
2. **Contact method** (phone, email, portal)
3. **Contract type** (T&M, fixed-price, maintenance agreement)
4. **After-hours availability** (yes/no, additional cost multiplier)

### Output

Save the configuration as a markdown file the user can keep in their project:

```markdown
# FM Triage Configuration

## Building Profile
- Type: [X]
- Size: [X] SF, [X] floors
- Tenants: [X]
- Hours: [X]
- Market: [City, State]

## Custom SLAs
| Priority | Response Time | Dispatch Time | Resolution Target |
|----------|--------------|---------------|-------------------|
| Critical | [X] | [X] | [X] |
| High | [X] | [X] | [X] |
| Medium | [X] | [X] | [X] |
| Low | [X] | [X] | [X] |

## Vendor Directory
| Category | Vendor | Contact | Contract | After-Hours |
|----------|--------|---------|----------|-------------|
| HVAC | [X] | [X] | [X] | [X] |
| Plumbing | [X] | [X] | [X] | [X] |
| Electrical | [X] | [X] | [X] | [X] |
| Elevator | [X] | [X] | [X] | [X] |
| Security | [X] | [X] | [X] | [X] |
| General | [X] | [X] | [X] | [X] |
```

Tell the user: "Save this file in your project directory. The triage skill will use it to customize routing and cost estimates for your building."
