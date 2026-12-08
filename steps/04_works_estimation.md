# Step 4: Works estimation

**Goal**: know, before making an offer, how much the works will cost and whether the house still fits the budget
envelope once they are added.
**Output**: one [`templates/works_estimate.md`](../templates/works_estimate.md) per house, as ranges (low-high),
with the source of each figure.
**Before**: the "works seen" table of the viewing checklist (step 3).

## Three levels of precision
Go to the next level only for the houses still in the race.

| Level | When | How | Precision |
|---|---|---|---|
| 1. Ratio | after the first visit | cost per m² by renovation level (refresh / medium / heavy) × living area | rough; tells you if the house is in or out |
| 2. Per lot | before an offer | one line per lot (roof, insulation, windows, heating, electricity, ...) with a range per lot | better; shows what drives the cost |
| 3. Quotes | before signing the purchase, or after | written quotes (*devis*) from contractors, or an estimate by an architect / project manager | the figure to borrow on |

Cost figures for Île-de-France are not in this framework yet **(to do: dated public sources only)**. Until then, take
ranges from a professional at the second visit, and write their source in the estimate.

## How
1. **List the works by lot**, from the viewing checklist. For each lot, the "from signs to works level" table of its
   [`knowledge/`](../knowledge/README.md) file turns what you saw into nothing / light / medium / heavy works. Typical lots: structure and foundations, roof and frame,
   outside walls and insulation of the envelope, windows, heating and hot water, ventilation, electricity, plumbing
   and sewage, inside layout, finishes (floors, paint), kitchen, bathrooms, outside (drainage, fences, driveway).
2. **Order by priority**:
   - *safety and soundness*: structure, roof, electricity, damp: never postponed;
   - *before moving in*: whatever is hard to do in a lived-in house (floors, networks inside walls, layout);
   - *later*: finishes, kitchen, outside.
   Energy works are usually cheaper and eligible for more public aid when done together as one complete renovation
   rather than one by one **(to verify: aid conditions, step 2)**.
3. **Check what needs a permit.** Changing the facade or windows' look, an extension, a roof window, raising the roof
   or changing the use of a garage usually needs a planning permission: a prior declaration (*déclaration préalable*,
   DP) or a building permit (*permis de construire*, PC), depending on the works and the area. Above a certain total
   floor area an architect is compulsory, and near a protected monument the ABF gives an opinion
   **(to verify: thresholds on service-public.fr)**. A permit adds months: put it in the timeline.
4. **Add what people forget**:
   - fees: architect or project manager, structural engineer, diagnostics before works (asbestos, lead);
   - the builder's damage insurance for structural works (*assurance dommages-ouvrage*) **(to verify: when it is
     compulsory)**;
   - living elsewhere during the works (rent, storage);
   - a **margin for surprises**: old houses hide things behind walls; a margin of 10-20 % of the works is common
     advice for an old house **(rule of thumb, not a source)**.
5. **Subtract the aid only once it is likely**, and in a separate line: aid is paid after the works, under
   conditions, and its rules change every year (step 2).
6. **Compare with the envelope**: house price + purchase fees + works total + margin ≤ budget envelope (EON).
   If not: negotiate the price with the estimate as an argument, reduce the works scope, or drop the house.

## Traps
- A single global figure from a contractor at the visit: ask for a split by lot, otherwise you can't compare.
- Estimating only what you saw: networks inside walls and the condition under floors are unknown until opened.
  Mark them "unknown" in the estimate rather than zero.
- Forgetting that some works change the order of others (insulate before changing the heating, which can then be
  smaller).
- Quotes are valid for a limited time; prices in the estimate are dated.

## Who can help
- Estimate: architect, project manager (*maître d'œuvre*), general contractor.
- Energy works and aid: a *France Rénov'* advisor (free); for the aid's complete-renovation track, a certified
  renovation guide (*Mon Accompagnateur Rénov'*) **(to verify: current conditions)**.
- Structure: structural engineer (*bureau d'études structure*).
Links: [`reference/sources.md`](../reference/sources.md).
