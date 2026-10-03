# Character stats

- **HP:** Health before being knocked out.
- **MP:** Resource spent by MP-cost abilities.
- **AP:** Maximum capacity for AP generated and spent in battle.
- **Strength:** Generates physical Defense Pierce and contributes to abilities with Strength scaling.
- **Vitality:** Makes Defense more effective against physical damage and directly reduces percentage-based HP damage-over-time. It also contributes to abilities with Vitality scaling.
- **Dexterity:** Generates physical Crit Chance and bonus Crit Damage, and contributes to Dexterity-scaling abilities.
- **Agility:** Adds to physical Accuracy and Evasion, and contributes to Agility-scaling abilities.
- **Mind:** Generates magical Resistance Pierce and contributes to Mind-scaling abilities.
- **Spirit:** Makes Resistance more effective against magical damage. With zero effective Resistance, Spirit alone provides no reduction.
- **Speed:** Lowers Turn Time, giving earlier and more frequent turns, and contributes to Speed-scaling abilities.
- **Luck:** Favors higher applicable damage-variance rolls and improves certain chance rolls after repeated failures. Dexterity, not Luck, is the normal crit stat.
- **Attack:** Contributes to an ability's raw amount according to its Attack scaling.
- **Defense / Resistance:** Reduce physical / magical damage after Pierce.
- **Defense / Resistance Pierce:** Reduce how much of the target's corresponding defense enters the damage calculation.
- **Crit Chance / Damage:** Physical critical-hit chance and its extra damage.
- **Accuracy / Evasion:** Used for physical hit checks.
- **Turn Time:** Delay until the next turn; lower is better.

Every ability has its own scaling and can use any combination of the eight core stats, so check its displayed formula rather than assuming all physical attacks use Strength or all magic uses Mind.

For the Windows PC 1.6.9 equations, examples, and source scope, see the [calculation reference](https://github.com/j-256/crykit/blob/main/docs/calculation-reference.md).
