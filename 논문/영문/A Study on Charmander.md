[한국어](../국문/파이리에%20관한%20연구.md) · [日本語](../일문/ヒトカゲに関する研究.md) · [PDF](A%20Study%20on%20Charmander.pdf)

# Ignition, Maintenance and Temperature<br>of the Tail Flame of Charmander

<p align="center">A Model Based on Pokédex Entries, Combustion Theory and Physiology</p>

<p align="right">Aiden Azure</p>

<a name="abs"></a>

## Abstract

Charmander hatches with its tail already alight, and it is said to die if that flame goes out. How could such a flame be lit, what keeps it burning, why does it respond to mood, and how hot is it? We address these questions with a hypothetical model. Statements in the Pokédex are sorted into six types and read against diffusion flame theory, animal heat production and autonomic physiology. At the center of the model is a flame gland in the tail tip: substances stored apart mix at hatching and ignite, the flame then feeds on fuel derived from body fat, and a sphincter meters the supply.

Assuming a body mass of 18.7 lb (8.5 kg), we estimate flame temperatures of roughly 1,490 °F (810 °C) when weakened, 2,120 °F (1,160 °C) when joyful, 2,260 °F (1,240 °C) when calm and 2,890 °F (1,590 °C) when enraged, with a daily energy requirement of about 810 kcal. A calm flame is unlikely to set off a ceiling heat detector and is only a minor source of warmth for its owner. We advise keeping it at least 12 inches (30 cm) from anything combustible. The Blaze ability is interpreted as a shift in how the remaining fuel is allocated. These figures are model outputs resting on stated assumptions, not measurements.

Keywords: Charmander, tail flame, Blaze, Solar Power, diffusion flame, self-ignition, autonomic nervous system, flame temperature

## Contents

- [1. Introduction](#c1)
  - [1.1 Motivation](#c11)
  - [1.2 Research questions](#c12)
  - [1.3 Scope and organization](#c13)
- [2. Theoretical Background and Prior Work](#c2)
  - [2.1 Diffusion flames](#c21)
  - [2.2 Flame temperature and color](#c22)
  - [2.3 Biological heat production and emotion](#c23)
  - [2.4 Prior work](#c24)
- [3. Methods](#c3)
  - [3.1 Procedure](#c31)
  - [3.2 Equations](#c32)
  - [3.3 Assumptions by state](#c33)
- [4. Flame Structure and Life Linkage](#c4)
  - [4.1 Analysis of Pokédex descriptions](#c41)
  - [4.2 Structure of the flame gland](#c42)
  - [4.3 Initial ignition at hatching](#c43)
  - [4.4 Maintenance and flow control](#c44)
  - [4.5 Life linkage](#c45)
- [5. How the Flame Changes with State](#c5)
  - [5.1 Effects of emotional state](#c51)
  - [5.2 Effects of health status](#c52)
  - [5.3 Temperature and radiation](#c53)
  - [5.4 Fuel use and energy demand](#c54)
- [6. Living Environment and Safety](#c6)
  - [6.1 Flame management during sleep](#c61)
  - [6.2 Effects of low ambient temperature](#c62)
  - [6.3 Effects of rain and immersion](#c63)
  - [6.4 Fire detectors](#c64)
  - [6.5 Safe distance](#c65)
- [7. Analysis of Battle Statistics and Abilities](#c7)
  - [7.1 Base stats](#c71)
  - [7.2 Blaze](#c72)
  - [7.3 Solar Power](#c73)
  - [7.4 Fire moves](#c74)
- [8. Discussion](#c8)
  - [8.1 Consistency with the Pokédex](#c81)
  - [8.2 Sensitivity](#c82)
  - [8.3 Alternative hypotheses](#c83)
  - [8.4 Limitations](#c84)
  - [8.5 Strength of support](#c85)
- [9. Conclusion](#c9)
- [References](#ref)

<a name="c1"></a>

## 1. Introduction

<a name="c11"></a>

### 1.1 Motivation

Charmander is a Fire-type Pokémon standing 2 ft (0.6 m) tall and weighing 18.7 lb (8.5 kg) [18]. According to the Pokédex, a flame burns on the tip of its tail from birth, and its life ends if that flame is extinguished. The flame reflects vitality and health and changes shape with the animal's mood, which makes it, in effect, a visible readout of physiological state. What the Pokédex never tells us is how it works.

The Pokédex statements place tight limits on any explanation. The flame must be present from the outset without an outside spark, survive sleep, tolerate a splash of water in a healthy animal, and be beyond recovery once lost. A flame that relit easily would undercut the claim that losing it is fatal, while a mere ornament unconnected to the body's fuel could not serve as a sign of health. A satisfactory account therefore has to meet every condition at once. We organize the problem around ignition, fuel supply and regulation, and attach numbers to our assumptions so that any inconsistencies among them come to light.

<a name="c12"></a>

### 1.2 Research questions

Q1. How is the tail flame lit at birth and kept burning?

Q2. Why is the loss of the flame fatal?

Q3. Why do its shape and intensity vary with emotion?

Q4. How hot is it in different states, and do those values agree with the Pokédex?

Q5. What does a flame model imply about base stats, abilities and moves?

<a name="c13"></a>

### 1.3 Scope and organization

We examine only Charmander: its Pokédex entries, base stats, abilities and moves. Its evolved forms are not used as evidence. The work is theoretical, relying on textual analysis and model calculations rather than experiment. We treat what the Pokédex says as observation and anything it does not say, such as internal anatomy or chemistry, as hypothesis, using "states" for the former and "assume" or "interpret" for the latter. Computed values are more informative as comparisons between states than as absolute figures.

Sections 2 and 3 set out the theory and methods. Section 4 takes up the structure of the flame and how it is ignited and maintained (Q1, Q2). Section 5 deals with variation across states and with temperature (Q3, Q4), Section 6 with daily living and safety, and Section 7 with battle data (Q5). Section 8 evaluates the model, and Section 9 concludes.

<a name="c2"></a>

## 2. Theoretical Background and Prior Work

<a name="c21"></a>

### 2.1 Diffusion flames

A diffusion flame is one in which fuel and oxygen are supplied separately and burn where they meet. Fuel vapor spreads outward and oxygen inward, and reaction takes place in a thin sheet, the reaction zone, where the two arrive in suitable proportions. Just inside that sheet the fuel is hot but starved of oxygen, so it breaks down into fine soot. The glowing soot is what gives a candle its yellow light.

How fast such a flame burns depends chiefly on how fast fuel and oxygen can meet. In the laminar regime, flame height scales with the volumetric flow of fuel [19]; an animal able to control that flow could therefore control the size of its flame. The flame also feeds some heat back to its fuel source and vaporizes the next portion to be burned. As long as this loop holds, no new spark is required. Cut off either fuel or oxygen and the flame dies [5].

At higher flow rates the flame turns turbulent and loses its regular shape. For a buoyant source of diameter D (in meters), the flicker frequency is approximately f ≈ 1.5/√D Hz [3]. Note that this relation comes from buoyant plumes and pool fires; a flame the size of a candle's generally does not flicker periodically in still air [6].

<a name="c22"></a>

### 2.2 Flame temperature and color

The adiabatic flame temperature, the ceiling reached when no heat escapes, is about 2,200–2,300 K for hydrocarbons burning in air [7]. Actual flames lose heat and run cooler, with a candle peaking near 2,550 °F (1,400 °C) [24]. A sooty, luminous flame behaves much like a blackbody: as it gets hotter, its emission peak moves to shorter wavelengths and its visible output climbs steeply [10].

The adiabatic value is an ideal in which all the heat released goes into the combustion products. A real flame sheds heat as visible and infrared radiation, by convection into the surrounding air and by conduction back to the nozzle. Small flames, having much surface for their volume, suffer these losses acutely. Our efficiency factor η rolls them all into one number and so cannot tell us which of them dominates.

Color hints at temperature without measuring it. Soot glows red, then orange, yellow and toward white as it heats, yet its brightness also depends on how much soot there is. Blue light, by contrast, is emitted by particular molecules in well-mixed, nearly soot-free regions. In every state considered here the emission peak falls in the infrared, so what the eye sees is only a sliver of the total. That is why a modest rise in temperature can change apparent brightness dramatically.

<a name="c23"></a>

### 2.3 Biological heat production and emotion

Animals generate heat mainly by oxidizing nutrients gradually within their cells, with no flame involved. Basal metabolic rate for a body mass of M kg is commonly estimated at about 70M<sup>0.75</sup> kcal per day [13], an expression that distills Kleiber's early work [12]. Because fat packs more energy per gram than carbohydrate or protein and is well suited to storage, we take the flame's fuel to be a product of fat breakdown. It should be said that no real animal is known to have an organ that burns fat steadily outside its body.

Bombardier beetles show that a living body can produce a violent exothermic reaction by keeping reactants apart and mixing them on demand [2]. Their spray, however, reaches only about 212 °F (100 °C), far too cool to ignite fat. Our igniting agent borrows the beetle's principle but has to be a hypothetical substance that burns considerably hotter. This is among the weakest links in the model.

On the emotional side, psychological stress has been shown to raise core temperature in animals [17], and sympathetic pathways help regulate body heat [14]. Building on these findings, we assume that anger increases Charmander's fuel supply.

<a name="c24"></a>

### 2.4 Prior work

Discussion of the tail flame has largely taken place in fan analyses and popular science pieces. The fan blog The Science of Pokemon (2012) attributed it to flammable gas generated during digestion [21]. The Tumblr blog scientificpokedex likened it to an internal process akin to breathing and read its strength as a sign of health [20]. Like us, both look for the source of the flame inside the body.

Others have taken different angles. A slide presentation, Physics of pokemon, held that a larger tail flame means a stronger Charmander [15]. Walrod (2025) placed Charmander in the lineage of the salamander of Western legend and noted the idea that it dies when its flame goes out [23].

The sources we found address one or two facets, such as fuel or symbolism, without bringing the timing of ignition, the link between extinction and death, the emotional response and the temperature together in a single quantitative framework. Web searches conducted through December 25, 2026 turned up no academic study offering a quantitative estimate of the temperature of Charmander's tail flame.

<a name="c3"></a>

## 3. Methods

<a name="c31"></a>

### 3.1 Procedure

We proceeded in four steps. First, we gathered Charmander's Pokédex entries across game versions [18] and grouped those with the same meaning, treating differently worded entries that describe the same phenomenon as a single type. Second, we asked of each type what the body would need for it to be true, which yielded four requirements: ignition, storage and transport of fuel, control of flow, and protection from heat. Third, we defined four states (calm, joyful, enraged and weakened) and assigned each a heat release rate, flame diameter and efficiency. Fourth, we checked the results against the Pokédex again and treated any mismatch in the discussion as a fault in our assumptions.

<a name="c32"></a>

### 3.2 Equations

> B = 70 M<sup>0.75</sup>　　(1) Basal metabolic rate

> ṁ<sub>fat</sub> = Q / 37.7 kJ·g⁻¹　　(2) Fuel consumption

> ṁ<sub>O₂</sub> = Q / 13.1 MJ·kg⁻¹　　(3) Oxygen demand [9]

> f ≈ 1.5 / √D　　(4) Flickering frequency

> T = T₀ + η (T_ad − T₀)　　(5) Flame temperature

> λ<sub>max</sub> = 2,898 / T (µm)　　(6) Wien's displacement law

Here Q denotes heat release rate (W) and D flame diameter (m). We set T₀ = 300 K and T_ad = 2,250 K, the midpoint of the published range. η is the fraction of the possible temperature rise, up to the adiabatic limit, that is actually achieved; for a candle it is roughly 0.70.

The figure of 37.7 kJ/g in Eq. (2) is the familiar value of about 9 kcal per gram of fat. The 13.1 MJ/kg in Eq. (3) reflects the near-constant heat released per kilogram of oxygen consumed across a wide range of organic fuels [9]. The two can be cross-checked. Burning a representative fat molecule (C<sub>57</sub>H<sub>104</sub>O<sub>6</sub>) completely takes about 2.9 g of oxygen per gram of fat, and 37.7 kJ divided by 2.9 g is about 13 kJ per gram of oxygen, in agreement with Eq. (3). Air volume follows from the oxygen mass, the mass fraction of oxygen in air (0.233) and the density of air (1.2 kg/m³).

Equation (5) is not a rigorous thermodynamic calculation. It is a simple interpolation between room temperature and the published upper limit. Temperature in this scheme depends on η alone, not directly on Q or D, so altering our assumptions about those two changes fuel use and flicker frequency but leaves temperature untouched. The temperature results therefore stand or fall with the reasoning behind each value of η.

<a name="c33"></a>

### 3.3 Assumptions by state

Table 1 lists the assumptions for the four states.

<b>Table 1. Assumptions by state</b>

| State | Q (W) | D (m) | η | Basis |
|:---:|:---:|:---:|:---:|:---:|
| Weakened | 5 | 0.02 | 0.40 | Supply 1/4 of calm; large heat loss of a small flame |
| Calm | 20 | 0.04 | 0.62 | Reference state; smaller flame than a candle |
| Joyful | 24 | 0.05 | 0.58 | Tail motion increases air intake and cooling |
| Enraged | 60 | 0.07 | 0.80 | Sympathetic activation, 3× supply, enhanced mixing (assumed) |

At 20 W, the calm flame is weaker than that of a small candle; we chose this so that body fuel alone could sustain it through sleep and rest. A joyful Charmander moves more but faces no threat, so we raised the supply by only 20%. For rage we assume an acute stress response and triple the supply. In the weakened state the capacity to produce and deliver fuel is taken to be impaired, and the supply falls to a quarter. Diameters range from 0.8 to 2.8 in (2 to 7 cm) on the premise that the flame's base widens with output. Since nothing can be measured, the priority in choosing these values was to get their ordering right.

<a name="c4"></a>

## 4. Flame Structure and Life Linkage

Here we draw from the Pokédex the conditions a model must meet, then describe the flame gland, ignition, maintenance and the link to survival in turn.

<a name="c41"></a>

### 4.1 Analysis of Pokédex descriptions

The entries fall into the six types shown in Table 2. Table 3 gives the text for each version.

<b>Table 2. Types of Charmander Pokédex descriptions</b>

| Type | Summary | Versions (examples) | Question |
|:---:|:---:|:---:|:---:|
| Innate and life-linked | Burns from birth; life ends if it goes out | FireRed, Y, Shield | 1, 2 |
| Health indicator | Symbol of life force; strong when healthy, weak when listless | Gold, Silver, Diamond, Black | 2, 3 |
| Emotional response | Wavers when happy, blazes when angry | Ruby, Sapphire, Emerald | 3 |
| Relation to water | Steam rises in rain; burns even if slightly wet when healthy | Blue, Crystal, LeafGreen, Sword | 4 |
| Burning sound | A sound of burning is heard in quiet places | Yellow, Let's Go | 1 |
| Disposition | Likes hot things | Red, Blue, LeafGreen, Sword | 4 |

<b>Table 3. Charmander Pokédex entries by version [18]</b>

| Versions | Entry | Type |
|:---:|:---:|:---:|
| Red, Blue | Obviously prefers hot places. When it rains, steam is said to spout from the tip of its tail. | Disposition, water |
| Yellow, Let's Go Pikachu, Let's Go Eevee | The flame at the tip of its tail makes a sound as it burns. You can only hear it in quiet places. | Burning sound |
| Gold, HeartGold | The flame on its tail shows the strength of its life force. If it is weak, the flame also burns weakly. | Health |
| Silver, SoulSilver, X | The flame on its tail indicates CHARMANDER’s life force. If it is healthy, the flame burns brightly. | Health |
| Crystal | If it’s healthy, the flame on the tip of its tail will burn vigorously, even if it gets a bit wet. | Health, water |
| Ruby, Sapphire, Omega Ruby, Alpha Sapphire | The flame that burns at the tip of its tail is an indication of its emotions. The flame wavers when CHARMANDER is enjoying itself. If the POKéMON becomes enraged, the flame burns fiercely. | Emotion |
| FireRed, Y, Shield | From the time it is born, a flame burns at the tip of its tail. Its life would end if the flame were to go out. | Innate, life |
| LeafGreen, Sword | It has a preference for hot things. When it rains, steam is said to spout from the tip of its tail. | Disposition, water |
| Emerald | The flame that burns at the tip of its tail is an indication of its emotions. The flame wavers when CHARMANDER is happy, and blazes when it is enraged. | Emotion |
| Diamond, Pearl, Platinum, Black, White, Black 2, White 2 | The fire on the tip of its tail is a measure of its life. If healthy, its tail burns intensely. | Health |
| Brilliant Diamond, Shining Pearl | The fire on the tip of its tail is a measure of its life. If the Pokémon is healthy, its tail burns intensely. | Health |

Table 3 covers 30 versions. Health accounts for 15 (half), emotion for 5, disposition and water for 4, the sound of burning for 3, and birth and survival for 3. The Pokédex's most frequent point, then, is that the flame shows how the body is doing, and any model should treat the flame as part of the fuel system, not as a separate device. Phrases such as "life force" and "a measure of its life" tie its strength directly to vitality.

<b>Innateness and link to survival.</b> These entries set the framework. A flame present from birth implies that ignition is part of hatching, so obtaining fire from outside afterward will not do. That life ends when the flame goes out implies either that it cannot be relit or that whatever puts it out is already fatal. Our model allows for both.

<b>Health and emotion.</b> Both types say that the strength of the flame follows the state of the body; they differ in time scale. Changes tied to health can be read as lasting days or longer, and those tied to emotion as lasting seconds to minutes. We explain the former by the capacity to make and store fuel and the latter by rapid control of flow through a sphincter and its nerves.

<b>Relation to water.</b> We take the steam that spouts from the tail tip in the rain to be water flashing off the flame, which puts the surroundings of the flame above 212 °F (100 °C). The entry about burning through a light wetting adds the condition that the animal be healthy. Resistance to water is thus not fixed but depends on bodily condition, linking these entries to those on health.

<b>Combustion sound.</b> A sound audible only in quiet places must be very faint, as one would expect of a gentle, slow-jet flame. It might come from tiny pops as fuel vaporizes or from air currents, but the Pokédex gives no way to choose.

<b>Thermal preference.</b> A liking for heat says nothing directly about the flame. It does fit a body built to withstand high temperatures, and the idea that fuel may circulate better when the body is warm. We return to this under cold (Section 6) and Solar Power (Section 7).

<a name="c42"></a>

### 4.2 Structure of the flame gland

We posit an organ at the tip of the tail, the flame gland. Figure 1 shows where it sits and Figure 2 how it is built and operates. The gland holds a small reserve of fuel delivered by a supply vessel, and a sphincter on the outlet duct, opened by sympathetic signals, sets the flow. The flame itself has an inner zone of fuel vapor, a luminous zone of glowing soot and an outer reaction zone where fuel burns in oxygen. The sphincter, its nervous control and the heat-resistant tissue are assumptions introduced to make the model concrete.

<p align="center"><img src="figures/fig1.en.svg" alt="Official Charmander illustration marked with the tail flame, the hypothesized position of the flame gland and the hypothesized path of the fuel vessel" width="600"><br>Figure 1. Tail flame and hypothesized position of the flame gland<br><sub>Illustration © Nintendo · Creatures · GAME FREAK</sub></p>

<p align="center"><img src="figures/fig2.en.svg" alt="Top: the three stages of ignition at hatching: separate storage, membrane rupture, ignition. Bottom: cross-section of the tail tip in the ordinary state: fuel vessel, flame gland, regulating sphincter, sympathetic nerve, heat-resistant tissue, tail bone, and the fuel-vapor region, luminous region and reaction zone of the flame" width="600"><br>Figure 2. Hypothesized structure and operation of the flame gland (schematic, not to scale)</p>

<b>Thermal protection.</b> Carrying a flame of roughly 1,800 °F (1,000 °C) next to the body demands tissue that can take the heat. The reaction zone of a diffusion flame sits a little away from the fuel outlet, with relatively cool vapor at its base, so the skin never meets the hottest region. The exposure is nonetheless continuous, and we assume thick scales, heat-resistant tissue and a blood supply that carries heat off.

<a name="c43"></a>

### 4.3 Initial ignition at hatching

The thorniest part of "from birth" is timing. A flame lit early inside the egg would injure the occupant; one lit long after hatching would contradict the Pokédex. We propose two chambers in the tail tip of the unhatched Charmander, separated by a thin membrane. One holds lipid fuel drawn from the yolk, and the other an agent that reacts violently on contact with air or fuel.

Three safeguards prevent ignition before hatching. The tail tip is bathed in the fluid of the egg; although respiratory gases cross the shell, too little air reaches the submerged tip to support a flame; and the membrane keeps the two substances apart. Hatching removes these barriers one after another. The tail pushes against the shell, the membrane ruptures, and the tip meets air for the first time, bringing fuel, heat and oxygen together. Table 4 and Figure 2(A) summarize the sequence. Ignition is thus timed by the order of events at hatching, not left to chance.

<b>Table 4. Hatching stages and ignition conditions (assumed)</b>

| Stage | State of the tail tip | Ignition possible? |
|:---:|:---:|:---:|
| Before hatching | Immersed; membrane closed | No |
| Shell breaks | Starts to meet air; still wet | Low |
| Tail emerges | Membrane bursts; substances mix | Ignition begins |
| Moisture dries | Flame heat vaporizes fuel | Sustained |

A newly emerged tail tip is wet and must dry first. Boiling off 0.05 g of water takes about 130 J, roughly six seconds' output of a calm flame, whereas bringing 1 mg of fat fuel to several hundred degrees Fahrenheit takes only about 1 J. The quantity of igniting agent needed is therefore probably set more by the moisture to be overcome than by the fuel to be heated. A hatchling that lifted its tail to dry would improve its chances, though nothing in the Pokédex describes such behavior.

Since there is only one ignition, the hatching environment is critical. An egg that breaks under water, or hatches somewhere cold and damp, may fail to light. Eggs should be kept warm, dry and away from anything flammable. This account of ignition exists to satisfy the stated conditions and cannot be verified.

<a name="c44"></a>

### 4.4 Maintenance and flow control

Once lit, the flame is supplied in four stages (Figure 2(B)): storage, breakdown, transport and release. Stored fat is broken down, carried to the tail in the blood as fatty acids and related compounds, pooled briefly in the flame gland and released through the outlet duct. Because the gland acts as a buffer, a momentary interruption of blood flow does not snuff the flame.

A calm flame consumes about 0.53 mg of fuel per second, or 0.07 oz (1.9 g) per hour, a load we assume the circulation can readily carry. When Charmander is enraged the rate rises to about 1.6 mg per second. Heat from the flame vaporizes each new portion of fuel, so combustion continues without relighting. The faint sound reported in quiet surroundings may be this vaporizing, burning fuel.

<a name="c45"></a>

### 4.5 Life linkage

We can suggest three routes from a lost flame to death, not equally important. First, the gland is linked to the circulation, so unburned fuel would build up. Second, the igniting agent is used up at hatching, leaving no way to relight. Third, the flame helps shed body heat. Section 6.2 shows, however, that it affects body temperature very little, so this third route is weak.

In this model the flame is a window on the entire fuel system. Malnutrition depletes the fat stores, poor circulation throttles delivery, and nerve damage leaves the sphincter unable to open fully; each shrinks the flame. Causation can also run the other way: if the flame is put out first, say by immersion, it cannot be relit and fuel remains in the outlet path. The rule that Charmander dies when its flame goes out may therefore involve cause and effect in both directions. How long the process takes, and by what mechanism it ends in death, the model cannot say.

<a name="c5"></a>

## 5. How the Flame Changes with State

This section looks at how emotion and health change the flame and calculates temperature and fuel use for each state.

<a name="c51"></a>

### 5.1 Effects of emotional state

Table 5 summarizes the behavior in each state, and Figure 3 compares the shapes.

<b>Table 5. Flame behavior by state</b>

| State | Flow (calm = 1) | Frequency if flickering (Hz) | Expected appearance |
|:---:|:---:|:---:|:---:|
| Weakened | 0.25 | 10.6 | Small, rapid trembling |
| Calm | 1.0 | 7.5 | Upright and steady |
| Joyful | 1.2 | 6.7 | Sways side to side |
| Enraged | 3.0 | 5.7 | Large, violent motion |

<p align="center"><img src="figures/fig3.en.svg" alt="Comparison of flame shape and relative height in the weakened, calm, joyful and enraged states" width="600"><br>Figure 3. Flame shape by state (schematic with height proportional to fuel flow; color does not indicate temperature)</p>

The frequencies listed extrapolate Eq. (4) to small flames and are for reference only. A real flame of candle size may barely flicker in the absence of wind or motion [6].

<b>Calm.</b> With a steady supply and little movement, buoyancy holds the flame upright. A flame this small should scarcely change shape without a draft, in keeping with a sound that can be heard only where it is quiet.

<b>Joyful.</b> The Pokédex says the flame wavers when Charmander is enjoying itself. A 20% increase in flow would hardly produce a visible wobble, so the motion must come mainly from the tail. A swinging tail exposes the flame to what amounts to a crosswind, tilting it and distorting it at each reversal. More air is entrained and cooling increases, which is why we assign a lower efficiency than for the calm state.

<b>Enraged.</b> Sympathetic arousal opens the sphincter and boosts the flow. For a laminar diffusion flame, three times the flow means roughly three times the height [19], and the faster jet also mixes more vigorously with air. Add a bristling body and a lashing tail, and the flame looks large and ferocious. At around 60 W, though, it is too small to be turbulent; we attribute its fury to abrupt changes in flow and to the movement of the tail. As the anger passes, the sphincter closes and the flame returns to normal. Prolonged rage burns fuel at three times the usual rate and takes a toll on the body.

<a name="c52"></a>

### 5.2 Effects of health status

<b>Weakened.</b> Less fuel means a smaller flame, which loses proportionally more heat and runs cooler. A cooler flame returns less heat to its fuel, and vaporization slackens further. This vicious circle pushes the flame toward its lower limit, where a gust or a splash can finish it. Hence the need to shelter a frail Charmander from wind and rain.

The Pokédex has the flame burning strongly in a healthy animal and feebly in a weak one. Table 6 divides this range into stages according to fuel reserves. The stages and time spans are our own assumptions and do not appear in the Pokédex.

<b>Table 6. Stages by fuel reserve (assumed)</b>

| Stage | Situation | Flame | Action needed |
|:---:|:---:|:---:|:---:|
| Normal | Enough food | Calm, about 20 W | Routine care |
| Caution | 1–3 days unfed | Slightly smaller | Feed and rest |
| Danger | Long starvation, illness, injury | Small, about 5 W | Keep warm and sheltered; treat |
| Critical | Wavering, about to go out | Near the sustaining limit | Treat at once; no water |

A Charmander that goes three days without food while keeping a calm flame spends about 2,300 kcal, basal metabolism included, or about 9 oz (250 g) of fat: nearly a third of the assumed 1.9 lb (850 g) reserve. If it then turns the flame down to the weakened level of 5 W, daily expenditure drops from about 760 kcal to about 450 kcal, stretching the reserve considerably. A shrinking flame may thus be thrift rather than failure.

Thrift has limits. A small flame is easily doused by rain or wind and cannot be rekindled, so a weakened Charmander needs both food and a place where its flame is safe. Illness or injury can disrupt the breakdown and transport of fuel and weaken the flame even when fat is plentiful. The Pokédex offers no clues about aging or life span, so we leave them aside.

<a name="c53"></a>

### 5.3 Temperature and radiation

Table 7 and Figure 4 present the estimates for each state, with visible light defined as 380–780 nm.

<b>Table 7. Estimated temperature and radiation by state</b>

| State | Temp. (K) | Temp. (°F) | λ<sub>max</sub> (µm) | Visible fraction (%) | Visible emission (calm=1) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Weakened | 1,080 | 1,485 | 2.68 | 0.004 | 0.005 |
| Joyful | 1,431 | 2,116 | 2.03 | 0.11 | 0.48 |
| Calm | 1,509 | 2,257 | 1.92 | 0.18 | 1.0 |
| Enraged | 1,860 | 2,889 | 1.56 | 1.01 | 13.2 |

<p align="center"><img src="figures/fig4.en.svg" alt="Bar chart of estimated temperature by state: weakened 1,485, joyful 2,116, calm 2,257, enraged 2,889 degrees Fahrenheit, uncertainty about 180 degrees" width="600"><br>Figure 4. Estimated flame temperature by state (°F, error bars ±180)</p>

The calm value of 2,257 °F falls short of a candle's peak of about 2,550 °F because we assumed both a lower output and a low efficiency. The joyful value is about 80 K (140 °F) lower than the calm one, reflecting the cooling effect of the wavering, but that gap lies within the model's uncertainty of ±100 K (±180 °F). We cannot claim that happiness cools the flame. The gap of about 350 K (630 °F) between rage and calm, by contrast, exceeds the uncertainty and is meaningful within the model.

Besides running about 350 K hotter, the enraged flame would emit roughly 13 times as much visible light as the calm one if both were ideal blackbodies. The weakened flame would emit about 1/200 as much. The trend matches the description of a flame that burns bright in health and dimly in weakness.

Total radiant power per unit area scales with the fourth power of absolute temperature [10]. The enraged flame is 1.23 times as hot as the calm one, so it radiates about 2.3 times as much overall, and because a larger share of that is visible, it appears about 13 times brighter. These ratios treat the flame as a perfect blackbody. A real flame is partly transparent, with an emissivity well below 1, and the difference seen in a lit room would be less striking.

<a name="c54"></a>

### 5.4 Fuel use and energy demand

Equation (1) gives a basal metabolic rate of about 349 kcal per day (16.9 W). The 20 W calm flame exceeds it, so fuel for the flame must be budgeted separately. Table 8 lists the requirements by state; air volumes are minima that assume all the oxygen is consumed.

<b>Table 8. Fuel and oxygen demand by state</b>

| State | Fat, oz/day (g) | Oxygen (mg/s) | Air (mL/s) | Fat lasts (days) |
|:---:|:---:|:---:|:---:|:---:|
| Weakened | 0.41 (11.5) | 0.38 | 1.4 | 74 |
| Calm | 1.6 (46) | 1.53 | 5.5 | 18.5 |
| Joyful | 1.9 (55) | 1.83 | 6.6 | 15.5 |
| Enraged | 4.9 (138) | 4.58 | 16.4 | 6.2 |

At rest the flame burns about 1.6 oz (46 g) of fat a day, roughly 0.5% of body mass. A 1.9 lb (850 g) reserve could feed the flame alone for about 18 days without food. If basal metabolism must also be met from fat, the daily demand is about 760 kcal and the reserve lasts only about 10 days. Even a few days of fasting could therefore show in the flame.

For a day made up of 19 calm hours (sleep included), 4 joyful hours and 1 enraged hour, the flame uses about 461 kcal; with 349 kcal of basal metabolism the total is about 810 kcal. Because activity, growth and digestive losses are omitted, this is close to a floor. Table 9 translates the figure into everyday foods for scale. It is not a description of what Charmander eats or ought to be fed.

<b>Table 9. Example of food worth about 810–860 kcal (for energy conversion)</b>

| Food | Amount | Energy (kcal, approx.) |
|:---:|:---:|:---:|
| Plain bagel | 1 | 270 |
| Peanut butter | 2 tbsp | 190 |
| Boiled eggs | 2 | 150 |
| Chicken breast | 3.5 oz (100 g) | 165 |
| Small apple | 1 | 75 |
| Total | - | 850 |

<b>Oxygen and carbon dioxide.</b> A calm flame draws about 5.5 mL of air per second, or 0.7 cu ft (20 L) per hour. Since a gram of fat yields about 2.8 g of carbon dioxide, the flame gives off about 0.18 oz (5 g), or 0.1 cu ft (3 L), per hour. Over 8 hours in an unventilated bedroom of roughly 10 ft × 10 ft × 8 ft (21.6 m³), that adds about 1,100 ppm. This is not an immediate hazard, but rage triples it, so ventilation matters. Incomplete combustion could also yield carbon monoxide, which we have not estimated.

<a name="c6"></a>

## 6. Living Environment and Safety

We now apply these results to sleep, cold, rain, fire detection and safe clearance.

<a name="c61"></a>

### 6.1 Flame management during sleep

The flame has to stay lit through the night. During sleep the parasympathetic system prevails and movement nearly stops, so we assume the sphincter narrows and output drops to 15 W, three quarters of the calm level. That remains well above the 5 W of the weakened state and leaves a safety margin.

Over 8 hours, a 15 W flame burns about 0.39 oz (11 g) of fat, compared with about 0.53 oz (15 g) at 20 W, lowering the daily requirement slightly from about 810 to 780 kcal. In an unventilated 763 cu ft (21.6 m³) room it raises carbon dioxide by about 800 ppm. A person sharing the room adds their own breathing to the total, so fresh air is needed.

The chief danger at night is a change of position. A tail that ends up under the bedding or under its owner is starved of air; the flame may falter, or it may set something alight. Charmander should sleep on a noncombustible surface with nothing covering it. Even when it curls up, the tail tip should stay clear of its body.

<a name="c62"></a>

### 6.2 Effects of low ambient temperature

Could the tail flame keep Charmander warm? Using the approximation 0.1M<sup>2/3</sup> (the coefficient lies within the 0.057–0.13 range reported for rabbits and other animals [11]), its surface area is about 4.5 sq ft (0.42 m²). Ignoring insulation and taking a heat transfer coefficient of 8 W/m²·K (within the 2–25 W/m²·K range for natural convection in gases [10]) with skin at 95 °F (35 °C), the body loses about 50 W at 68 °F (20 °C) and about 120 W at 32 °F (0 °C).

Most of the calm flame's 20 W rises and is lost. Even if a tenth returned to the body, that would be only about 2 W, so the tail is no space heater. Coping with 32 °F rather than 68 °F could require up to about 70 W of extra heat, or around 1,400 kcal a day, although curling up, insulating scales and skin, and reduced blood flow to the extremities would cut this.

The Japanese entry in Pokémon Sleep, however, says that a curled-up, sleeping Charmander is thought to warm itself with its tail flame. The estimate above assumes an outstretched posture. Curling up shrinks the exposed surface and brings the tail close to the body, so more of the flame's radiant heat and warmed air can reach it. If, say, 30% of the 15 W sleeping output reached the body, that would be about 4.5 W, close to a tenth of the roughly 50 W lost at 68 °F (20 °C). A curled Charmander can thus use its flame as a supplementary source of heat, though the flame alone cannot keep out the cold.

The result sits comfortably with Charmander's liking for heat: carrying a flame does not protect it from cold. In a long cold spell, fat burned to stay warm is unavailable to the flame, which may weaken. Cold air has little direct effect on flame temperature; lowering T₀ in Eq. (5) to 273 K changes the result by only about 10 K.

<a name="c63"></a>

### 6.3 Effects of rain and immersion

Heating and evaporating a gram of water that starts at 68 °F (20 °C) takes about 2.59 kJ. Even if every joule went into evaporation, a calm flame could dispose of only about 0.46 g per minute. For rain falling on a horizontal disk of diameter D, that corresponds to about 0.9 in (22 mm) per hour. Because only part of the heat reaches the water, and the water cools the fuel surface, lighter rain could still extinguish it. The figure is consistent with a flame that survives a slight wetting, but heavy rain is a real threat.

Crystal and related entries specify that the animal must be healthy for the flame to withstand getting wet. In the model a weakened flame (5 W) evaporates about 0.12 g per minute, a quarter of the calm rate. A 0.1 g splash costs a calm flame about 13 seconds of heat but a weak one about 52 seconds. Yet because we also gave the weak flame a quarter of the area, the tolerable rainfall rate works out the same. A simple heat balance thus cannot account for the condition by itself; we must add that a small, cool flame with little heat feedback is more easily broken.

If 0.4 in (10 mm) of rain an hour landed on the flame's horizontal area and all of it evaporated, the cost would be about 9 W, nearly half the calm output. An enraged flame is three times as powerful but also wider and catches more rain, so its limit is much the same. Wind-driven rain, the angle of the tail and drop size all matter in practice, and tucking the tail under the body or under cover greatly reduces exposure.

Immersion is another matter. Under water the flame loses its oxygen and its heat almost at once and cannot survive. With no means of relighting, this is the gravest hazard of all. The tail tip should be held clear of the water at bath time, and deep water avoided. Extinguisher agents and wet blankets are dangerous for the same reason.

<a name="c64"></a>

### 6.4 Fire detectors

Table 10 summarizes the expected responses. The three devices sense different things: a heat alarm the surrounding temperature, a smoke alarm airborne particles, and a flame detector ultraviolet or infrared light. That the flame exceeds 1,800 °F therefore tells us nothing about whether it will be noticed. For a heat detector, what counts is heat release rate and distance, not flame temperature. By the time 20 W of heat reaches the ceiling, it has been diluted in a great deal of air.

According to the approximation, the ceiling would have to be within about 4.7 in (12 cm) of the tail tip (calm) or 7.1 in (18 cm) (enraged) for the temperature to approach the activation point. Those distances lie outside the formula's valid range, so a Charmander sleeping under a desk or shelf deserves separate caution.

<b>Table 10. Expected response by detector type</b>

| Type | Expected | Basis |
|:---:|:---:|:---:|
| Heat (fixed-temp.) | No alarm | Ceiling rise below 2 °F |
| Smoke (photoelectric) | Unlikely | Little smoke assumed; steam is an exception |
| Flame (UV/IR) | Only if close | Within 1.3–2.3 ft (0.4–0.7 m) under our assumptions |

<b>Heat detectors.</b> With an 8 ft (2.4 m) ceiling and the tail tip 1 ft (0.3 m) off the floor, 7 ft (2.1 m) separates flame and ceiling. The ceiling-jet approximation for the temperature rise directly above a fire, ΔT = 16.9 Q<sup>2/3</sup> / H<sup>5/3</sup> (Q in kW, H in m) [1], gives about 0.7 °F for a calm flame and 1.4 °F for an enraged one, nowhere near enough to trip a fixed-temperature detector rated around 158 °F (70 °C). The formula was derived for larger fires and should be read only as an order of magnitude.

<b>Smoke detectors.</b> A small, steady flame makes almost no smoke and is unlikely to trigger one, though we have not quantified this because Charmander's fuel and soot yield are unknown. Steam raised by rain could set off a false alarm in a photoelectric unit.

<b>Flame detectors.</b> Ultraviolet and infrared detection is highly sensitive to distance. One manufacturer rates its detector to see an n-heptane fire of about 1.1 sq ft (0.1 m²) at up to about 92 ft (28 m) on the highest setting [4]. If we take that fire to be about 100 kW and assume radiant intensity falls off with the square of distance, Charmander would be detected at about 1.3 ft (0.4 m) when calm and 2.3 ft (0.7 m) when enraged. A detector that looks for flicker might also dismiss a small, steady flame. A Charmander 6.6 ft (2 m) below the ceiling would very probably go unnoticed.

A silent detector is no guarantee of safety. A small flame can ignite bedding, and the alarm may sound only after the fire has grown. Such devices warn of a fire already under way; they are no substitute for keeping an eye on Charmander.

<a name="c65"></a>

### 6.5 Safe distance

<b>Radiant heat.</b> Taking 30% of the output as radiation and applying q = 0.3Q / 4πr², the flux reaches about 10 kW/m², the threshold for easily ignited items [16], only within about 0.5 in (1.2 cm), even in rage. Intensity falls with the square of distance: with about 6 W radiated at rest, the flux at 1.6 ft (0.5 m) is about 2 W/m², trivial beside sunlight at about 1,000 W/m². Distant objects will not catch fire from radiation alone. The risks are direct contact and the hot gas rising straight up from the flame, so clearance above matters more than clearance to the side.

<b>Thermal plume.</b> We use the centerline approximation ΔT = 25 Q<sub>c</sub><sup>2/3</sup> (z − z<sub>0</sub>)<sup>-5/3</sup> [8], with Q<sub>c</sub> = 0.7Q in kW and virtual origin z<sub>0</sub> = −1.02D + 0.083Q<sup>2/5</sup>. The temperature rise is about 360 °F some 1.2 in (3 cm) above the tail tip when calm and 1.6 in (4 cm) when enraged. Again, the formula comes from far larger fires and indicates only the order of magnitude.

<b>Recommended clearance.</b> Charmander moves about, swings its tail and flares when angry. Rather than rely on the calculated distances, we recommend the familiar candle rule of at least 12 inches (30 cm) [22] from curtains, bedding and paper, with more room overhead. It is best not to let Charmander sleep on a bed.

Around the home we recommend the following. Keep paper, fabric and dried plants out of the tail's reach. Give Charmander a sleeping spot on a noncombustible floor or base. Keep it away from flammable liquids and aerosols, whose vapors can carry a flame well beyond 12 inches. Have a means of extinguishing a fire close by, but never turn it on Charmander's tail.

<a name="c7"></a>

## 7. Analysis of Battle Statistics and Abilities

Stats and move values are chosen to balance a game. The biological readings offered here interpret those choices through our model; the numbers are not evidence for it.

<a name="c71"></a>

### 7.1 Base stats

Table 11 shows Charmander's base stats.

<b>Table 11. Charmander's base stats [18]</b>

| HP | Attack | Defense | Sp. Atk | Sp. Def | Speed | Total |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 39 | 52 | 43 | 60 | 50 | 65 | 309 |

The six stats average 51.5. Speed (65, about 1.26 times the mean) and Special Attack (60, about 1.17 times) are the highest, while HP (39, about 0.76 times) and Defense (43) are the lowest. Special Attack and Special Defense together (110) outweigh Attack and Defense (95), favoring special abilities over brute strength and toughness.

Since most Fire moves are special moves, one can picture a body that invests in a flame-producing organ and nimbleness rather than in heavy armor. A flame that costs more than basal metabolism points the same way. If low HP means little reserve against injury and fatigue, then dodging danger and rain quickly is how Charmander guards a flame it cannot relight. We have no grounds, however, for saying that the cost of the flame is why its HP and Defense are low.

<a name="c72"></a>

### 7.2 Blaze

Blaze multiplies the power of Fire-type moves by 1.5 when HP drops below a third of its maximum [18]. This appears to clash with the Pokédex, which has the tail flame fading in a weak animal. We reconcile the two as follows.

The <b>sustaining flame</b> on the tail and the <b>attack flame</b> from the mouth draw on the same fuel but are controlled independently. In a crisis, an acute sympathetic response gives the attack flame first claim on what fuel remains. The tail flame shrinks while the momentary burst grows. No fuel is created; it is simply redirected.

<b>Two different conditions.</b> The weak animal of the Pokédex is in poor health, with its whole fuel system run down. Blaze is triggered when battle damage pushes HP below a third. A freshly injured Charmander may still have its reserves and circulation intact. If fuel can be mobilized after acute injury but is lacking in chronic decline, the two descriptions do not conflict.

<b>Fuel requirement.</b> Suppose the sphincter pinches off the supply to the tail and diverts more to a spraying gland in the mouth. One attack using 0.035 oz (1 g) of fat (37.7 kJ) consumes what would keep a calm tail flame going for about 31 minutes, a small draw on a 1.9 lb (850 g) reserve. Burned in one second, however, it releases about 38 kW, some 1,900 times the tail's 20 W. The attack is brief but on a wholly different scale. Trimming the tail's share cannot supply it; fuel stored in the glands must be drawn down, so we would expect the tail flame to stay small for a while after Blaze.

<b>Interpretation of the 1.5× multiplier.</b> The multiplier belongs to the damage formula and implies neither 1.5 times the fuel nor 1.5 times the temperature. A temperature 1.5 times higher would in fact exceed the adiabatic limit, so the extra power is better read as more fuel or a tighter jet.

<a name="c73"></a>

### 7.3 Solar Power

The hidden ability Solar Power boosts Special Attack by half in harsh sunlight at a cost of 1/8 of maximum HP per turn [18]. Without healing, all HP would be gone in eight turns.

A rough estimate shows how much sunshine Charmander absorbs. With an irradiance of 1,000 W/m², 1.1 sq ft (0.1 m²) of exposed surface and an absorptivity of 0.7, the gain is about 70 W, more than basal metabolism (about 17 W) and the calm flame (20 W) combined. We propose that this heat speeds the vaporization and delivery of fuel, strengthening the flame while also causing overheating, water loss and wasteful fuel use. The in-game cost of 1/8 HP cannot be converted into time or energy.

<b>Heat load.</b> If none of those 70 W escaped, an 18.7 lb (8.5 kg) body with a specific heat of 3.5 kJ/kg·K would warm by about 8 K in an hour. Convection, radiation and evaporation do carry heat away, but the figure shows that strong sun is no small burden for a small animal. Taken with its liking for heat, this suggests that Charmander is adapted to a warm body, within limits.

<b>Benefits and costs.</b> A warmer body breaks down fat faster and moves and vaporizes fuel more readily, so more can be sprayed; this is the gain in Special Attack. If the higher supply persists, reserves drain quickly and cooling the overheated body uses water and energy; this is the loss of HP. On our reading, Solar Power is not a kind of photosynthesis that harvests new energy. It is sunlight prompting the body to spend its own fuel faster. At about 70 W, sunlight is far too weak, compared with the attack flame we assumed, to power that flame directly.

<a name="c74"></a>

### 7.4 Fire moves

Ember (power 40) is the first Fire move Charmander learns, at level 4 [18]. It can run on the same fat-derived fuel as the tail flame, but it needs its own explanation for ignition, since we assumed the tail's igniting agent is spent at hatching. We therefore posit glands in the mouth, one spraying fuel and another steadily producing small amounts of igniting agent. The tail has no such ignition gland, so it still cannot be relit. Having to add one more assumption is, admittedly, a weakness.

The two flames have different jobs. The tail flame must be small and long-lived; Ember must be large, short and aimed. Throwing fuel any distance calls for chest and neck muscles that build pressure and force it through a narrow opening. Broken into fine droplets, the fuel exposes a large surface to air, burns in an instant and travels as a compact burst of fire, on the principle of spray combustion.

One may ask why, if Charmander can keep making igniting agent, its tail cannot. Perhaps tissue that stores the agent cannot survive the heat of the tail tip. Alternatively, hard structures in the mouth might strike sparks, though nothing in the Pokédex suggests it. Each is a further assumption, and there is too little to choose between them.

Table 12 shows move power generally rising with level. Fire Spin is the exception, being designed for lasting effect. Power climbs steadily from 40 at level 4 to 65 at level 17 and 90 at level 24, which we read as the spraying gland gaining pressure and capacity while heat-resistant tissue around the mouth develops alongside it. Inferno, learned at level 36, has a power of 100 but an accuracy of only 50: great output that is hard to aim. Flare Blitz, at level 40, is the strongest at 120 and injures its user with recoil. Handling enough heat to burn oneself suggests that the protection we assumed for the tail does not extend fully to the rest of the body. Fire Fang and Flare Blitz, both physical moves, concentrate heat in part or all of the body instead of projecting it, and so call for control distinct from that of the spraying organs.

<b>Table 12. Charmander's Fire moves by level (Generation 9) [18]</b>

| Level | Move | Category | Power | Accuracy | Interpretation (hypothesis) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 4 | Ember | Special | 40 | 100 | Short spray of little fuel |
| 17 | Fire Fang | Physical | 65 | 95 | Heat focused around the jaw |
| 24 | Flamethrower | Special | 90 | 100 | Mature sustained spraying |
| 32 | Fire Spin | Special | 35 | 85 | Spray control to trap a foe |
| 36 | Inferno | Special | 100 | 50 | High output, poor control |
| 40 | Flare Blitz | Physical | 120 | 100 | Body wreathed in fire; recoil |

<a name="c8"></a>

## 8. Discussion

<a name="c81"></a>

### 8.1 Consistency with the Pokédex

All our temperature estimates are far above 212 °F, consistent with steam rising in the rain. Each type of entry has a corresponding explanation: ignition at hatching for the flame's presence from birth, a shared fuel system and no relighting for survival, flow control and tail motion for emotion, and heat balance for water. These are not equally strong. The account of rain and steam rests on ordinary physics, whereas the flame gland and igniting agent were invented to meet the Pokédex's conditions. To build assumptions around the conditions and then report agreement risks circular reasoning. The model's worth depends on whether its further predictions can be tested.

Table 13 lists those predictions. If the works consistently showed the opposite, the corresponding assumption would have to be revised.

<b>Table 13. Predictions of the model and how to check them</b>

| Prediction | How to check | Assumption to revise if wrong |
|:---:|:---:|:---:|
| The flame is taller and brighter when angry than when calm | Compare scenes by state | Flow control; enraged η |
| The flame shrinks first when hungry or tired | Scenes of hunger or fatigue | Fat fuel; transport by vessels |
| The tail flame shrinks briefly after a strong fire attack | Compare before and after attacks | Fuel allocation |
| The flame is slightly smaller during sleep | Compare sleeping scenes | Neural control of the sphincter |

<a name="c82"></a>

### 8.2 Sensitivity

Shifting η by ±0.05 changes temperature by about ±98 K (±176 °F). Varying T_ad from 2,200 to 2,300 K puts the calm flame between about 2,200 and 2,310 °F. The temperatures are best read as ranges of roughly ±100 K (±180 °F), not as values precise to the last digit.

Figure 5 illustrates this. Temperature rises linearly with η, and the choice of upper limit matters less than the choice of η.

<p align="center"><img src="figures/fig5.en.svg" alt="Lines of estimated flame temperature against efficiency η for three limit temperatures, with the positions of the four states" width="600"><br>Figure 5. Sensitivity of estimated temperature to efficiency η and limit temperature</p>

The other assumptions act in different ways. Doubling Q doubles fuel, oxygen and carbon dioxide but leaves temperature unchanged. Doubling D lowers the flicker frequency to about 0.71 of its value and the rainfall limit to a quarter. η shifts temperature directly. Cutting body fat from 10% to 5% halves survival time without food. Our temperature findings therefore hinge on the case for η, and our survival estimates on Q and body fat.

<a name="c83"></a>

### 8.3 Alternative hypotheses

Three alternatives deserve mention. First, the tail tip might not burn at all but glow from hot tissue. This handles water about as well but struggles with a flame that wavers and flares. Second, Charmander might burn substances it eats, in which case the flame should vary with diet, something the Pokédex never mentions. Third, the fuel might be digestive gas [21]. Gas lights easily but takes up much room and needs a passage to the tail. Our model has the advantage of using existing blood vessels and an energy-dense lipid fuel. Still, current information rules out none of these.

<a name="c84"></a>

### 8.4 Limitations

The most basic limitation is that the subject does not exist, so nothing can be measured. Pokédex text is game writing, not scientific observation, and the gland's structure, heat release rate, flame diameter and η are all assumed.

The calculations have limits of their own. The fire engineering approximations were developed for much larger fires and give only orders of magnitude for flames an inch or two across. The blackbody assumption ignores real emissivity, so the radiation figures in Table 7 are good only for comparison.

<a name="c85"></a>

### 8.5 Strength of support

Table 14 sorts our claims by the kind of support behind them; the ratings are our own judgment. The assumptions about ignition are the weakest and should be the first to be revisited.

<b>Table 14. Strength of support by claim</b>

| Content | Nature of support | Level |
|:---:|:---:|:---:|
| The flame, emotional response, rain and steam | Pokédex text | Given fact |
| Diffusion flame, heat balance, Wien's law | General physics | High |
| Fuel and oxygen demand | Physics + assumed heat release | Medium |
| Temperature by state | Simple model + assumed η | Below medium |
| Fat fuel; transport by vessels | Analogy from physiology | Low |
| Flame gland, sphincter, heat-resistant tissue | Structures made to fit functions | Low |
| Hatching igniting agent, mouth ignition gland | No real counterpart | Very low |
| Reading of Blaze and Solar Power | Interpretation of game data | Very low |

<a name="c9"></a>

## 9. Conclusion

We summarize the answers in the order of the research questions.

<b>Ignition and maintenance.</b> The flame can be explained as a diffusion flame, lit at hatching when substances kept apart in a flame gland at the tail tip mix, and fed thereafter by fuel from body fat.

<b>Survival.</b> Losing the flame is fatal chiefly because fuel circulation is disrupted and relighting is impossible; its part in heat regulation appears minor.

<b>Emotion.</b> Emotions shape the flame by altering fuel supply through the autonomic nerves and tail movement through behavior.

<b>Temperature.</b> We estimate about 1,490 °F when weakened, 2,120 °F when joyful, 2,260 °F when calm and 2,890 °F when enraged, in keeping with steam rising in the rain.

<b>Battle data.</b> The stats and moves suggest a body that invests in its flame. Blaze can be explained as a reallocation of fuel, and Solar Power as the benefit and price of a heat load.

A calm flame seems unable to set off a ceiling heat detector, yet it should be kept at least 12 inches (30 cm) from anything that can burn, and Charmander needs at least about 810 kcal a day. We have defined its flame as a diffusion flame fed by body fuel and governed by nerves, and we have also identified which assumptions, notably the igniting agent and the ignition gland in the mouth, rest on thin support.

Future work could take three directions. One is to collect scenes from the anime, classify flame height, wavering and color by state, and compare them with our predictions. Another is to spray measured amounts of water on candles or small burners, find the conditions under which small diffusion flames go out, and gauge the error in the heat balance; any work with fire should be done on noncombustible surfaces with extinguishing equipment at hand. A third is to model fuels other than fat and compare oxygen demand, temperature and storage volume.

<a name="ref"></a>

## References

[1] Alpert, R. L. (1972). Calculation of response time of ceiling-mounted fire detectors. Fire Technology, 8(3), 181-195.

[2] Aneshansley, D. J., Eisner, T., Widom, J. M., &amp; Widom, B. (1969). Biochemistry at 100°C: Explosive secretory discharge of bombardier beetles (Brachinus). Science, 165(3888), 61-63.

[3] Cetegen, B. M., &amp; Ahmed, T. A. (1993). Experiments on the periodic instability of buoyant plumes and pool fires. Combustion and Flame, 93(1-2), 157-184.

[4] Emerson. (2025). Rosemount 975 flame detectors: Product data sheet. https://emerson.com/documents/automation/product-data-sheet-rosemount-975hr-en-7593238.pdf

[5] Faraday, M. (1861). The Chemical History of a Candle. Griffin, Bohn, and Company.

[6] Gergely, A., Sándor, B., Paizs, C., Tötös, R., &amp; Néda, Z. (2020). Flickering candle flames and their collective behavior. Scientific Reports, 10, 21305.

[7] Glassman, I., Yetter, R. A., &amp; Glumac, N. G. (2014). Combustion (5th ed.). Academic Press.

[8] Heskestad, G. (1984). Engineering relations for fire plumes. Fire Safety Journal, 7(1), 25-32.

[9] Huggett, C. (1980). Estimation of rate of heat release by means of oxygen consumption measurements. Fire and Materials, 4(2), 61-65.

[10] Incropera, F. P., DeWitt, D. P., Bergman, T. L., &amp; Lavine, A. S. (2007). Fundamentals of Heat and Mass Transfer (6th ed.). John Wiley &amp; Sons.

[11] Itoh, T., Kawabe, M., Nagase, T., Koike, T., Miyoshi, M., &amp; Miyahara, K. (2018). Measurements of body surface area and volume in laboratory rabbits (New Zealand White rabbits) using a computed tomography scanner. Experimental Animals, 67(4), 527-534.

[12] Kleiber, M. (1932). Body size and metabolism. Hilgardia, 6(11), 315-353.

[13] Kleiber, M. (1961). The Fire of Life: An Introduction to Animal Energetics. John Wiley &amp; Sons.

[14] Nakamura, K. (2011). Central circuitries for body temperature regulation and fever. Am. J. Physiol. Regul. Integr. Comp. Physiol., 301(5), R1207-R1228.

[15] Naser125. (n.d.). Physics of pokemon [presentation slides]. SlideShare. https://www.slideshare.net/slideshow/physics-of-pokemon/13146135

[16] National Institute of Standards and Technology. (1990). Fire risk assessment method: Description of methodology (NISTIR 90-4242). https://nvlpubs.nist.gov/nistpubs/Legacy/IR/nistir90-4242.pdf

[17] Oka, T., Oka, K., &amp; Hori, T. (2001). Mechanisms and mediators of psychological stress-induced rise in core temperature. Psychosomatic Medicine, 63(3), 476-486.

[18] Pokémon Database. Charmander (Pokédex entries, base stats, moves); Blaze; Solar Power. https://pokemondb.net/pokedex/charmander, https://pokemondb.net/ability/blaze, https://pokemondb.net/ability/solar-power.

[19] Roper, F. G. (1977). The prediction of laminar jet diffusion flame sizes: Part I. Theoretical model. Combustion and Flame, 29, 219-226.

[20] scientificpokedex. (n.d.). Charmander's tail flame [blog post]. Tumblr. https://www.tumblr.com/scientificpokedex/121285340342

[21] The Science of Pokemon. (2012). Charmander. https://scienceofpokemon.tumblr.com/post/30272493494/charmander

[22] U.S. Fire Administration. (2023). Candle fire safety. https://www.usfa.fema.gov/prevention/home-fires/prevent-fires/candle

[23] Walrod, R. (2025). #004: Charmander. Necessary Monsters. https://necessarymonsters.substack.com/p/004-charmander

[24] Wikipedia. (n.d.). Candle. https://en.wikipedia.org/wiki/Candle
