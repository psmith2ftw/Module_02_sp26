# Module 2: Heat Transfer Fluid Selection

## Your Engineering Challenge

You are a **chemical engineer** selecting a heat transfer fluid for an industrial heating system operating between 100-180 degrees C. Your task: **predict physical properties from molecular structure** and **recommend the best fluid** based on engineering requirements.

**The key insight:** Molecular structure determines macroscopic properties. By quantitatively analyzing molecular geometry and polarity, you can predict which molecules will perform best.

---

## The Selection Problem

### System Requirements

- **Operating temperature:** 100-180 degrees C
- **Required boiling point:** > 200 degrees C (safety margin)
- **Maximum viscosity:** < 5 mPa·s at 100 degrees C (must be pumpable)
- **Preference:** Lower cost, but performance is priority

### Your Data

You will receive a data packet containing:

**Molecular Information:**
- **10 candidate molecules** with formulas, molecular weights, and electron counts
- **Dipole moments** (literature values in Debye)
- **Measured properties:** Boiling points (°C) and viscosities (mPa·s at 100°C)
- **Cost information** ($/L)

**Model Coefficients:**
- C_alpha for polarizability calculation
- C1 and C2 for IMF strength
- A and B for boiling point prediction
- A_eta and B_eta for viscosity prediction

**Reference Data:**
- Electronegativity values for common elements
- System requirements (Tb > 200°C, η < 5 mPa·s)

---

## The Structure-Property Connection

**Core Principle:** Stronger intermolecular forces (IMFs) → Higher boiling point and viscosity

**Three types of IMFs:**
1. **Dipole-dipole forces** - Between polar molecules; strength ∝ μ²
2. **London dispersion forces** - Present in all molecules; strength ∝ polarizability (molecular size)
3. **Hydrogen bonding** - Special case when H bonds to N, O, or F

### The Semi-Empirical Model

We'll use a simplified model to predict properties from molecular structure:

```
Polarizability:  alpha = C_alpha × N_electrons
IMF strength:    IMF = C1 × mu² + C2 × alpha
Boiling point:   Tb = A × IMF + B
Viscosity:       eta = A_eta × IMF + B_eta
```

**Important: These coefficients are empirical parameters**, not fundamental physical constants. They were fitted to experimental data for a series of molecules. 

**Why use an empirical model?** Much of real-world engineering involves developing or using models rooted in experimental data. Even the most rigorous models based on first principles (like quantum mechanics) require approximations - there are no exact analytical solutions for most real systems. Learning to use models, understand their assumptions, and recognize their limitations is an essential engineering skill.

**Your task is to:**
- Use this model to make predictions
- Compare predictions to measured data
- Identify where the model works well and where it doesn't
- **Optionally, propose improvements based on your analysis**

All coefficients are provided in your data packet.

---

## Your Analysis Tasks

### Task 1: Molecular Structure Analysis

For each molecule, you must create professional chemical structure diagrams:

**Drawing Software Required:**
- **MarvinJS** (free online: https://marvinjs-demo.chemaxon.com/latest/)
- **ChemDraw** (if you have access through your institution)
- **ChemSketch** (free download: https://www.acdlabs.com/resources/freeware/chemsketch/)
- **Avogadro** (free, open-source: https://avogadro.cc/)

**Do NOT hand-draw structures.** Use chemical drawing software to create clear, professional diagrams.

**For each molecule:**
- **Draw Lewis structure** showing all bonds and lone pairs
- **Apply VSEPR** to determine molecular geometry and bond angles
- **Assess polarity** - Do bond dipoles cancel due to symmetry?

**Submit your structures** either as embedded images in your markdown or as separate image files linked in your report.

### Task 2: Predict Molecular Polarity

For each molecule, predict whether it should be polar or nonpolar:

**Prediction based on symmetry:**
- Examine the Lewis structure and geometry
- If bond dipoles cancel due to symmetry → predict nonpolar (μ = 0)
- If bond dipoles don't cancel → predict polar (μ > 0)

**Examples:**
- **CO2** (linear): O=C=O bonds oppose each other → nonpolar
- **H2O** (bent): O-H bonds at ~104° angle → polar
- **CCl4** (tetrahedral): Four C-Cl bonds point to corners → cancel → nonpolar
- **CH3Cl** (tetrahedral): One C-Cl different from three C-H → polar

**Validation:**
- Compare your predictions to the provided literature dipole moments
- If you predicted polar and μ > 0, or predicted nonpolar and μ = 0, your reasoning is correct
- Analyze any discrepancies - did you miss an asymmetry?

**Create a table:**

| Molecule | Geometry | Prediction | μ_literature (D) | Correct? |
|----------|----------|------------|------------------|----------|
| Benzene  | Planar   | Nonpolar   | 0.00             | Yes      |
| Toluene  | Planar   | Polar      | 0.36             | Yes      |

### Task 3: Estimate Polarizability

Use the correlation provided in your data packet:
```
alpha = C_alpha × N_electrons
```

(The value of C_alpha is given in the "MODEL COEFFICIENTS" section of your data file)

### Task 4: Predict IMF Strength

Apply the semi-empirical model using the provided dipole moments:
```
IMF = C1 × mu² + C2 × alpha
```

(The values of C1 and C2 are in your data packet)

Calculate IMF strength for all 10 molecules.

### Task 5: Predict Properties

Use the provided correlations to predict:
- **Boiling point:** Tb = A × IMF + B
- **Viscosity:** eta = A_eta × IMF + B_eta

**Create tables** showing predicted vs. measured values for both properties.

### Task 6: Analyze Model Performance

**This is the most important analytical task in the module.**

Create visualizations and perform critical analysis:

**Required Plots:**
1. **Predicted vs. Measured Boiling Point**
   - X-axis: Measured Tb (°C)
   - Y-axis: Predicted Tb (°C)
   - Include a diagonal line (y = x) representing perfect agreement
   - Label each point with the molecule name

2. **Predicted vs. Measured Viscosity**
   - X-axis: Measured η (mPa·s)
   - Y-axis: Predicted η (mPa·s)
   - Include diagonal line
   - Label points

**Required Analysis:**

Answer these questions based on your plots:

1. **Where does the model work well?**
   - Which molecules fall close to the diagonal line?
   - What do these molecules have in common structurally?
   - Calculate average percent error for this group

2. **Where does the model fail?**
   - Which molecules deviate significantly from the diagonal?
   - Are the deviations random or systematic (all above or below the line)?
   - Calculate errors for these molecules

3. **What structural features correlate with large errors?**
   - Examine the Lewis structures of molecules with large prediction errors
   - What functional groups do they have in common?
   - Do they all contain specific types of bonds (like O-H, N-H)?

4. **What is the model missing?**
   - Based on the patterns you identified, what physical interaction is the current model not accounting for?
   - Why would this interaction cause systematic deviations in a particular direction (over- or under-prediction)?

**Be specific with numbers:** Don't say "the model works well for some molecules." Say "the model predicts Tb within ±10°C for hexane, benzene, and toluene (average error 5%), but underpredicts by 50-80°C for ethylene glycol and diethylene glycol."

### Task 7: Material Selection and Safety Analysis

#### Part A: Apply Selection Criteria

Identify which molecules meet the system requirements:

| Molecule | Tb (°C) | Meets Tb > 200°C? | η (mPa·s) | Meets η < 5? | Viable? |
|----------|---------|-------------------|-----------|--------------|---------|
| Example  | 216     | Yes               | 1.2       | Yes          | Yes     |

**Compare viable candidates:**
- Performance tradeoffs (higher Tb vs. lower viscosity)
- Cost considerations
- Model prediction reliability (did the model work well for this molecule?)

#### Part B: Safety Analysis (REQUIRED)

For your top 2 recommended fluids, look up safety information:

**Use one of these databases:**
- **PubChem** (https://pubchem.ncbi.nlm.nih.gov/) - Free, comprehensive
- **Sigma-Aldrich** (https://www.sigmaaldrich.com/) - Includes MSDS/SDS
- **NIST Chemistry WebBook** (https://webbook.nist.gov/)

**Find the NFPA Diamond ratings** for each recommended fluid:
- **Health (Blue):** 0-4 scale
- **Flammability (Red):** 0-4 scale
- **Reactivity (Yellow):** 0-4 scale
- **Special Hazards (White):** Any symbols

**Create a safety summary table:**

| Molecule | Health | Flammability | Reactivity | Flash Point (°C) | Major Hazards |
|----------|--------|--------------|------------|------------------|---------------|
| Example  | 2      | 3            | 0          | 11               | Flammable, irritant |

**Discussion questions:**
1. Do any of your recommended fluids have significant safety concerns?
2. For a system operating at 100-180°C, is flammability a major concern? (Consider flash points)
3. Would you reconsider your recommendation based on safety data?
4. Are there any special handling or storage requirements?

---

### BONUS TASK: Propose a Model Improvement (Optional, +5 points)

Based on your analysis in Task 6, you identified structural features that cause the model to fail. Now propose a specific improvement:

**What you need to do:**
1. **Identify the missing physics**
   - What interaction is the current model not accounting for?
   - Be specific (e.g., "non-linear relationship of size with alpha")

2. **Propose a mathematical form for the new term**
   - Example: `IMF_new = C1 × mu² + C2 × alpha + C3 × [some new term(s)]`
   - What should the new term be? What values might it take on when fit to data?
3. **Explain how you would determine C3**
   - What data would you need?
   - How would you fit the new parameter?
   - How would you quantitatively assess if this improved model is better?

4. **Predict the impact**
   - Would this fix the systematic errors you observed?
   - Would it introduce any new problems?

**You do NOT need to implement this** (no coding or refitting required). Just describe your proposed improvement conceptually and explain why it would work.


---

## Report Structure (2-3 pages maximum)

### Executive Summary 
What fluids do you recommend and why? Include brief mention of safety considerations.

### Molecular Analysis 
- **Lewis structures** for all 10 molecules (use chemical drawing software)
- Table: Geometries, polarity predictions, literature dipole moments
- Discussion: Which predictions were correct? Any surprises?

### Model Performance Analysis 
**This is the critical section - invest time here!**

- **Plots:** Predicted vs. measured (Tb and η) with diagonal reference lines
- **Statistical analysis:** Calculate errors, identify patterns
- **Critical analysis:**
  - Which molecules does the model predict well? Why?
  - Which molecules show large systematic errors?
  - What structural features correlate with prediction failures?
  - **What is the model missing?** (Be specific based on your data)

### Material Selection (1/2 page)
- Table: Which molecules meet requirements
- **Safety analysis table** with NFPA ratings for top candidates
- Final recommendations, all things considered

### Model Improvement Proposal (1/4 page, OPTIONAL BONUS)
- What interaction should be added to the model?
- Proposed mathematical form
- How to fit the new parameter and determine impact

### Citations (brief)
List sources consulted (textbook, databases, MSDS sources, etc.)

---

## Common Pitfalls to Avoid

**Lewis Structures:**
- Don't hand-draw - use chemical drawing software (MarvinJS, ChemDraw, ChemSketch, or Avogadro)
- Show ALL lone pairs and bonds
- Make structures clear and professional
- You may follow the convention of omitting non-polar H and C
- Don't copy and paste from existing graphics

**Polarity Predictions:**
- Symmetric molecules (CO2, CH4, benzene) have mu = 0 by symmetry
- Predict polarity before looking at the provided mu values
- Explain your reasoning based on geometry

**Calculations:**
- Use the provided dipole moments in your IMF calculations
- Always include units - mu in Debye, Tb in degrees C, eta in mPa·s
- Show how dipole and dispersion terms contribute to total IMF

**Model Analysis (CRITICAL):**
- Don't just calculate errors - identify PATTERNS
- Be quantitative: "Model underpredicts Tb by 75°C for ethylene glycol" not "model is inaccurate"
- Don't ignore large errors - they're telling you something important!
- Connect structural features to prediction failures

**Safety Analysis:**
- Actually look up NFPA ratings - don't guess
- Consider flash points relative to operating temperature (100-180°C)
- Discuss safety implications, don't just list numbers

**Selection:**
- Don't just choose the cheapest - performance requirements matter!
- Address safety concerns if relevant
- Among acceptable fluids, discuss why you prefer one over another

**Figures:**
- Label axes with units
- Include diagonal line on predicted vs. measured plots
- Label molecule names on data points
- Reference figures in your text

---

## Key Takeaway

This module connects molecular structure to macroscopic properties through intermolecular forces. By understanding how molecular geometry and polarity determine IMF strength, you can predict which molecules will have the physical properties needed for engineering applications.

**The bigger lesson is about engineering models themselves:** You've used an empirical model fitted to experimental data. Through systematic analysis of where predictions match measurements and where they don't, you'll discover the model's limitations. This process mirrors real engineering practice:

1. **Apply a model** to make predictions
2. **Compare** predictions to experimental data
3. **Identify patterns** in agreement and disagreement
4. **Diagnose** what physics the model is missing
5. **Propose improvements** to capture missing effects

A good engineer:
- Knows how to use models to make predictions
- Systematically validates model predictions against data
- Identifies patterns in model failures
- Connects failures to missing physics
- Proposes specific improvements

You'll find that some molecules are predicted very well while others show large, systematic errors. Your job is to figure out WHY. What makes the "failure" molecules different? What structural features do they share? What interaction might the current model be missing?

This is how science and engineering progress - by finding where our models break and building better ones.

---

## Submission Requirements

- **Format:** Markdown (.md file)
- **Images:** May be linked externally (include in .zip with markdown file)
- **Filename:** `Module2_LastName_FirstName.md` (or .zip if images are separate)
- **Citations:** Required for all sources consulted
- **Due date:** End of day, Friday March 6th.

---
