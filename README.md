# Spain 2026 Tax Tables (IRPF, RETA, Base del Ahorro & Ley Beckham)

Clean, machine-readable **2026 Spain statutory reference tax tables** in JSON format for developers, fintech apps, and cross-border payroll/tax simulations.

Maintained by **[Borderless Math](https://borderlessmath.com/en)** — free, no-signup bilingual (`EN`/`ES`) financial and cross-border tax calculators.

## What's Included in [`spain_2026_tax_tables.json`](./spain_2026_tax_tables.json)

1. **Combined Estatal + Autonómica IRPF Base General Brackets (2026)** across 8 regions:
   - Community of Madrid (`madrid`)
   - Catalonia (`cataluna`)
   - Andalusia (`andalucia`)
   - Valencian Community (`valencia`)
   - Galicia (`galicia`)
   - Canary Islands (`canarias`)
   - Balearic Islands (`baleares`)
   - Spain Standard Reference Scale (`general`)
2. **IRPF Base del Ahorro (2026 Savings / Dividends & Capital Gains):** `19%` to `30%` (`> €300,000` tier).
3. **15-Bracket RETA (`Cuota de Autónomos por Ingresos Reales`, 2026):** Monthly net yield brackets (`€200/mo` to `€590/mo`), `7%` generic expense deduction (`3%` for *autónomo societario*), and Year-1 *Tarifa Plana* reference.
4. **Ley Beckham (`Art. 93 LIRPF` Special Expats Regime):** `24%` flat up to `€600,000` (`47%` above), `0%` Spanish IRNR on foreign-situs dividends/capital gains, and Spanish employee Seguridad Social cap (`6.47%` up to `€59,000/yr`).

## Interactive Calculators Using This Dataset

If you want to run live scenarios with shareable URL parameters instead of writing code:

- **Spain Autónomo vs. SL vs. US LLC Calculator:** [EN](https://borderlessmath.com/en/spain-autonomo-vs-sl-vs-us-llc-calculator) · [ES](https://borderlessmath.com/es/calculadora-autonomo-vs-sl-vs-llc)
- **Spain Ley Beckham (24% Flat vs. Regular IRPF) Simulator:** [EN](https://borderlessmath.com/en/spain-beckham-law-tax-calculator) · [ES](https://borderlessmath.com/es/calculadora-ley-beckham-espana)
- **Spain Regional IRPF Comparator (Madrid vs. Catalonia vs. Valencia vs. Andalusia):** [EN](https://borderlessmath.com/en/spain-regional-irpf-tax-comparator-madrid-catalonia-valencia) · [ES](https://borderlessmath.com/es/comparador-irpf-comunidades-autonomas-madrid-cataluna-valencia-andalucia)
- **Cost to Hire an Employee in Spain (`Salario Bruto -> Coste Empresa`):** [EN](https://borderlessmath.com/en/cost-to-hire-employee-in-spain-calculator) · [ES](https://borderlessmath.com/es/calculadora-coste-empresa-contratar-empleado-espana)

## Quick Usage (JavaScript / TypeScript)

```ts
import tables from './spain_2026_tax_tables.json';

function computeProgressiveTax(base: number, brackets: Array<{ upTo: number | null; rate: number }>) {
  let remaining = Math.max(0, base);
  let prev = 0;
  let tax = 0;
  for (const b of brackets) {
    const cap = b.upTo ?? Infinity;
    const chunk = Math.min(remaining, cap - prev);
    if (chunk > 0) {
      tax += chunk * b.rate;
      remaining -= chunk;
    }
    prev = cap;
    if (remaining <= 0) break;
  }
  return tax;
}

const madridBrackets = tables.irpf_base_general_regions.madrid.combined_brackets;
const grossTax = computeProgressiveTax(85000, madridBrackets);
const allowanceCredit = computeProgressiveTax(tables.irpf_personal_allowance_eur, madridBrackets);
console.log('Estimated Madrid IRPF on €85,000 taxable base:', Math.round(grossTax - allowanceCredit));
```

## Disclaimer & License

Reference data for educational modeling and software prototyping; always verify edge cases against official AEAT / BOE publications and a licensed *asesor fiscal*. Released under the **MIT License**.
