# Cryogenic Thermal FEA & Structural CAD Modeling of JWST
An assembled 3D CAD recreation and technical drafting package of the **James Webb Space Telescope (JWST)** and the **Ariane 5** launch vehicle. Designed and modeled using **OnShape** to analyze structural alignment and model basic mechanical systems. See section at the end of the repository to see details regarding the FEA thermal simulation.
---
## Project Overview
The following repository contains full, open-source 3D CAD files (`.STEP`, `.STL`) and high-resolution 2D technical drawings (`.PDF`) for the JWST and Ariane 5 CAD models. More information is contained below.
---
### Key Features & Subsystems Modeled:
#### JAMES WEBB SPACE TELESCOPE
* **Primary Mirror Segment Assembly:** 18 hexagonal beryllium mirror segments.
* **5-Layer Sunshield & Spacecraft Bus:** Modeled using numerous constraints.
* **Solar Array & Mirror Backplate:** Rough models of solar panels and supports.
<img width="738" height="581" alt="Screenshot 2026-07-31 at 10 53 44 PM" src="https://github.com/user-attachments/assets/44da72f7-c4f3-49b2-83eb-01a3756f0753" />

* **Technical Drafting Suite:** Multi-sheet JWST orthographic drawings with numerous section views. Comes with an included exploded view and Bill of Materials (BOM).
<img width="897" height="695" alt="Screenshot 2026-07-31 at 10 55 43 PM" src="https://github.com/user-attachments/assets/df57c0e4-b9d2-46ae-944f-b4f72305106e" />

* **THERMAL EXAM CONDUCTED ON SIMSCALE:***

<img width="228" height="168" alt="Screenshot 2026-09-10 at 10 03 50 PM" src="https://github.com/user-attachments/assets/03fddef6-a7f6-45b0-9e34-22273fecb589" />
<img width="497" height="140" alt="Screenshot 2026-09-10 at 10 03 24 PM" src="https://github.com/user-attachments/assets/994a735f-db48-4397-a3ab-cc5ea0c917c5" />


---
#### ARIANE 5
* **Solid Rocket Booster:** Paired along with the Ariane 5 core stage.
* **Core Stage:** Basic representation of where the JWST deploys in Ariane 5.
<img width="323" height="642" alt="Screenshot 2026-07-31 at 10 56 05 PM" src="https://github.com/user-attachments/assets/c78b36a8-e8af-4fc3-941d-fbeb12031f6c" />

* **Technical Drafting Suite:** Multi-sheet Ariane 5 orthographic drawings with numerous section views. Comes with an included exploded view and (BOM).
<img width="897" height="692" alt="Screenshot 2026-07-31 at 10 56 18 PM" src="https://github.com/user-attachments/assets/3e868611-2582-4ccd-addf-af254c368edb" />

---
## Technical Details
* **CAD Software:** OnShape
* **File Formats Included:**
  * `.STEP` — Universal 3D format for CAD assemblies.
  * `.STL` — Optimized for 3D printing scale models.
  * `.PDF` — High-resolution technical engineering drawings.
* **Project Scope:** ~CAD testbed scoped 20 session hours over the span of 2 days, which was fully modeled, assembled, and constrained by Ark Patel. FEA thermal analysis manuscript scoped about 3-4 months of experimentation, writing, editing, revising, and formatting. Total time not final or calculated in any way; only rough estimates.
* **NOTE: Geometries and dimensions are reverse-engineered from official NASA/EVA photogrammetry. Discrepancies with the stated are acknowledged as data limitations at the time of creation. The stated is also applied regarding the accuracy of the thermal simulation.**

# Interactive 3D Model & File Downloads

You can interact with the full 3D assembly directly in your browser:

**[View Interactive OnShape Model](https://cad.onshape.com/documents/cda00721462a87bd848d7c4c/w/2d7d3d2bc6ce42780dfa5b8d/e/b7c1ff30dcd9e67f688fc97c)**

* **STEP File:** [Download JWST Assembly (.STEP)](https://github.com/ArkPatel0816/jwst-ariane5-sophomore-recreation/blob/main/James%20Web%20Telescope%20Recreation.step)
* **STEP File:** [Download Ariane 5 Assembly (.STEP)](https://github.com/ArkPatel0816/jwst-ariane5-sophomore-recreation/blob/main/Ariane%205%20Recreation.step)
* **STL Files:** [Download 3D Printable JWST Model (.STL)](https://github.com/ArkPatel0816/jwst-ariane5-sophomore-recreation/blob/main/James%20Web%20Telescope%20Recreation.stl)
* **STL Files:** [Download 3D Printable Ariane 5 Model (.STL)](https://github.com/ArkPatel0816/jwst-ariane5-sophomore-recreation/blob/main/Ariane%205%20Recreation.stl)
* **Technical Drawings:** [View Orthographic PDF Drawings](https://github.com/ArkPatel0816/jwst-ariane5-sophomore-recreation/blob/main/JWST%20Ariane%205%20Drawings.pdf)

> ***Note: Components listed are subject to, but not limited to, the details provided above.***

## Research Report: **FEA Thermal Analysis of Candidate Optical Mirror Substrate Materials**
* 13-page research manuscript utilizing the JWST as a functional testbed on a Finite Element Analysis (SimScale) to compare 4 candidate substrate materials: Diamond CVD, Titanium, Carbon Fiber Reinforced Polymer, and Beryllium, under uniform thermal loads.
  
 ---
* **Findings Summarized: [Excerpt]** Synthetic Diamond displayed the largest thermal gradient, an interesting phenomenon, while CFRP acted as a thermal bufferer with a notable thermal gradient. However, the high specific heat capacity of Beryllium (1825 J/(kg⋅K)) proved superior among the tested materials by providing foremost thermal buffering, which effectively limited temperature spikes. By validating Beryllium’s use in optical hardware such as the JWST, we confirmed that thermal diffusivity dictates transient thermal response and gradients. Thermal patterns associated with these findings are specific to this CAD model's geometry and translated mesh on SimScale; they do not prove, invent, or endorse anything related about the real JWST.

* **PDF File:** [Download the FEA Thermal Analysis of Candidate Optical Mirror Substrate Materials Manuscript (.PDF)](https://github.com/ArkPatel0816/jwst-ariane5-sophomore-recreation/blob/main/FEA%20Thermal%20Analysis%20of%20Candidate%20Optical%20Mirror%20Substrate%20Materials.pdf)
