---
title: "What does CODEX-b do?"
summary: |
  Discover the design behind CODEX-b and its purpose.

  <div style="margin-top: 12px;">
    <a href="/about/what-does-codex-b-do/">
     <span style="color:#3b82f6;"> Read More →</span>
    </a>
  </div>
# tags:
#   - Full-Stack
#   - Next.js
#   - Real-Time
#   - Productivity
# tech_stack:
#   - Next.js
#   - TypeScript
#   - Prisma
#   - PostgreSQL
#   - WebSockets
#   - Tailwind CSS
# links:
#   - type: github
#     url: https://github.com/alexjohnson/taskflow
#     label: Code
#   - type: live
#     url: https://taskflow-demo.example.com
#     label: Demo
# featured: true
# status: "Live"
# role: "Solo Developer"
# duration: "2 months"
# team_size: 1
# highlights:
#   - "Real-time collaboration with WebSockets"
#   - "2000+ active users"
  #- "Featured on Product Hunt"
---


### Overview

COmpact Detector for EXotics at LHCb (CODEX-b) is a proposed particle detector designed to detect displaced long-lived particles (LLP) produced in collisions at the Lagre Hadron Collider (LHC). Unlike other detectors at the LHC, it would in a shielded lateral position to the collision point to the LHCb, in a low-background envrionment making the detection of the unusual decays of LLPs compared to other particles. 

### Location

CODEX-b is planned to take advantage of the existing shielding and infrastructure at LHCb sitting near Interaction Point 8 (IP8), away from the direct path of the particle beam. The baseline volume extends from 26 to 26 m. The final position and geometry is still being optimized to accomodate the existing equipment and engineering limitations. 
 
### Dimensions

The CODEX-b detector would occupy a volume of 10m X 10m X 10m with approximately 800 Resisitve Panel Chamber (RPC) triplet panels. More optimized designs include less panels while retaining its ability to detect LLPs.

### Design 

CODEX-b uses Resistive Panel Chamber (RPC) as its primary tracking technology. It's design is derived from the muon-system upgrade for the ATLAS experiment at the LHC. Mutiple layers of detectors improve spatial and temporal precision by taking several measurement points.

In order to create an environment where a displaced muti-particle decay is not prevalent due to ordinary particles entering the detector volume from IP8, the region is equipped with a 3m radiation wall, lead shielding and an active veto system (concurrent detection and supression of ordinary particles before its creates a signal). 

CODEX-b is also designed to work together with LHCb enabling a candidate decay detected in CODEX-b to be compared with the information from the same proton-proton collision at LHCb to further study how the LLP may have been produced.

<figure style="margin: 2rem 0;">
  <img src="detector.png"
       alt="Detector"
       style="margin: 0 auto;">

  <figcaption style="font-size:0.8rem; color:#888; text-align:center; margin-top:4px;">
    CODEX-b baseline detector design. Source: Michael K. Wilkinson on behalf of the CODEX-b Collaboration, <i>CODEX-b(β): Status and Prospects</i>, SUSY 2026 
  </figcaption>
</figure>

<figure style="margin: 2rem 0;">
  <img src="shielding.png"
       alt="Shielding"
       style="margin: 0 auto;">

  <figcaption style="font-size:0.8rem; color:#888; text-align:center; margin-top:4px;">
    CODEX-b shielding and background-veto concept. Source: Michael K. Wilkinson on behalf of the CODEX-b Collaboration, <i>CODEX-b(β): Status and Prospects</i>, SUSY 2026. 
  </figcaption>
</figure>


### How does the dectector work?

If a long-lived particle is produced in a collision at LHCb travels away from the point of interaction and then decays inside the detector volume in CODEX-b, it may produce two or more charged Standard Model particles which each create detection signals as they pass the RPC panels. The trajectories of these charged particles can be reconstructed and traced back to one point (called 'displaced decay vertex'), which is what CODEX-b is designed to search for. It specifically studies two or more charged particle tracks inside the detector volume.

<figure style="margin: 2rem 0;">
  <img src="lhcb.png"
       alt="LHCb trigger"
       style="margin: 0 auto;">

  <figcaption style="font-size:0.8rem; color:#888; text-align:center; margin-top:4px;">
    Integration of CODEX-b with the LHCb trigger system. Source: CODEX-b Collaboration, arXiv:2203.07316; presented by Michael K. Wilkinson, SUSY 2026. 
  </figcaption>
</figure>




