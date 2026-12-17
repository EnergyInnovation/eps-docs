---
title: Contractor Training
---
Contractor education and training programs increase contractor awareness and knowledge of building policies, programs, and other energy-saving opportunities.  Constructing a building correctly at the start eliminates several places for efficiency and performance loss once it is occupied.

Contractor **education** helps contractors understand building requirements and options, while **training** teaches contractors how to implement these requirements and take advantage of available programs and opportunities.  Education and training programs can be offered online, by computer software, or through in-person courses.  While mostly voluntary, education and training programs can be made mandatory depending on the jurisdiction.

Establishment of contractor education and training programs acts as supportive policy for other policies-like building codes, labeling programs, and financial incentives.  Contractor education and training ensures and increases compliance with building codes or required labeling programs.  It also increases awareness of opportunities for participating in voluntary labeling or rebate programs.  Indirectly, education and training programs may also influence manufacturer behavior to increase efficiency of building components.  Programs that inform contractors of the best product options for improving energy performance can also support manufacturers that increase their products' energy performance, making them more desirable to contractors.

Contractor education and training programs should take a "whole buildings" approach-discussing buildings as a dynamic system, rather than a sum of its component parts-when teaching methods for improving building performance.  Concluding the program with a final examination and certification increases performance.  Finally, certificates ought to be renewed periodically to confirm that contractors have retained their knowledge and are informed of policy updates or new efficiency programs and opportunities.

## How the EPS Models It

Contractor education and training is an on-or-off policy. When it is on, newly sold components of the three non-data-center building types (urban residential, rural residential, and commercial) are more efficient by a percentage set for each building component in the input 'PPEIdtICEaT Potential Percentage Eff Improvement due to Improved Contractor Edu and Training'. For data centers the improvement is zero. In the U.S. input data, only the envelope component has a nonzero value (3.7%), because the policy covers air sealing, framing, and insulation. The source is a 2006 ACEEE conference paper by Bensch, Pigg, and Anderson (http://aceee.org/files/proceedings/2006/data/papers/SS06_Panel6_Paper03.pdf). An envelope improvement lowers the heating and cooling energy of new components (see [Buildings Sector (main)](buildings-sector-main#contractor-ed)).

The policy has no program cost of its own in the model. Its efficiency gain does raise spending on new building components, in the same way as an efficiency standard, through the elasticity of component price with respect to energy use (see [Buildings Sector (cash flow)](buildings-sector-cash)).

<!-- TODO: verify: no separate program cost found for this Boolean; the source citation is from the About tab of bldgs/PPEIdtICEaT (read from file) and the paper was not opened; the 3.7% rests on one 2006 study (P1 Q-sweep) -->

---
*This page was last updated in version 5.0.0.*
