# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Jiaxi Shi
**Date:** 16/12/2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [ ] **Track A – no programming:** the 5 initial exercises
- [x] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: _name of the exercise_

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A2: _name of the exercise_

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A3: _name of the exercise_

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A4: _name of the exercise_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._
![link to my code](https://github.com/oikawakaki/twinCourse/tree/main/EXERCISE/twin_twekkelerveld)

**Reflection**

- **What did you do?**\
   I built a neighbourhood-scale digital twin of Twekkelerveld using Python and QGIS. I integrated open spatial datasets from BAG, 3D BAG, CBS, AHN and OpenStreetMap to assess energy demand, rooftop PV potential, tree canopy coverage and accessibility. I combined these indicators into an opportunity score and visualised the results in 2D and 3D.
- **What did you struggle with, and how did you solve it?**\
  I encountered difficulties with building ID matching, API availability and QGIS visualisation. I corrected a Python function that processed building IDs, used the predefined fallback value when PVGIS was unavailable, and adjusted layer styles and coordinate transformations in QGIS.
- **How useful is it for your own digital twin? Will you use it in your final?**\
  This exercise is particularly useful for my digital twin focusing on heat resilience in Nijkerk. I will reuse the data acquisition workflow, building height extraction and tree canopy mapping in my final project. These provide a spatial baseline for assessing the thermal impacts of changes to trees, ground surfaces and roofing materials.

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._
![link to my code](https://github.com/oikawakaki/twinCourse/tree/main/EXERCISE/enschede-sensor-twin)

**Reflection**

- **What did you do?**\
  I developed a sensor-based digital twin for temperature monitoring in Enschede. I retrieved temperature observations and sensor metadata from the RIVM API, validated the data, and created a FastAPI backend. I also built a web interface to display the sensor location, recent observations, data freshness, and temperature threshold status. Automatic updates and data caching were implemented.
- **What did you struggle with, and how did you solve it?**\
  I initially struggled with understanding the differences between Conda and venv, as well as the interaction between the frontend, backend, and external API. I resolved these issues by examining the code step by step and tracing how sensor data were retrieved, processed, and displayed. I also corrected the Uvicorn startup command after examining the error message.
- **How useful is it for your own digital twin? Will you use it in your final?**\
  This exercise is particularly relevant to my digital twin for assessing heat resilience in Nijkerk. Sensor observations could provide meteorological inputs and support the validation of simulated air temperatures. I plan to reuse the API structure and interactive map to visualise and compare simulated LST and PET across different spatial intervention scenarios. The distinction between measured and simulated data will also be important for interpreting the results.
