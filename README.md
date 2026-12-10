# bank-backed-payments-ma
A thesis project investigating how the retail payments market could be disrupted by an entrant featuring various attributes from microeconomic literature.

**Can a bank-backed payment method win the checkout from the card networks?**

An interactive version of the two-sided market model from my MSc Economics thesis at Humboldt-Universität zu Berlin. European banks are launching account-to-account (A2A) payment schemes such as Wero and Bizum to compete with Visa and Mastercard. Move the sliders and watch when a new scheme can profitably enter, what it has to pay consumers, what it charges merchants, and why bank backing can have ambiguous effects.

**Live demo:** https://USERNAME.github.io/a2a-entry-simulator/

![Screenshot of the simulator](assets/screenshot.png)

## What you can do

- **Pick a scenario** (startup with no users, generous card rewards, bank consortium, sticky consumers) or move any of the sliders.
- **Compare three entrants:** an independent scheme, a bank-led scheme (with ownership and control choices), and a scheme facing consumers with switching costs.
- **See how the card networks reply:** keep their fees, cut them, or deter entry.
- **Try the policy lab:** lower the interchange cap and see who gains (merchants, new entrants) and who loses (card users, issuing banks).
- **Take the 2-minute guided tour** for a walk through the main results.

## The model in brief

A new scheme sets a fee for consumers and a fee for merchants. Merchants, which differ in how much they gain from A2A, decide whether to accept it. Shoppers who already know about A2A compare it with a card that every shop accepts (benchmark).

With entrant adressable market β and merchant acceptance n, the entrant earns

    Π = β · n · (X₀ − D·n),   X₀ = b̄_S + λ_S·β − c_A + p_C − λ_B,   D = b̄_S − λ_B

so it signs up n* = X₀ / (2D) of merchants (capped at 100%). Entry pays once β exceeds

    β̲ = (c_A + λ_B − b̄_S − p_C) / λ_S.

A bank-led scheme must make up for the banks' lost card margin π_I, which raises the threshold by π_I / λ_S, whoever controls the scheme and whatever share the banks own. The switching-cost extension and the card network's fee response follow the thesis.

| Symbol | Meaning |
|---|---|
| β | Share of shoppers who already use the app |
| b̄_S | Top-end gain for shops from accepting the app |
| λ_B, λ_S | Network-effect strengths for shoppers and shops |
| c_A, c_C | Cost per payment of the app and the card network |
| p_C, m_C | Card fees for shoppers (negative = reward) and shops |
| π_I, σ | Banks' card margin and their ownership share of the app |
| s̄ | Top-end switching cost for shoppers |

Values are in illustrative units per payment. The simulator builds intuition; it is not a forecast for any real scheme.

## Run it locally

It is a single self-contained file. Download or clone the repository and open `index.html` in any modern browser.

## Citation

Catania, T. (2026). *Bank-Led Entry into Card-Dominated Retail Payments: A Two-Sided Market Analysis.* Master's thesis, Humboldt-Universität zu Berlin.

## Licence

Code released under the MIT Licence; see [LICENSE](LICENSE). The thesis text itself is not part of this repository.
