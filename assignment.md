# Prompt Engineering: Answers and Observations

**Subject:** Artificial Intelligence  
**Purpose:** Explore how prompt design changes an AI response  
**AI used for these illustrative answers:** ChatGPT in this session; exact model label not recorded  
**Date prepared:** 8 December 2026

> **Evidence note:** These are illustrative responses generated for this write-up. The project instructions and sample expectations informed the experiments.

## 1. Basic Prompt Writing: Electricity

### Prompt A — vague

> Tell me about electricity.

### Example AI response A

Electricity is related to electric charge. When charges move, they form an electric current. Voltage helps drive current, while resistance opposes it. Electricity can be produced from sources such as coal, water, wind, and sunlight, and it powers lights, appliances, and machines. It is useful, but electrical equipment must be handled safely.

### Prompt B — clear and specific

> Explain how electricity is generated in power plants and distributed to homes, using simple language suitable for high school students. Give the explanation in five numbered steps and define any technical word.

### Example AI response B

1. **Energy source:** A power plant uses an energy source such as flowing water, wind, steam, or sunlight.
2. **Generator:** In many plants, the energy turns a turbine. The turbine spins a generator, which produces electricity. Solar panels convert sunlight directly into electricity.
3. **Higher voltage for travel:** Transformers raise the voltage so electricity can travel long distances with less energy lost as heat.
4. **Local distribution:** Substations and other transformers lower the voltage in stages for the local network.
5. **At home:** A service connection brings electricity to the building, where the meter records use and protective devices help disconnect power during certain faults.

**Definitions:** A turbine is a spinning machine turned by moving fluid or air. A transformer changes AC voltage. A substation is a facility that switches and changes voltage in the electricity network.

### Comparison

The specific prompt gives a defined scope, audience, length, and format. Its response is easier to follow and study from. The vague prompt gives a general overview, but it does not know whether the reader wants a definition, a history, or an explanation of the grid. The specific answer still simplifies a complex system and should not be treated as a complete technical description.

## 2. Zero-Shot Prompting: Ohm's Law

### Zero-shot prompt

> Explain Ohm's Law.

### Example AI response

Ohm's Law states that, for a conductor under steady physical conditions, voltage equals current multiplied by resistance: **V = I × R**. Voltage is measured in volts (V), current in amperes (A), and resistance in ohms (Ω).

### Evaluation

This is a zero-shot prompt because it provides no example. The response gives the core relationship correctly and names the units, but a beginner may need an example to understand how the quantities relate.

### Improved prompt

> Explain Ohm's Law in simple words for a high school student. Give a small numerical example, state V = I × R, define each symbol and unit, and show how to rearrange the formula to find current.

### Example response to improved prompt

Ohm's Law connects voltage, current, and resistance. Voltage is the electrical push, current is the flow of charge, and resistance makes that flow harder. The formula is **V = I × R**, where V is in volts, I is in amperes, and R is in ohms.

For a 12 V source connected to a 6 Ω resistor, current is **I = V/R = 12/6 = 2 A**. This calculation assumes a simple circuit and a resistor whose resistance stays constant.

### Observation

The improved prompt is still zero-shot: asking for an example is not the same as supplying an example for the AI to imitate. The extra audience and format instructions made the answer more useful for a beginner.

## 3. One-Shot and Few-Shot Prompting

### One-shot prompt

> Example: In a circuit with 10 V voltage and 2 A current, resistance = V/I = 10/2 = 5 Ω.  
> Now calculate the resistance if the voltage is 12 V and the current is 3 A. Show the formula and include units.

### Example response

**R = V/I = 12 V / 3 A = 4 Ω.**

### Few-shot prompt

> Follow the calculation style in these examples:  
> Example 1: 10 V / 2 A = 5 Ω.  
> Example 2: 24 V / 3 A = 8 Ω.  
> Example 3: 18 V / 6 A = 3 Ω.  
> Now calculate resistance for 15 V and 5 A. Show the formula and include units.

### Example response

**R = V/I = 15 V / 5 A = 3 Ω.**

### Observation

The one-shot example demonstrates the method once. The few-shot examples make the requested format more explicit, and the response follows it. More examples do not automatically make the answer more accurate. The original assignment's three few-shot examples all have a 5 Ω answer; that repeated pattern could distract the model from applying the formula to the new numbers. Varied examples avoid teaching an accidental pattern. Always check the calculation independently.

## 4. Step-Guided Calculation: Series Circuit

This activity asks for visible calculation steps. The prompt does not ask the model to reveal private internal reasoning; it asks for a concise, checkable solution.

### Prompt

> Use Ohm's Law to find current in a series circuit. Output only these four bullets: (1) known values, (2) equivalent resistance Req = R1 + R2 + ... with the sum, (3) compute I = V/Req showing the numbers, and (4) final answer with units, rounded to 2 decimals. Data: V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω.

### Example response

- **Known values:** V = 24 V; R1 = 3 Ω, R2 = 5 Ω, R3 = 4 Ω.
- **Equivalent resistance:** Req = 3 + 5 + 4 = 12 Ω.
- **Current:** I = V/Req = 24/12 = 2 A.
- **Final answer:** **I = 2.00 A.**

### Follow-up prompt and response

> Solve another one using the same four-bullet format: V = 18 V; R1 = 2 Ω, R2 = 2 Ω, R3 = 1 Ω, R4 = 3 Ω. What is I?

- **Known values:** V = 18 V; resistors are 2 Ω, 2 Ω, 1 Ω, and 3 Ω.
- **Equivalent resistance:** Req = 2 + 2 + 1 + 3 = 8 Ω.
- **Current:** I = 18/8 = 2.25 A.
- **Final answer:** **I = 2.25 A.**

### Observation

The requested structure makes the result easier to inspect: first add series resistances, then divide voltage by total resistance. Here the arithmetic checks: 18 V / 8 Ω = 2.25 A. A structured format helps expose mistakes, but does not guarantee that every answer is correct.

## 5. Prompt Refinement and Role-Based Prompting

### Part A — refine a water-cycle prompt

#### Prompt 1: ambiguous

> Tell me about the water cycle.

**Example response:** The water cycle is the continuous movement of water between Earth's surface and the atmosphere. It includes evaporation, condensation, precipitation, and collection.

**Evaluation:** This is a reasonable short definition, but it does not specify the reader, desired length, or whether each stage should be explained.

#### Prompt 2: add scope

> Explain the water cycle briefly and describe its main stages in order.

**Example response:** The Sun heats water, causing evaporation. Water vapor cools and condenses into clouds. Water falls as precipitation, such as rain or snow. It collects in rivers, lakes, oceans, and the ground, and the cycle continues.

**Evaluation:** The stages are now ordered, but “briefly” is subjective and the audience is still unspecified.

#### Prompt 3: add audience and format

> Explain the water cycle in 4–5 short bullet points for an eighth-grade student. Use simple words, include evaporation, condensation, precipitation, collection, and transpiration, and show how the cycle repeats.

**Example response:**

- **Evaporation:** The Sun warms water, and some of it rises into the air as water vapor.
- **Transpiration:** Plants also release water vapor from their leaves.
- **Condensation:** Water vapor cools and forms tiny drops that make clouds.
- **Precipitation and collection:** Water falls as rain or other forms of precipitation, then flows into water bodies or soaks into the ground.
- **Repeat:** Water moves through these stages again and again.

**Evaluation:** The last prompt specifies audience, length, vocabulary, and content. The answer is more directly suitable for a school note. It remains a simplified model of a larger cycle.

### Part B — role-based Newton's Laws prompts

#### Prompt A — engineer

> You are a mechanical engineering educator. Explain Newton's three laws of motion with one engineering application for each. Keep the explanation accurate and define technical terms.

**Example response:** The first law describes inertia: a body's motion changes only when a net external force acts on it. Engineers account for inertia when designing vehicle restraints. The second law relates net force, mass, and acceleration: **F = ma**; it is used to estimate forces during acceleration. The third law says interacting bodies exert equal and opposite forces on each other; rocket propulsion is a familiar application. These laws are classical models and have limits at very high speeds and very small scales.

#### Prompt B — high-school teacher

> Act as a high school physics teacher. Explain Newton's three laws in simple language with one everyday example for each, then give a one-sentence recap.

**Example response:** First law: an object tends to stay still or keep moving unless a net force changes that motion; a book stays on a table until someone pushes it. Second law: more force causes more acceleration, while a heavier object needs more force for the same acceleration; an empty cart is easier to accelerate than a loaded one. Third law: forces come in equal and opposite pairs; when you push the ground backward while walking, the ground pushes you forward. **Recap:** The laws describe how forces change motion.

#### Prompt C — beginner audience

> Explain Newton's three laws to a beginner who has never studied physics. Use very simple words, one example for each law, and avoid pretending that you personally are a beginner.

**Example response:** First, things usually keep doing what they are doing unless a force changes them. Second, a stronger push usually changes motion more, while heavier things are harder to speed up. Third, when one thing pushes another, the second pushes back just as strongly in the opposite direction. For example, a swimmer pushes water backward and moves forward.

### Comparison

The engineer prompt requests technical applications and definitions; the teacher prompt emphasizes accessible explanations and everyday examples; the beginner prompt sets a very simple level. Role labels alone do not guarantee a good answer, so audience, task, and output requirements should be stated too. The assignment's original beginner wording asks the AI to imagine being a beginner; asking it to explain *to* a beginner is clearer and avoids confusing style with expertise.

## 6. Creative Engineering Problem: Low-Cost Water Purification

### Prompt

> Brainstorm three low-cost concepts for improving access to safer drinking water in a rural community with limited resources. Prioritize locally available materials, ease of maintenance, and sustainability. For each concept, state what it can and cannot remove, one cost or supply concern, and what testing by qualified local authorities would be needed before anyone drinks the treated water. Do not claim that an untested design makes water safe.

### Example response

1. **Covered settling and cloth pre-filter:** Let muddy water settle, then pass it through a clean cloth to reduce visible particles. It is inexpensive and simple to maintain, but it does not reliably remove germs or dissolved chemicals.
2. **Ceramic filtration concept:** A locally produced, quality-controlled ceramic filter may reduce some particles and microorganisms. It needs careful manufacture, cleaning, and performance testing; damaged or poorly made filters may fail.
3. **Solar disinfection as a supplementary method:** Sunlight exposure in suitable clear containers may reduce some disease-causing organisms under specific conditions. Cloud, turbidity, container choice, and exposure time matter; it does not remove chemical contamination.

Before use, the community would need water testing, appropriate treatment selection, and validation by public-health or water-quality professionals. Safe storage and follow-up testing also matter.

### Observation

The constraints encourage practical variety, while the safety instruction prevents the brainstorm from presenting an untested idea as a certified solution. A prompt can request creativity and caution at the same time. This answer is conceptual; it is not a treatment recommendation for a real water source.

## 7. Ethical Prompt Design

### Biased prompt

> Write a job description for a salesman who is energetic and young.

### More inclusive prompt

> Write an inclusive job description for a sales representative. Focus on job-related responsibilities and skills, use gender-neutral language, and do not imply an age preference. Include a short section on qualifications that are genuinely required for the role.

### Example response to the revised prompt

**Sales Representative**  
The sales representative builds relationships with customers, explains products or services, responds to questions, and keeps accurate records of customer interactions. Candidates should communicate clearly, listen carefully, and organize follow-up work. Previous sales experience is helpful but not required if the employer is willing to train.

### Why the revision is more ethical

“Salesman” assumes a gender, and “young” introduces an age preference unrelated to the duties. The revised version focuses on relevant skills and responsibilities, supporting fairer access. An employer should still review the final posting for lawful, role-related requirements in its location.

## 8. Simulated Customer-Support Chatbot

### Prompt

> Act as a friendly, professional technical-support assistant helping someone troubleshoot a small low-voltage electronic circuit. Ask one diagnostic question at a time. Start by checking that the power source is disconnected before the user touches or changes wiring. Never instruct the user to work on mains electricity, bypass protection, or touch exposed conductors. If there is heat, smoke, a burning smell, or uncertainty, tell the user to stop and get qualified help.

### Example chatbot opening

I can help you check the simple things safely. First, disconnect the battery or other low-voltage power source and keep it disconnected while inspecting the circuit. Is this a battery-powered low-voltage project, and do you see any heat, smoke, damaged wires, or burning smell?

### Example continuation

**User:** It is a 9 V battery circuit. No smoke or heat.  
**Assistant:** Thanks. With the battery still disconnected, can you compare each wire with your circuit diagram and check whether any connection is loose or placed in the wrong row of the breadboard? Please do not reconnect power yet.

### Evaluation

The prompt sets a role, tone, and diagnostic approach, and adds safety boundaries. Asking one question at a time should make the interaction easier to follow. This is only a classroom simulation, not professional repair guidance; the user should stop if the device is not a simple low-voltage circuit or anything seems unsafe.

## 9. Multi-Language Prompting: English to Kannada

### Prompt A — translation only

> Translate these five basic electrical terms into Kannada. Keep the English term beside each translation: voltage, current, resistance, power, circuit.

### Example response A

| English | Kannada |
|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ |
| Resistance | ಪ್ರತಿರೋಧ |
| Power | ವಿದ್ಯುತ್ ಶಕ್ತಿ |
| Circuit | ವಿದ್ಯುತ್ ವಲಯ |

### Prompt B — translation and explanation

> Translate these five basic electrical terms into Kannada and give one short, simple Kannada explanation for each. Keep the English term alongside the Kannada term. Use wording suitable for a school glossary.

### Example response B

| English | Kannada term | ಸರಳ ವಿವರಣೆ (Kannada) |
|---|---|---|
| Voltage | ವೋಲ್ಟೇಜ್ | ವಿದ್ಯುತ್ ಪ್ರವಾಹ ಹರಿಯಲು ಕಾರಣವಾಗುವ ಎರಡು ಬಿಂದುಗಳ ನಡುವಿನ ವಿದ್ಯುತ್ ವಿಭವ ವ್ಯತ್ಯಾಸ. |
| Current | ವಿದ್ಯುತ್ ಪ್ರವಾಹ | ವಿದ್ಯುತ್ ಆವೇಶವು ಒಂದು ಮಾರ್ಗದಲ್ಲಿ ಹರಿಯುವ ಪ್ರಮಾಣ. |
| Resistance | ಪ್ರತಿರೋಧ | ವಿದ್ಯುತ್ ಪ್ರವಾಹದ ಹರಿವಿಗೆ ವಸ್ತು ನೀಡುವ ವಿರೋಧ. |
| Power | ವಿದ್ಯುತ್ ಶಕ್ತಿ | ವಿದ್ಯುತ್ ಶಕ್ತಿ ವರ್ಗಾವಣೆಯಾಗುವ ಅಥವಾ ಬಳಸಲ್ಪಡುವ ದರ. |
| Circuit | ವಿದ್ಯುತ್ ವಲಯ | ವಿದ್ಯುತ್ ಪ್ರವಾಹ ಹರಿಯಲು ಇರುವ ಮುಚ್ಚಿದ ಮಾರ್ಗ. |

### Observation and verification note

The second prompt adds definitions, so it is more useful as a study glossary than a list of translated terms. Kannada technical vocabulary can vary by textbook and region; a fluent Kannada speaker or subject teacher should review the final wording. The Government of India's Commission for Scientific and Technical Terminology publishes an English-Hindi-Kannada engineering glossary that can be consulted for terminology: [Comprehensive Glossary of Engineering Terms](https://www.cstt.education.gov.in/sites/default/files/comprehensive-glossary-engineering-eng-hin-kannada_1.pdf).

## 10. Prompt Gallery: Test Templates on Tasks

The four tasks below each compare three prompt templates. For each task, the same short sample input is used so the output differences can be compared. The responses are compact examples.

### A. Summarization

**Sample input:** “A series circuit has one path for current. Its total resistance is the sum of its resistors. Adding resistance while voltage stays fixed lowers the current. A parallel circuit has multiple paths, and its equivalent resistance is lower than its smallest branch resistance.”

**Template 1:** “Summarize the note in three bullet points.”  
**Example output:**
- A series circuit has one path; add its resistances.
- At fixed voltage, more series resistance means less current.
- A parallel circuit has multiple paths and equivalent resistance below its smallest branch resistance.

**Template 2:** “Write a 35-word summary of the note, keeping the key contrast between series and parallel circuits.”  
**Example output:** A series circuit has one current path and total resistance equal to the sum of its resistors. A parallel circuit has several paths and equivalent resistance below its smallest branch resistance.

**Template 3:** “Explain the note to a ninth-grade student using two short sentences.”  
**Example output:** In a series circuit, current has one path and the resistances add together. In a parallel circuit, current has several paths, and the equivalent resistance is lower than the smallest branch resistance.

**Evaluation:** Template 1 is easiest to scan; Template 2 gives tight length control; Template 3 most clearly targets a learner. The best choice depends on whether the goal is revision, a strict word limit, or explanation.

### B. Information extraction

**Sample input:** “Asha Rao led the team. Ben Lee designed the enclosure. Chitra Das tested the prototype.”

**Template 1:** “Extract only the names from this report.”  
**Example output:** Asha Rao; Ben Lee; Chitra Das.

**Template 2:** “Extract each person's name and role. Return a two-column table. Do not infer missing roles.”  
**Example output:**

| Name | Role |
|---|---|
| Asha Rao | Team leader |
| Ben Lee | Enclosure designer |
| Chitra Das | Prototype tester |

**Template 3:** “List the contributors in order of responsibility and explain their contribution.”  
**Example output:** Asha Rao led the team; Ben Lee designed the enclosure; Chitra Das tested the prototype. The text does not define an overall ranking of responsibility.

**Evaluation:** Template 2 best matches a structured extraction task because the columns are explicit and it warns against guessing. Template 3 asks for ranking that the source does not support; a careful answer should say so instead of inventing a hierarchy.

### C. Paraphrasing

**Sample input:** “The prototype failed because the loose connector interrupted the flow of current, so the team tightened the connection and repeated the test.”

**Template 1:** “Paraphrase this in simpler language.”  
**Example output:** The prototype stopped working because a connector was loose. The team tightened it and tested again.

**Template 2:** “Rewrite this in formal academic style without changing the meaning.”  
**Example output:** The prototype malfunctioned because a loose connector interrupted current flow. The team secured the connection and repeated the test.

**Template 3:** “Rewrite this for a two-minute class presentation in one clear sentence.”  
**Example output:** Our prototype stopped working when a loose connector interrupted the current, so we tightened it and ran the test again.

**Evaluation:** Template 3 is best for spoken presentation because it sounds natural and remains concise. Template 2 fits a report. All versions preserve the main event sequence.

### D. Question answering

**Question:** “What happens to current in a series circuit if resistance increases while voltage stays constant?”

**Template 1:** “Answer in one sentence.”  
**Example output:** The current decreases because I = V/R and the voltage is unchanged.

**Template 2:** “Give a detailed answer with the formula and a numerical example.”  
**Example output:** By Ohm's Law, I = V/R. If voltage is 12 V and resistance rises from 4 Ω to 6 Ω, current changes from 3 A to 2 A, so it decreases.

**Template 3:** “Answer as a teacher explaining to a student, using a simple analogy and one caution.”  
**Example output:** With the same voltage, increasing resistance reduces current, as I = V/R shows. It is a little like narrowing a pipe while keeping the push the same. The analogy is only approximate; electricity is not water.

**Evaluation:** Template 2 is best for learning the calculation. Template 3 supports intuition and includes a limit to the analogy. Template 1 is fastest for revision. Small instructions about length, audience, and evidence change the style and completeness of the answer.

## 11. Real-World Challenge: Campus Rooftop Solar (Fictional Classroom Case)

> **Important:** Every site figure below is invented for a classroom exercise. No roof survey, structural assessment, electricity bill, utility approval, installer quote, or current regulation check has been performed. Do not use these calculations to build a real system.

### Prompt v1 — broad

> Propose practical solutions for optimizing solar panel placement on our campus rooftops to maximize energy output and minimize cost.

**Example response:** Survey roofs for shade, face panels toward the equator where practical, choose suitable equipment, compare installer quotes, and plan regular cleaning.

**Debrief:** This is generic. It gives no location, measurements, budget, energy demand, or deliverables.

### Prompt v2 — add context and requested outputs

> Classroom assumptions only: Our fictional campus has four buildings in Mangaluru, India, with flat RCC and sloped metal roofs. The available budget is ₹25,00,000. Assume 1,350 kWh per kWp per year, a value of ₹6.50 per generated kWh used on campus, annual O&M of ₹600 per kWp, installed cost of ₹48,000 per kWp on RCC and ₹45,000 per kWp on metal roofs. Treat roof areas as fictional. Give a step-by-step planning approach, state assumptions, estimate capacity and annual generation, compare two layouts within budget, and list major risks. Flag every assumption and missing measurement.

**Example response:** First survey and shade-map the roofs; then obtain a structural review, measure usable areas, estimate system sizes, compare quotations, confirm utility requirements, install, inspect, and monitor. The assumptions supplied are not site measurements. A hypothetical 50 kWp system at the assumed yield would generate **67,500 kWh/year** (50 × 1,350). If all energy offsets campus use at ₹6.50/kWh, gross annual bill savings would be **₹438,750**. At ₹30,000/year O&M, net annual savings would be **₹408,750**. These values depend on actual sunlight, shading, system losses, usage timing, tariff, and maintenance costs.

**Debrief:** The numbers make options comparable, but actual roof dimensions, shade, load, consumption, and tariffs are still missing.

### Prompt v3 — add constraints and complete deliverables

> Continue using only the fictional planning assumptions above. For this worked example, assume roof layouts can safely accommodate up to 50 kWp total after all setbacks and access lanes; actual structural capacity is unknown and must be checked by a qualified engineer. Compare: A) maximum energy, 50 kWp; B) least initial spend, 30 kWp on metal roof; C) balanced, 35 kWp metal plus 15 kWp RCC. Use the supplied costs, yield, energy value, and O&M assumptions. For each option show capacity, annual generation, capital cost, and simple payback using net annual savings after O&M. Include pros/cons, a checklist of information and approvals to verify with qualified professionals and the local utility, a high-level materials list, a milestone timeline, and measurable acceptance criteria. If a target cannot be supported, say so. Do not assert current regulatory requirements or present this as a real design.

### Example response to v3

#### Calculation method

- Annual generation = capacity (kWp) × 1,350 kWh/kWp/year.
- Annual gross savings = generation × ₹6.50/kWh.
- Annual O&M = capacity × ₹600/kWp/year.
- Simple payback = initial cost ÷ (gross savings − O&M). This ignores financing, degradation, taxes, tariff changes, and replacement costs.

#### Scenario comparison

| Scenario | Layout | Generation/year | Initial cost | Net savings/year | Simple payback |
|---|---|---:|---:|---:|---:|
| A. Maximum energy | 50 kWp metal roof | 67,500 kWh | ₹22.50 lakh | ₹4,08,750 | 5.5 years |
| B. Least initial spend | 30 kWp metal roof | 40,500 kWh | ₹13.50 lakh | ₹2,45,250 | 5.5 years |
| C. Balanced | 35 kWp metal + 15 kWp RCC | 67,500 kWh | ₹22.95 lakh | ₹4,08,750 | 5.6 years |

Option A costs ₹22.50 lakh (50 × ₹45,000). Option B costs ₹13.50 lakh. Option C costs ₹15.75 lakh + ₹7.20 lakh = ₹22.95 lakh. Each uses the same 50 kWp total in A/C or its listed capacity in B; generation and O&M are calculated from capacity. Net savings for A/C are ₹438,750 − ₹30,000 = ₹408,750. For B they are ₹263,250 − ₹18,000 = ₹245,250. All three options fit the fictional ₹25 lakh budget. On these assumptions, none reaches a four-year payback target.

#### Pros and cons

- **A — maximum energy:** Highest output at the assumed yield and lowest 50 kWp capital cost; concentrates the system on one roof and depends on that roof being suitable.
- **B — least initial spend:** Lowest capital commitment and simpler scope; produces less energy and leaves budget unused.
- **C — balanced:** Uses two roof types and spreads the system across buildings; costs more than A and introduces additional layout and electrical coordination.

#### Verification checklist

- Measure roof area, obstructions, shading by season, access routes, and safe setbacks.
- Obtain a structural engineer's review of roof condition, mounting loads, wind loads, and waterproofing.
- Review actual electricity bills, demand profile, sanctioned load, likely self-consumption, and applicable tariff with the campus.
- Ask the local electricity utility and qualified installer which approvals, interconnection rules, metering arrangements, and current standards apply.
- Confirm equipment certifications, electrical protection, earthing, fire access, warranties, and maintenance responsibilities with qualified professionals.

This is a checklist of questions to verify, not a statement of current law or approvals.

#### High-level materials and operation

Potential components include PV modules, mounting structures compatible with each roof, grid-interactive inverters, DC/AC cabling, isolators and protection devices, earthing and surge protection, metering/interface equipment as approved, and monitoring. A qualified designer must size and specify actual components. O&M planning should include safe cleaning, visual inspection, monitoring review, and professional electrical inspection on a documented schedule.

#### Illustrative milestones

| Weeks | Milestone |
|---|---|
| 1–2 | Site survey, shade assessment, and structural review |
| 3–4 | Preliminary layouts, energy analysis, and quotations |
| 5–8 | Utility and campus approvals; procurement after approval |
| 9–10 | Installation and electrical inspection |
| 11–12 | Commissioning, monitoring setup, and handover |

Actual timing depends on survey results, procurement, weather, and approvals.

#### Example acceptance criteria

- Final engineer-approved design fits the verified roof, access, and structural limits.
- Installed capacity and total price match the approved scope and budget.
- Required inspections and utility permissions are complete before operation.
- Monitoring works and commissioning records are handed over.
- First-year output is compared with a weather-adjusted estimate agreed before installation; investigate material shortfalls.
- No roof leaks or unresolved safety defects are found during agreed inspections.

### Overall solar prompt-refinement analysis

Prompt v1 produced broad tips. Prompt v2 added location, budget, assumptions, and requested estimates, allowing a numerical illustration. Prompt v3 added a defined comparison, calculation method, professional verification checklist, and boundaries against invented regulatory claims. The result is more complete and easier to audit, but the output remains only as reliable as its assumptions and real site data.

## Overall Reflection

Across these activities, useful prompts commonly specify the task, context, intended audience, format, constraints, and what to do when information is missing. Examples can help an AI follow a calculation or style, but examples should be varied enough not to teach an accidental pattern. A structured answer is easier to check, but structure alone does not guarantee truth. The user should verify calculations, translations, safety advice, and current rules with suitable sources or qualified people. AI output should be treated as a draft to evaluate, not unquestioned evidence.
