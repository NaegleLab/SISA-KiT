# Overview
This document covers the logistics of producing phosphoprotein using the synthetic toolkit. This assumes you have selected your substrate backbone and you have a selected kinase. See other areas for setting up to find these approaches.  

There are three main ways to use the SISA-KiT for producing phosphoproteins in recombinant E. Coli systems. These are referred to as:
1. Co-Expression (you co-induce kinase and substrate at the same time)
2. Serial Induction (you first produce substrate, allowing it to create enough folded protein, then come in with a second induction of kinase)
3. In Vitro Reactions (during the process of purification of the substrate, you incubate protein beads with kinase-containing lysate, using an in vitro approach).

## Tips and Tricks
Co-expression has almost always been shown to be superior for phosphoprotein yield and is especially useful for multisite phosphorylation. However, in those cases where phosphorylation of a folded protein might result in misfolding and increased protein insolubility, then serial induction can help overcome that. Finally, in vitro reactions are low efficiency (compared to co- and serial-induction), but the toolkit is still significantly cheaper and easier than requiring a recombinant kinase. In this case, we are able to induce kinase in a single E. Coli (typically a 10Beta background), lyse it in a magnesium- and ATP-rich buffer and then incubate the lysate with substrate-bound beads (no kinase purification is required). Following incubation, washes and elution continue for the substrate.

# Co-expression
Follow the base innoculation protocol and at induction time that is typical of the vector backbone, then add both IPTG and L-arabinose during the induction phase. Typically we use 0.5mM IPTG and 0.5% L-arabinose. Induction times are best for 4 hours at 37C or overnight at 18C. 

# Serial Induction
Follow the base innoculation protocol. Add IPTG and induce overnight at 18C. The next morning, pellet and remove the growth media, resuspend in fresh LB and antiboditics, then add L-arabinose (0.5%) and place at 37C for one hour before proceeding with pelleting, lysis, and purification. 

# In vitro kinase Reactions
Follow the process of purifying your substrate. After initial binding and washes, resuspend the beads in kinase lysate and then supplement the reaction with ATP (for a final concentration of 0.5mM ATP). Run the reaction for 1 hour at 30C. Then, either refresh the reaction by pelleting and resuspending again in ATP-supplemented kinase lysate and reacting for another hour, or immediately proceed with washing and elutions as normal. We found either increasing the concentration of kinase lysate (by moving to a 20:1 pellet:lysis volume) or repeating the kinase reaction with fresh lysate performed best at improving yield. *Good Mixing* during reaction is extremely important for reaction yields.

### Producing kinase lysate (from E. coli):
1. Transform just the kinase vector into a 10Beta lineage (such as TOP10 competent cells), using kanamycin selection
2. Select, innoculate, and grow to induction phase, then supplement with L-arabinose (typically 0.5%) for 4 hours at 37C or overnight at 18C.
3. Pellet and lyse the kinase E. coli using your standard procedure (bead beating, sonication, etc.) and using a buffer that is compatible with kinase reactions (we use 50mM Tris-HCl, 10mM MgCl2, 0.1mM EDTA, 2mM DTT, 0.01% Brij 23 at pH 7.5), supplemented with protease and phosphatase inhibitors.
4. Clear the lysis (removing cell body fragments by centrifugation).
5. Store cleared lysates at -80C. Be sure to monitor kinase activity and consider limiting storage time or altering lysate buffer for improved long-term storage. We typically use kinase lysates within a month of producing cleared lysate.
   
*Note:* Where we typically use 10mL of liquid culture that is pelleted and then lysed in 1mL of lysate buffer (10:1), we found increasing the overall concentration by pelleting 20mL of liquid culture and lysing in 1mL improves reactions. 

