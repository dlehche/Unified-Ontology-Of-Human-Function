# From Molecules and Cells to the Whole Person: Unified Semantics and Realization Relations of Multiscale Biological Functional Capacities

> Repository reading copy converted from the author-provided Word manuscript. For original formatting, equations and figures, use the [original Word file](MULTISCALE_BIOLOGICAL_CAPACITIES_EN.docx).

Lei Che

MoveTips Technology (Beijing) Co., Ltd., Beijing, China

Correspondence: dlehche@gmail.com

Conceptual and semantic methods · 4 December 2026

## Abstract

Biological knowledge describes activities at molecular, cellular, tissue and organ scales; integration also requires distinguishing the conditional potentials of their bearers, actual processes and their contributions to the whole person. Building on the Unified Ontology of Human Function (UOHF) and the preceding cross-scale mechanisms study, this conceptual and semantic methods study develops a capacity-registration and relation profile through targeted literature analysis, mechanistic reconstructions and constructed counterexamples. It distinguishes material bearers, capacity specifications, realization-process types, actual processes, physiological states, observations and estimates. The profile organizes 48 representative capacity entries, 17 biological domains and 10 typed relation families. Forty-three support-route groups index all 18 core and 104 specific person-level capacities, retaining C07 as a core-only entry and specifying demand, process and evidence boundaries. CFTR, calcium transport, tissue organization and cancer illustrate why local realization and host-level capacity are not interchangeable. An external crosswalk addresses 29 human Reactome top-level pathways; a resource register and selected gene, protein, molecular activity and cell-type identifiers document source scope, version metadata and outstanding item-level mappings. Realization, process contribution and conditional capacity support remain distinct. The profile supports evidence-qualified, revisable cross-scale reasoning without redefining disciplinary mechanisms or treating general knowledge as individual evidence. Results concern semantic organization and finite coverage checks, not an exhaustive molecular atlas, a completed ontology implementation or new biological or clinical efficacy data.

Keywords: human function; biological capacity; multiscale ontology; realization; semantic interoperability; whole-person computation

## 1 Introduction

The same human body can be described as a genome, molecular networks, cell populations, tissues, organs and a person living through time. Connecting these descriptions requires more than shared names. It requires preservation of the bearer and target of each claim. A protein having catalytic potential, a reaction having occurred, an organ being able to sustain an output and a person being able to meet a living demand are related statements with different meanings. A common semantics must explain how the connection is warranted and which conclusions the connection does not license.

The problem has substantial precedents. Physiome connects multiscale structure and physiology; GO and GO-CAM describe molecular activities, biological processes and causal organization among activities; functional abnormality ontologies and functional tissue units connect anatomical structures, functioning and tissue organization. These contributions establish the scientific foundation for the present extension, which concerns explicit capacity specifications, relation meanings and interface rules. \[1\] \[2\] \[3\] \[4\]

UOHF retains the definition of human function as the body’s capacity to be appropriately engaged to meet internal and external demands. Its 18 core and 104 specific capacities constitute a whole-person catalogue. The preceding paper, Human Function: A Unified Framework for Understanding Biological Mechanisms and Disease Across Scales, already distinguishes local capabilities, actual operation and disease relationships. This article inherits those conclusions. It neither redefines the root object nor converts the existing catalogue into a molecular or cellular classification. \[5\] \[6\] \[7\]

The narrower question is how to register conditional capacities of local biological bearers, describe their realization and connect them with whole-person capacities without changing the subject, scale or evidential force of a claim. Contributions comprise admission and identity rules, multidimensional classification and 48 examples, a 17-domain coverage matrix, a typed organization of 10 relation families, inference permissions and limits, and a minimum interface profile for resources and models. Domain and relation groupings review knowledge organization rather than forcing every entity into the capacity category. The existing conditional necessity argument for human-function relations is inherited; the new contribution specifies local capacities and their cross-scale connections. \[8\] Appendices B and C additionally supply a capacity-directed crosswalk and a resource intake ledger, separating specified connections from outstanding knowledge.

## 2 Scope and analytical method

This is a conceptual and semantic methods study. Literature selection addresses biological function, the capacity–process distinction, multiscale physiology, biomedical ontologies and mechanisms that discriminate among these constructs. Bibliographic and content checks were conducted through 4 December 2026. The evidence base includes original studies, relevant theoretical publications, resource documentation and supplied UOHF/HFWM manuscripts. The latter establish inherited definitions and architecture, not independent experimental confirmation. This is targeted narrative analysis rather than a systematic review or an exhaustive priority search.

The analysis first fixes the questions to be answered, then selects the minimum objects and relations needed to express them. Paired situations challenge the specification: equal protein abundance with different localization, equal zero flux with different underlying capability, equal component inventories with different tissue organization, and increased local proliferation with impaired host operation. A check here is an explicit examination of the permitted inference. It does not mean that an ontology reasoner, inter-rater experiment or clinical trial has been run.

Three kinds of output are separated. Inherited definitions and established biological mechanisms retain their sources. The semantic profile, relation constraints and illustrative entries proposed here are assessed through consistency and explanatory adequacy. Assertions that a particular individual satisfies a capacity specification require appropriate individual evidence. This separation prevents a logically coherent framework from being mistaken for diagnostic evidence, while also avoiding evaluation of the entire semantic architecture as though it were one disease-prediction model.

Coverage is reviewed along two intersecting dimensions: 17 domains provide explicit entry points for genetic, cellular and systemic knowledge, while 10 relation families expose the meanings required within and between domains. The domain list reflects the present questions, the existing examples and the process organization of external resources; it is not proposed as nature’s unique partition. Each row is reviewed for bearer, target, process and direction, applicability, example, inference boundary and candidate source, with corresponding explanations in the text. Schematic routes specify registration practice. Only cited biological content is treated as established knowledge; no individual mechanism chain or effect size is generated without individual data.

To avoid using a self-defined catalogue to establish its own completeness, the human (Homo sapiens) entries in the official Reactome TopLevelPathway directory inspected on 4 December 2026 constitute a finite external checklist of 29 top-level pathways. Each pathway identifier is assigned a relevant B01–B17 entry route, with ordinary processes, disease and xenobiotic disposition distinguished; additional illustrative specifications are identified in Tables A7 and A8. This is a top-level crosswalk, not an exhaustive mapping of all events, reactions, molecules or annotations or a measure of coverage of all biological knowledge. \[71\]

Whole-person-side coverage uses the published catalogue \[6\] and its accompanying code register \[83\] as the denominator. Each core is reviewed; the 104 specific codes and C07 core-only entry are deduplicated, and each is indexed in a concrete mechanistic route group, with target-specific demand judgments kept separate. The routes synthesize established process knowledge into proposed support relations; citations ground relevant mechanisms or constructs, not a claim that a single study validated the entire molecular-to-individual chain. Unknown intermediates and conditions remain explicit. Appendix B gives the routes and the coverage result.

## 3 Capacity objects and their identity

A local biological functional capacity is specified here as a realizable potential of a material bearer, grounded in its organization, to perform a specified activity or make a specified contribution under stated applicable conditions; the capacity is realized in the corresponding process. The bearer may be a molecule or molecular complex, organelle, cell, cell population, tissue, or explicitly delimited organ or system; it is not the database record about that entity. Possession does not require present realization and does not imply realizability in every environment. A capacity and its descriptive record are distinct: an erroneous estimate does not retrospectively change what the bearer could actually do.

This specification uses the distinction between realizable entities and processes without asserting a completed formal equivalence between UOHF and BFO. Biological function can also refer to evolved roles, contributions to system maintenance or activities. The present profile does not settle these philosophical alternatives by fiat. Imported terminology retains its source definition and type. In particular, a GO molecular-function term normally denotes a kind of activity; it is not automatically identical to a capacity instance of a particular cell or person at a particular time. \[9\] \[10\] \[11\]

Table 1. Objects that must remain distinguishable

| **Object**                        | **Question answered**               | **Example and boundary**                                                      |
|-----------------------------------|-------------------------------------|-------------------------------------------------------------------------------|
| Material bearer                   | Whose capacity?                     | A SERCA molecule; its name or sequence record is not the molecule.            |
| Capacity type and instance        | What can it do?                     | Calcium-transport capacity as a type versus a bearer-specific instance.       |
| Capacity specification            | How is it specified?                | A record of bearer, process type, conditions, evidence and criteria.          |
| Process type and instance         | What process, and which occurrence? | Transport as a type and an actual transport episode, not maximum potential.   |
| Biological state                  | What is currently the case?         | Conformation, phosphorylation or membrane potential; not the capacity itself. |
| Demand and adequacy criterion     | What must be supported?             | Transport required over an interval; demand does not generate capacity.       |
| Measurement and capacity estimate | What is known, and why?             | Observed ion flux and model-estimated potential are different objects.        |

Identity of a capacity type or specification requires at least a bearer class, a realization-process type and the conditions that distinguish the construct. Not every condition belongs in the type name. Differences in catalytic rate across a stated pH range may be contextual values of one capacity type, whereas a fundamental change in substrate specificity may require a different specification or subtype. The registration rule must state in advance which variables change identity and which change a value or available range. Otherwise the catalogue either proliferates with every experimental temperature or conflates substantively different potentials. A capacity instance is separately tied to a particular bearer and its relevant time-indexed condition; changing a measured value does not by itself create a new capacity type.

One bearer may have multiple capacities, and many bearers may instantiate one capacity type. A system-level capacity may also have more than one realization route. Work on biological degeneracy describes how different structures can yield similar outputs. Consequently, equal outcomes do not establish identical mechanisms, and loss of one nonunique pathway does not by itself establish loss of the system capacity. Whether an alternative actually remains available depends on conditions, time and mechanistic evidence. \[12\]

A stable capacity is not an immutable quantity. Stability concerns a construct that remains identifiable across appropriate contexts, not a value that survives fatigue, development or disease unchanged. Formation or modification of capacity and realization of capacity require different records, although they can overlap in time. Realization may consume resources, alter organization or initiate adaptation, thereby changing subsequent capacity. The profile therefore does not classify all fast processes as engagement and all slow processes as capacity formation.

## 4 Scale, DNA and multidimensional classification

DNA, genes and molecules are not three consecutive scales. DNA is molecular material. Gene can refer to a genomic region, a sequence type or a database-defined genetic entity, and these uses require disambiguation. A DNA region’s conditional potential to serve as a transcription template is different from RNA polymerase’s catalytic capacity; an information object describing the sequence does not physically catalyze transcription. Functional noncoding RNAs also preclude registering every gene as a capacity to produce protein. \[13\] \[11\]

A sequence variant or variant allele must be distinguished from the record asserting that a sample carries it; the record represents the difference rather than constituting it. Effects on expression, protein processing, localization, activity and system consequences are additional relations. They may be strongly supported or unresolved. The variant label alone cannot automatically complete a realization chain. This preserves the importance of genetic evidence while allowing regulatory, cellular and tissue conditions to alter the expression and consequences associated with a sequence. \[13\] \[14\]

The catalogue uses six distinct axes: bearer and organizational scope; activity or contribution class; target and direction; applicable conditions; duration, recovery and change timescale; and evidence with uncertainty. Organizational level answers whose capacity is being considered, not by itself what the capacity does. Transport occurs at molecular, cellular, tissue and organ levels, but its substrate, route, direction and adequacy criteria differ. Repair, regulation and defense likewise span levels. \[4\] \[1\]

An entry is admitted when it identifies a material bearer, specifies a distinguishable realization process or mode of participation, states applicability and neighboring boundaries, and identifies an evidential route to its potential. A structural name, measurement, symptom, task or undifferentiated statement that overall function is good does not independently constitute a capacity entry. An insufficiently characterized potential can be registered as a defined candidate, but its status must remain distinct from an evidenced entry.

Appendix A provides 48 representative entries spanning DNA and RNA, proteins and complexes, organelles, cells, tissues, organs and systems, and the whole person. They demonstrate registration practice rather than establish a newly frozen UOHF master catalogue. A01–A48 are article-local locators, not registered ontology identifiers. Several entries encompass distinct subtypes that must be refined for a particular question. Catalogue length is not treated as evidence of exhaustive coverage.

Vertical coverage is complemented by review across biological domains and relation families. Table A5 provides examples of genetic-information maintenance, RNA processing and regulation, protein degradation, cell-cycle control and intrinsic apoptosis. Table A6 uses B01–B17 to locate 17 biological domains and states their bearers, mechanism directions, conditions and inference boundaries. These are article-local locators with overlapping scopes, not new ontology identifiers or mutually exclusive capacity classes. The following connected mechanism groups explain their entry points; Table 3 then specifies 10 families of cross-domain relations. DNA repair and tissue repair still require different bearers, targets and criteria despite sharing the word repair. \[15\]

### 4.1 Genetic information, expression and molecular realization

The DNA and genome domain includes sequence-bearing material and template participation, together with replication, damage recognition and repair, recombination and chromosome segregation; nuclear and mitochondrial genomes require explicit identification. For a DNA region, template participation differs from the catalytic capacity of the relevant enzyme complex and from the sequence-maintenance capacity of the replication system. Gene regulation additionally involves cis-regulatory regions, transcription factors, chromatin organization and the applicable cellular setting. Accessibility, binding, altered expression and downstream consequences are different evidence targets. Candidate regulatory elements and biosample context in ENCODE can guide integration, but a candidate-enhancer annotation alone does not establish necessity for a particular person’s organ capacity. \[13\] \[16\] \[17\] \[18\] \[19\]

RNA and protein domains connect expression, processing and molecular realization through distinguishable steps. Transcripts may undergo splicing, other processing, localization and degradation; mRNA, rRNA, tRNA and regulatory noncoding RNAs participate in different processes. Translation, folding, covalent modification, complex assembly, localization and degradation further determine the protein forms available for activity. Prediction of a product from a sequence, transcript detection, protein detection and measured binding or catalysis therefore produce separate records. A constructed route from regulatory-region change through altered transcription and product amount or form to altered activity requires cell, time, target and evidence at each step. Encoding is not thereby promoted to a sufficient cause of a system-level outcome. UniProt protein records and evidence annotations support identity and provenance interfaces rather than supplying ready-made measurements of a particular individual’s present capacity. \[13\] \[20\] \[21\] \[22\] \[23\]

### 4.2 Material, compartments, energy and mechanical conditions

The small-molecule and ion domain accommodates water, inorganic ions, gases, carbohydrates and other metabolites, lipids, amino acids, nucleotides and required cofactors without adding a capacity for every substance name. A chemical entity may participate as substrate, product, ligand, solvent or part of the conditions; concentration, redox state, pH and osmotic conditions are quantities or states. ChEBI’s distinctions between chemical entities and roles can be reused. Enzymes and organized metabolic systems may bear capacities for synthesis, degradation, transformation or clearance, while actual flux depends on substrates, compartments and regulation. Energetic coupling is expressed through reactions, gradients and quantities such as free energy, not by giving energy an autonomous agency. ATP content differs from ATP turnover, a metabolite pool differs from flux, and a static state differs from sustained energetic capability; none supports an unconditional one-to-one inference to the others. \[24\] \[25\] \[26\] \[27\]

Membranes and organelles give these processes location and direction. Lipid membranes, channels, carriers and pumps are connected separately with barrier qualities, selective passage, coupled transport and gradients; direction is referenced to named compartments. Activities of the endoplasmic reticulum, Golgi apparatus, mitochondria, lysosomes, peroxisomes and associated trafficking systems fit the same record structure. Organelle formation, maintenance and clearance are processes that change the bearer’s organization. Autophagy illustrates why a structural observation cannot substitute for a complete sequence: cargo sequestration, delivery and degradation are distinguishable steps, and observing a vesicle alone does not establish completed clearance. A route may span organelles while retaining the distinctions between spatial contact, material transfer and regulation of subsequent activity. \[24\] \[25\] \[28\] \[29\]

Mechanics and extracellular matrix extend explanation to organized physical relations. Cytoskeleton, molecular motors, cell junctions, collagen and elastic fibers can participate in force generation, transmission, deformation and tissue responses under load. Elastic modulus, geometry, viscoelasticity and hydration are initially represented as physical qualities or conditions; a conditional capacity specification is added only when its bearer, response process and criterion are defined. Matrix deposition, crosslinking or degradation can change the subsequent cellular environment, and cell–matrix interactions can also connect with signaling. More matrix or greater stiffness therefore does not directly establish greater system capacity. Mechanical constraints, material qualities and active regulation all have explicit places without being reduced to a single capacity category. \[30\] \[31\] \[32\] \[33\]

### 4.3 Cell life cycles, cooperation and whole-person organization

Growth, division, quiescence, differentiation, senescence and death require time-indexed bearers and change records. Quiescence, senescence and death remain distinct, and apoptosis is one form of regulated cell death; loss of a cell can coexist with system renewal. The immune domain includes recognition, presentation, effector activity, clearance and regulation while preserving intercellular cooperation, target selection and host consequences. Increased immune activity may support defense or accompany tissue injury; an increase in a local effect is not automatically a whole-person benefit. Communication and cooperation are specified through sender, receiver, mediator or contact, time and corresponding processes. Membership in the same atlas cluster is insufficient to establish such a mechanism. \[34\] \[35\] \[36\] \[18\] \[37\] \[38\] \[39\]

Supply and removal illustrate the constructive value of these connections. In digestion and absorption, luminal and membrane-associated digestive processes generate absorbable molecules, and epithelial transport carries them across the intestinal boundary. Substrate conversion, membrane transport and tissue exchange can therefore be registered separately. \[40\] Subsequent distribution, metabolism and waste removal connect with A27–A29 through identified bearers and directions for blood flow, renal handling and urinary elimination. \[41\] This organization locates competing explanations such as intake with limited absorption, locally feasible metabolism with insufficient supply, or imbalance between production and clearance. Compensation and alternative routes are recorded as conditional system explanations: they may preserve an output while using other resources or changing subsequent availability, with their costs and duration explicitly specified. \[12\]

Tissue, organ and cross-system relations connect local processes with supply, transport, exchange, regulation and behavioral demands. Interactions among neural, endocrine and immune processes require specified mediators and organizational routes. Circadian relations additionally require phase, amplitude, synchronization conditions and temporal windows; a single time-point value does not represent an entire rhythmic capability. Reproduction and development encompass gamete formation, meiosis, fertilization, lineage formation and morphogenesis and cannot simply inherit an adult static catalogue. Stage and physiological setting determine applicability, bearer and target system. Maternal, embryonic or fetal bearers, commensal microorganisms and external resources retain distinct identities and boundaries when their exchanges and influences are represented. Drugs, exogenous chemicals and microbial products can enter as inputs, conditions or interaction participants; microbial genes and capacities still belong to their microbial bearers. The 17 domains can therefore use one semantic interface while preserving life-stage, species, organizational and evidential scope. \[1\] \[4\] \[42\] \[43\] \[44\]

The external directory exposes insufficient detail for hemostasis, neural and sensory transduction, cellular stress, and drug disposition. Hemostasis involves coordinated platelet adhesion/aggregation, coagulation and fibrinolysis; it can interact with immunity without being the same process. A clot may protect an injury site or have harmful consequences elsewhere. A45–A47 therefore distinguish these local potentials and connect them, under relevant internal demands, to whole-person C15-D04 (hemostasis and damage control capacity), without deriving that capacity from a single local event. \[81\] Neural and sensory specifications distinguish stimulus transduction, neuronal excitability, synaptic release and subsequent network processing (A14, A23, A43, A44); these support C06 without being experiences themselves. \[79\] \[80\] Cellular stress response (A42) retains perturbation, time and adaptation criteria. Drug ADME separates absorption, distribution, transformation, excretion and target effects; A48 illustrates only the transformation component. Neither domain reduces to cell survival or one enzyme readout. \[78\] \[82\]

## 5 Realization, contribution and regulation relations

Three connections are central: a capacity is realized in a process; a local process is part of or contributes to a larger process; and a qualified claim states that the local capacity supports a system capacity through those mechanisms and conditions. The third is an evidence-bearing cross-scale explanation, not another use of realization. A molecular capacity is not a process instance of a whole-person capacity, and support does not make the local capacity an is-a subtype of that whole-person capacity. \[9\] \[7\]

Table 2. Relation specification and inference boundaries

| **Relation**            | **Source → target**                                           | **Meaning and constraint**                                                                                                                |
|-------------------------|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| inheres_in              | Capacity instance → material bearer                           | Identifies the bearer; anatomical part_of does not propagate possession.                                                                  |
| realized_in             | Capacity instance → process instance                          | Concerns actual realization; types are linked separately.                                                                                 |
| realization_type        | Capacity specification → process type                         | Specifies admissible realizations without asserting occurrence.                                                                           |
| participates_in         | Material bearer → process instance                            | Participation does not establish successful completion.                                                                                   |
| part_of                 | Process instance → process instance                           | Mereological inclusion, not causal precedence or necessity.                                                                               |
| causally_contributes_to | Process instance → process instance, including a change event | Requires direction, conditions and evidence; neither sufficiency nor necessity is automatic.                                              |
| supports_realizability  | Qualified assertion: capacity → system capacity               | Records intervening processes, organization and applicability.                                                                            |
| changes_capacity_of     | Actual process instance → material bearer                     | Records before/after times, conditions and capacity change separately; a planned intervention or edited estimate is not an actual change. |
| supports_estimate       | Evidence record → capacity estimate                           | Epistemic relation; evidence is neither capacity nor its physical generator.                                                              |

Table 2 specifies proposed relation semantics; the labels are not asserted to be existing registered predicates in UOHF or Relation Ontology. Implementation should reuse an external relation when its meaning matches and explicitly define additional relations. Part-of, causal precedence, promotion and necessity must not collapse into associated-with. Statistical association remains an association even when displayed as an arrow in a mechanistic diagram; graphical connection does not upgrade its evidential status.

A cross-scale support assertion should be stored as a qualified record. At minimum it contains source and target identities and types, intervening processes, organizational relations among bearers, applicability, time window, supporting provenance and claim strength. Necessity must be relative to a specified system, demand range and permitted alternatives. Sufficiency must state the other conditions held fixed. The defensible initial relation is commonly contribution under conditions, not an unestablished necessity or sufficiency claim. Such support is not automatically transitive: A supporting B and B supporting C do not establish that A supports C with the same sign, necessity or sufficiency. A composed claim requires its own mechanism and scope assessment.

Cross-bearer connections also distinguish anatomical parthood, sample provenance and bearer identity. A sample derived from a person is not identical to that person and does not retain every in vivo condition. For a cell population or tissue, membership and organization are tied to the relevant time; retaining the same system name after member replacement does not establish an unchanged state. Records distinguish process time, observation window, the time to which a capacity estimate refers and information-revision time. Updating an evidence record does not mean that the body underwent the corresponding change at the update time.

Organizational conditions include spatial arrangement, connectivity, timing, supply and feedback. Possessing the same cell types does not guarantee the same epithelial barrier; cell junctions and directional arrangement are part of its explanation. Effects of system conditions on local activities can be represented through material supply, mechanical loading, electrical signals and boundary conditions, without invoking a higher-level force detached from mechanisms. Cross-scale organization therefore requires specified relations, not simply drawing every arrow in both directions. \[30\] \[45\]

<img src="assets/p1_en/media/image1.png" style="width:6.8in;height:4.32091in" />

Figure 1. Schematic instance-level relations for capacity realization and cross-scale contribution. Lower-case variables b, c, p_local, p_system and h denote a local material bearer, its capacity instance, a local process instance, an instance of a whole-person realization process and a whole-person capacity instance. The target system here is the whole person; other scales require their own corresponding relations. Arrow directions follow Table 2: a capacity inheres in its bearer and is realized in a process, while a local process may contribute to a system process under specified conditions. The diagram specifies expressible relations without asserting an observed chain in a particular individual, subclass inheritance or automatic composition of contributions. The person bearing h is omitted.

### 5.1 Ten relation families and their composition

Table 3 groups relations by explanatory purpose into genetic information, molecular action, regulation, material transformation and transport, structure, energetics, cooperation, realization, change and constraint. These are not ten new predicates and do not share one domain and range. A reaction may simultaneously involve catalysis, material transformation and energetic coupling; an organizational relation may constrain a flux while enabling realization. Implementation first identifies whether each endpoint is an entity, capacity, process, quantity or information record, then selects a specific relation. RO and GO relation documentation provide reusable organizational, participation and causal relations, but semantic correspondence requires individual review; similar labels do not establish equivalence. \[46\] \[47\]

Composition preserves intermediates and conditions. In a constructed route from ligand binding through changed receptor activity and cellular response to tissue output, participating entities, the process causing the activity change and the bearer of the output answer different questions. Binding does not automatically mean activation, and activation does not automatically suffice for the target output. Feedback requires time-indexed steps or a dynamic relation with an explicit update rule, not merely reciprocal arrows at one instant. Cooperation and competition involve multiple participants, shared resources or combination effects and often require qualified multiparty records; unconditional pairwise promotion loses that setting. Constraints delimit feasible states, and necessary conditions delimit realizability, but neither establishes that the process actually occurred.

Table 3. Typed explanatory uses of ten relation families; RF01–RF10 are article-local locators, not registered predicates

| **Relation family**                            | **Typed endpoints and direction**                                                                                                                                                        | **Mechanism and conditions**                                                                                                                                                                                     | **Candidate mapping and boundary**                                                                                                                                                                                                                              |
|------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RF01 Genetic information and transmission      | A DNA region or RNA molecule participates as template; transcription or translation produces a corresponding product; segregation relates parental and daughter entities.                | Record sequence/allele, template, replication or expression system, and generation. Encoding is distinguished from particular copying, transcription and translation events.                                     | Candidates: GO processes, Reactome inputs/outputs, ENCODE. Material entities, sequence types and records remain distinct; encoding alone does not establish product availability or system outcome.                                                             |
| RF02 Molecular action                          | Material entities participate in binding, catalysis or modification; a target entity bears the target role, and the process produces a stated change.                                    | Example: an enzyme complex catalyzes a specified substrate reaction. Record substrate, product, compartment, cofactors and direction.                                                                            | Candidates: GO molecular function, Reactome, UniProt. Binding, catalysis and modification remain different activities; detected binding alone does not establish activation.                                                                                    |
| RF03 Regulation                                | A regulatory process alters the frequency, rate, extent or likelihood of a target process; a regulator entity is linked through participation.                                           | Activation, inhibition, gating and feedback specify target, sign, context and delay; one factor may have different contextual effects.                                                                           | Candidates: GO/RO regulates and causal relations, GO-CAM. Regulation, upstream supply and statistical association remain distinct; a process relation does not directly assign a capacity value.                                                                |
| RF04 Material transformation and transport     | A process has material inputs/outputs or moves an entity from a source to a target compartment; transformation and translocation are distinguished.                                      | Membrane transport specifies sides, channel/carrier, substrate, electrochemical conditions and flux; chemical conversion additionally records stoichiometry.                                                     | Candidates: Reactome reactions/transport, ChEBI, GO. Direction is conditional; pools in different compartments and different chemical forms cannot be collapsed.                                                                                                |
| RF05 Structure and spatial organization        | Material entities have parthood, location, connectivity or contact relations; assembly processes form or alter those relations.                                                          | Examples: channel location in a membrane, epithelial polarity, junctions and matrix geometry. Specify organizational scope and relevant time.                                                                    | Candidates: RO/BFO, GO cellular component, Cell Ontology, Uberon. Composition, proximity and contact differ and do not alone establish causation or capacity.                                                                                                   |
| RF06 Energetic coupling                        | Coupling is represented between processes and among quantities such as fluxes and potential differences; energetic state remains a state/quantity.                                       | Example: coupling ATP hydrolysis to ion transport. Specify stoichiometry, compartments, gradients and thermodynamic conditions, with specialized equations where needed.                                         | Candidates: OPB/SemSim, Reactome, ChEBI. Conservation and feasibility constraints do not establish actual flux; ATP concentration and sustained energetic capability require separate assessment.                                                               |
| RF07 Cooperation, competition and substitution | Multiple bearers participate in interdependent processes; qualified multiparty assertions specify combination effects, resource competition and substitution between realization routes. | Example: epithelial cells and junctions jointly form a barrier. An alternative route may compensate for a restricted route under specified goals and conditions; record participants, costs and duration. \[12\] | Candidates: GO-CAM, Reactome, Cell Ontology. Coexpression suggests candidates; synergy requires a combination comparison and competition requires a resource or interaction basis. Substitution or compensation does not imply unconditional route equivalence. |
| RF08 Realization and cross-scale contribution  | A bearer has a capacity instance realized in a process instance; process parthood/contribution and capacity-support assertions are separately represented.                               | Example: A06 channel capacity is realized in ion passage, which may contribute to epithelial transport. Retain target system and conditions.                                                                     | Candidates: BFO realization, RO participation/process relations, the present support record. A local capacity is not an is-a subtype of whole-person capacity; support is not automatically transitive.                                                         |
| RF09 Formation, maintenance and change         | A process changes a bearer’s organization, with before/after states or capacities compared; lineage relations separately connect cellular ancestors and descendants.                     | Examples: differentiation, repair, adaptation, protein degradation, senescence or death. State time, identity continuity, changed target and criterion.                                                          | Candidates: GO processes, RO develops_from, Reactome. Bearer change, realization, capacity change and record revision differ; direction of change does not directly determine host benefit.                                                                     |
| RF10 Conditions and constraints                | A condition specification or model constraint limits applicability, process feasibility or quantitative dependencies; physical conditions differ from their information representation.  | Examples: oxygen, pH, osmolality, load, boundaries, developmental stage and demand. Necessity is relative to a defined system and allowed alternatives.                                                          | Candidates: OPB/SemSim, context fields and the present conditional specification. Constraint is not one causal predicate; satisfying conditions does not establish occurrence, and inapplicability is not absent capacity.                                      |

## 6 A minimum specification of conditional capacity

A reusable catalogue requires a capacity specification, K_spec: a record describing a capacity type and its assessment conditions, rather than the capacity itself. B identifies the applicable bearer class; P identifies admissible realization-process types; Γ is the applicability domain; T states duration and recovery requirements; Q specifies process-identification or adequacy criteria; L states limits and exclusions; and E_spec records evidential requirements and knowledge sources for the specification. An individual capacity assertion separately identifies the bearer and capacity instance, reference time, actual conditions and linked evidence, denoted E below. Revising a specification does not by itself create a new biological capacity type or change what the individual could do at that time.

The same capacity type may be described by different protocols or specifications at different resolutions. A definition-level record states what counts as the type; an individual assertion concerns whether a particular bearer possesses or realizes it at a specified time under specified conditions. Relation endpoints are marked as types, actual instances or descriptive records. Class-level knowledge cannot serve as a particular occurrence. New evidence may revise support and a new protocol may revise the specification version; a new type or subtype requires a corresponding change in the identity criterion.

$K_{spec}\  = \ \langle B,\ P,\ \Gamma,\ T,\ Q,\ L,\ E_{spec}\rangle$

Q has different meanings at different scales. For catalysis it may identify a substrate-to-product transformation under an assay protocol. For a whole-person capacity it additionally concerns demands, quality, cost and applicable boundaries. Successful execution of a local process is not synonymous with benefit to the person. T is equally important: sustaining an output for seconds, sustaining it for hours and recovering after repetition pose different requirements. A single peak value cannot stand for all duration and recovery characteristics.

A complete record distinguishes possession, availability under current conditions, realized intensity and sufficiency for demand. Missing substrate may produce zero current flux without loss of catalytic organization. Conversely, deprivation that changes structural integrity or sustained supply can impair capacity itself. The distinction depends on the stated time horizon and specification; it cannot be implemented by excluding every environmental factor from real capacity. The practical question is which conditional potential is being asserted and which change the evidence demonstrates.

Γ specifies which conditions may vary and which features of bearer organization are held fixed in the assertion. Changes that provide realization conditions are distinguished from interventions that establish or alter capacity. When repair, training or molecular reorganization changes the potential being assessed, the resulting assertion concerns the subsequent time and bearer state; it does not establish that the same potential existed beforehand. Whether an operation provides an opportunity or modifies the capacity basis depends on the specification and mechanistic evidence, not simply on how rapidly it occurs.

For a fixed capacity specification K_spec and version, a specialized model that permits calculation may represent an estimated domain of satisfiable demand profiles for a specified bearer, time and context. The domain can include load, duration, repetitions and recovery intervals. Requirements for probability of success, stability or repeatability belong in Q; an isolated lucky outcome does not establish reliable capacity. The predicted domain is an information object supported by a model and evidence, not an error-free biological fact or a universal capacity score. In this notation the set is the supported domain. Its complement includes unresolved or conflicting profiles as well as any refuted profiles; it must not be interpreted as the infeasible domain.

$\widehat{F}(b,\ t,\ \Gamma;\ M,\ E)\  = \ \{ d:\ {Status}_{M,E,Q}(d;\ b,\ t,\ \Gamma)\  = \ supported\}$

Here d ranges over the demand space declared by the specification. Status assesses that profile under model M, evidence E relevant to the individual and criterion Q, with values supported, refuted, unresolved or conflicting. F̂ contains only supported profiles. If Γ contains a range of conditions, Q also specifies whether the assessment concerns one fixed condition, at least one admissible condition, or the entire range; these claims are not interchangeable. Profiles outside the model or specification applicability are marked not applicable and excluded from comparison among these four statuses. Support and refutation concern the same fully qualified proposition, including bearer, time and conditions; results under different conditions do not automatically constitute a conflict. Updating a model or evidence can change this information set without a bodily change at that time.

This representation serves two purposes. First, supported demand domains can be compared only when bearer scope, quantity meaning, units, demands, temporal requirements, criteria and specification versions are comparable. Second, actual processes remain event records rather than being interchangeable with an estimated capacity domain. Stopping may reflect limited capacity, choice, environmental restriction or protection; missing support information does not establish that no demand is realizable. Where a boundary cannot be identified, it remains unknown. No rule infers an unconditional maximum capacity from finite observation.

Quantitative connection retains quantity kind, normalization basis, direction and aggregation rule. Single-channel current, tissue flux per unit area and total organ output occupy different aggregation levels; unit conversion alone does not establish a physiological mapping. Whether more bearers increase system output also depends on serial or parallel organization, shared resources and bottlenecks. Interfaces state these assumptions and separately represent cell distributions, population averages and an individual’s estimated capacity. SemSim composite annotations and OPB representations of physical quantities and dependencies provide relevant methodological foundations for retaining these meanings. \[48\] \[31\]

## 7 Permitted and prohibited cross-scale inferences

A relation graph supports reasoning, but a semantic link is not automatically a biological demonstration. Table 4 turns common substitutions into explicit rules. These concern assertion strength and object type rather than prescribing one experimental method for all sciences. They preserve established source conclusions while restricting unsupported increases in cross-scale claim strength.

Table 4. Inference constraints

| **Rule**                          | **Permitted interpretation**                                           | **Not automatically entailed**                                                 |
|-----------------------------------|------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| R1 Bearer matching                | Attribute measurements to the studied bearer.                          | The cell’s capacity is the person’s capacity.                                  |
| R2 Type knowledge                 | A bearer class can characteristically realize a process type.          | A particular individual is currently realizing it.                             |
| R3 Identified realization episode | Process evidence identifies realization under the observed conditions. | Maximum capacity or reliability across all conditions.                         |
| R4 Negative observation           | Target activity was not detected in the stated window.                 | Absent capacity before alternatives and measurement sensitivity are addressed. |
| R5 Structural measure             | Evidence about composition or abundance.                               | Abundance equals available capacity or flux.                                   |
| R6 Causal contribution            | A process contributes under specified conditions.                      | Necessary, sufficient or unique causation.                                     |
| R7 Path composition               | Connect compatible bearers, times and conditions.                      | Different studies constitute one observed personal trajectory.                 |
| R8 Effect sign                    | Assess local effects and host consequences separately.                 | Local gain necessarily benefits the person.                                    |
| R9 Intervention                   | Appropriate design supports an effect on measured endpoints.           | Unique molecular mediation or complete restoration.                            |
| R10 Context transfer              | Retain ex vivo, animal and in vivo human scope.                        | Unqualified transfer to another bearer or setting.                             |
| R11 Revision                      | Update estimates dependent on revised evidence.                        | Editing a record changes the historical biological state.                      |
| R12 Unknowns                      | Separate untested, inapplicable, conflicting and refuted.              | Missing records imply normal or absent capacity.                               |

For example, R7 prohibits presenting an in vitro molecular study, an animal tissue study and a human performance study as though the entire chain had been observed within one person. They may jointly support a mechanistic reconstruction, but each bridge retains its applicability and unobserved portions. Conversely, integration across studies is not prohibited when shared mechanisms and compatible conditions warrant it. The requirement is to state what kind of conclusion the integration establishes rather than erase the bridge assumptions.

The rules do not require one experiment to be split artificially into independent datasets. An experiment can measure structure, process and outcome together, provided that each inference identifies its information and assumptions. In particular, task performance should not both define available capacity and then prove appropriate engagement without a separately warranted reference. Separate warrant concerns the justification of claims, not necessarily statistical independence of measurement errors. \[7\]

## 8 Four mechanistic reconstructions

The cases show how the profile operates without combining published observations into a new dataset. Each identifies a biological basis, registrable objects, a permissible cross-scale connection and a prohibited inference. Whereas the preceding paper used cardiovascular, cancer and glucose-regulation cases to elaborate disease mechanisms, the present focus is the identity, conditionality and inference boundary of a capacity entry.

8.1 CFTR: formation and localization are not channel activity. Cheng and colleagues linked a common CFTR variant to defective protein processing and intracellular transport. Van Goor and colleagues provided channel and epithelial evidence for the CFTR potentiator VX-770, while Ramsey and colleagues investigated clinical outcomes in people with the G551D variant. These findings motivate distinct records for the DNA variant, protein processing, surface channel abundance, channel activity and epithelial transport. Presence, successful localization and appropriate gating are not the same property. \[14\] \[49\] \[50\]

A channel-capacity specification identifies the relevant membrane-localized CFTR species, transported ions, gating conditions and measurement method. An epithelial-transport specification additionally concerns polarity, other transport processes and tissue conditions. Ramsey and colleagues provide intervention evidence for lung-function measures, patient-reported respiratory symptoms assessed with the CFQ-R respiratory domain, and other endpoints in the enrolled cystic-fibrosis population with at least one G551D-CFTR variant. The study does not establish that each improvement is uniquely mediated by a fully observed microscopic chain, or that every human functional capacity has been restored. The reconstruction permits explanatory connection while preserving the distinct meanings of its endpoints. \[50\]

8.2 SERCA: several meanings of zero flux. Structural work on SERCA2a distinguishes the conformational effects of ATP-analogue binding in a calcium-free E2 state from the calcium-dependent conditions for productive phosphoryl transfer; ATP binding alone is not complete calcium transport. \[51\] Failure to observe transport can reflect unsatisfied conditions, an unavailable molecular state, damaged protein or measurement limitations. The constructed comparison used here contrasts an intact transporter under conditions that do not support transport with a damaged transporter under otherwise suitable conditions. Both may produce zero flux while having different conditional potentials. More generally, zero net flux is not evidence that every underlying molecular turnover or opposing process has stopped.

Registration must therefore specify which conditions may vary and distinguish a missing realization opportunity from a damaged bearer. A single capacity score cannot resolve that comparison. Activity appearing after a change in substrate, activation conditions or detection protocol provides a new interpretation of an earlier negative observation; extrapolation to human tissue conditions still requires applicable evidence. The case illustrates how capacity specification, realization conditions and observations are distinguished.

8.3 Tissue organization: equal parts need not imply equal system potential. Cell junctions and cell–matrix relations contribute to epithelial barriers and tissue integrity; functional tissue units likewise emphasize cellular composition and anatomical relations. Equal counts of a cell type cannot therefore substitute for evidence of barrier capacity. Directed transport requires a specification of the system boundary, connected route, gradients and temporal requirements. A list of component names alone loses the organizational conditions. \[30\] \[4\]

A counterexample preserves all component classes while changing connectivity or polarity; the resulting system need not support the original directed exchange. This justifies retaining organization in a record, but does not diagnose altered polarity in a particular patient. A multiscale model may represent organization through a continuum, a network or discrete cells, provided that its output answers the same specified capacity question under compatible conditions.

8.4 Cancer: local gain and whole-person consequences require separate judgments. Cancer research describes acquisition of proliferative, survival and other malignant capabilities; analyses of multicellular cooperation explain how an advantage for a lineage can harm its host. An increase in capacity therefore requires both a bearer and a reference outcome. A tumor clone becoming more able to persist and a person becoming more able to maintain tissues and meet demands are not improvements in the same target. \[52\] \[53\]

The record retains the descriptive fact about local capability and separately represents its qualified host consequences. It should neither erase malignant capabilities to make every function beneficial nor rewrite UOHF’s whole-person root definition. Local biological capacity is a broader descriptive category; human function has an explicit person-level reference to internal and external demands. Related mechanisms can contribute differently to tissue repair and malignant progression, so the effect sign depends on process, timing and scope.

## 9 Interfaces to existing ontologies, knowledgebases and models

Semantic unification aims at composable meanings rather than renaming established terms. Each imported object retains its identifier, type, version and provenance. A mapping record states whether it asserts equivalence, a broader or narrower concept, a process-type link or qualified support. Equivalence is reserved for genuinely matching meanings. SSSOM provides a precedent for mapping metadata, while a full cross-scale causal assertion generally also requires context, intermediates and evidence beyond a two-column synonym table. \[54\]

The ICF classifies body functions and structures, activities and participation, and environmental factors. Its capacity qualifier for activities and participation concerns task or action ability in a standardized environment, whereas its performance qualifier concerns functioning in the current environment. \[55\] Interfaces may reuse ICF classifications while retaining qualifiers and their assessment contexts. Conditional potentials registered for different biological bearers are represented separately from ICF qualifiers and linked through explicit mappings where applicable.

Table 5. Interface boundaries for external resources

| **Resource**                                     | **Content to reuse**                                                                                                                                                                            | **Connection and limit**                                                                                                                                      |
|--------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GO and GO-CAM \[10\] \[2\]                       | Activity types, processes, locations and causal activity networks.                                                                                                                              | Link specifications to realization types; do not equate an activity class with individual capacity.                                                           |
| Reactome \[56\]                                  | Normal and disease-related reactions and pathways.                                                                                                                                              | Retain roles and ordering; pathway annotation does not directly establish individual flux.                                                                    |
| Cell Ontology and Uberon \[57\] \[58\]           | Cell types and anatomical structures.                                                                                                                                                           | Identify bearers and locations; a type name does not establish adequate function.                                                                             |
| HPO \[59\]                                       | Human phenotypic-abnormality types and associated annotations.                                                                                                                                  | Retain HPO types and link individual observation records to the described phenotype; neither a capacity deficit nor a unique mechanism follows automatically. |
| Physiome and specialist models \[1\]             | Mechanistic equations, parameters, boundaries and dynamic outputs.                                                                                                                              | Interpret capacity claims through qualified interfaces while retaining the original model.                                                                    |
| Five-domain physiology framework \[60\]          | Organization of processes and quantitative relations by operational logic.                                                                                                                      | Connect process organization with capacity registration without claiming replacement or superiority.                                                          |
| ICF \[55\]                                       | Body functions and structures, activities and participation, and environmental factors; capacity and performance qualifiers for activities and participation have specific assessment contexts. | Retain categories, qualifiers and environmental reference; use explicit mappings to connect this profile’s capacity and process records.                      |
| Sequence Ontology, NCBI Gene, HGNC \[72\] \[75\] | Genome annotation types and gene identities.                                                                                                                                                    | Separate region, record, transcript and protein; encoding alone does not prove expression.                                                                    |
| Rhea \[76\]                                      | Chemical and transport reactions and participants.                                                                                                                                              | Retain chemical form and direction; reaction type alone does not prove individual flux.                                                                       |

The closest precedents require explicit comparison. Functional abnormality ontologies already separate abnormal functioning from impaired dispositions; GO-CAM already represents causal activity networks; functional tissue units and the five-domain framework already go beyond a purely anatomical hierarchy. \[3\] \[2\] \[4\] \[60\] Conditional disposition representation also has direct precedents: Röhl and Jansen analyze relations among bearers, dispositions, realizations, triggers, circumstances and probabilities; the MBC Ontology uses relations among subcellular processes for inference about whole-cell function. \[61\] \[15\] This article therefore does not claim exclusive invention of the capacity–process distinction or of studying system function through process relations. Its increment is a coordinated registration profile, cross-scale support assertion and inference boundary oriented to UOHF’s whole-person demand and capacity questions, together with inspectable entries and cases.

The common CFTR case makes comparison with MBC concrete. Hansen et al. used dynamic enrichment in the ΔF508 CFTR setting to identify folding defects and proteasomal degradation as leading candidate mechanisms for reduced mutant protein at the membrane and created a context-specific parent process for protein proofreading and degradation. \[15\] This is prior subcellular-to-whole-cell inference, not a mechanism discovered here. The additional question is what membrane localization, quality control and channel activity knowledge can establish about realization of epithelial transport, its conditional contribution to a person’s defense or respiratory demands, and current capacity/engagement claims. The distinction concerns target construct, cross-scale support, individual evidence and demand matching. Table B2 tests those distinctions with the same background knowledge. MBC or another representation extended with equivalent relations and evidence conditions could answer these questions; numerical superiority is not claimed.

A further direct comparator is the general ontology of capabilities by Beverley and colleagues, which distinguishes capabilities within dispositions through an organism’s or group’s present or past interest in their realization, while distinguishing possession from actual realization. \[62\] Local biological capacities in the present profile are descriptive potentials of specified bearers under applicable conditions; their value for the whole person is assessed separately. Similar terminology therefore does not establish formal equivalence to that capability category. The incremental contribution concerns registration, qualified cross-scale support and evidence constraints around whole-person demands, rather than invention of capacity or realization.

SemSim/SemGen already supports biosimulation integration through annotations composed from multiple ontologies, while OPB represents biophysical quantities and their dependencies. \[48\] \[31\] The present interface therefore distinguishes the physical and biological meaning of a variable from the whole-person capacity claim that its output may support. Existing annotations can provide the former; the latter retains demand, conditions and evidential scope. Common semantics do not require the common layer to take over every equation.

A model interface additionally returns model version, native output construct and units, applicable population or preparation, inputs, temporal scope, assumptions, uncertainty and the capacity claim that its output may support. A flux model need not estimate a capacity maximum, and a capacity model need not explain every cause of actual engagement. In an 1+N architecture, the common component maintains semantics and integration relations, while specialized components perform physiological, mechanical, neural or other calculations. Integration must not silently alter the scientific meaning of their outputs. \[5\] \[7\]

External resources supply different objects for integration. GO locates activities, processes and cellular components; Reactome distinguishes participating entities, reaction inputs and outputs, catalysis and regulation, and a pathway record is not a process instance already observed in an individual. UniProt supplies protein identity and annotation; ChEBI supplies chemical identity and roles; ENCODE supplies experimental and candidate regulatory information; HCA and associated atlases supply cellular, tissue and sample context. Multi-omic covariation or cell-type annotation can support candidate connections without independently supplying causal direction or a conditional-capacity value. Evidence category, species and preparation context accompany the claim through integration. \[63\] \[23\] \[26\] \[19\] \[64\]

A minimal integration example links identifiers for a DNA region or gene, transcript, protein form, activity in a stated compartment, pathway, cell type and anatomical location as separate objects, then uses a capacity specification to state the potential under consideration. These links initially remain candidate mappings. Definition and evidence review determine whether they assert equivalence, broader or narrower scope, a realization type or mechanistic support. If a source object is split, merged or deprecated, provenance from the earlier version is preserved and dependent claims are flagged for review. The common layer records what warrants a claim and how far it licenses inference; it neither replaces the source databases nor requires every query to expand the entire gene-to-person route.

A minimal identifier-level connection is inspectable: NCBI Gene 1080 and HGNC:1884 identify the human CFTR gene concept; UniProtKB P13569 identifies the human CFTR protein entry; GO:0005254 identifies the chloride-channel activity type. These identities are not interchangeable. The gene record supports the encoding relation, and the protein entry and GO term supply a knowledge source and realization type for a CFTR-specific A06 specification. CFTR gating uses ATP-related mechanisms, but chloride passage down its electrochemical gradient must not be represented as active pumping driven directly by ATP for each ion. Membrane localization, gating, variant, protein form, gradient and evidence of actual conductance require separate records. This establishes a general knowledge connection, not a personal genotype, membrane current or epithelial capacity. The identifiers are checked examples, not a claim of complete variant or annotation ingestion. \[72\] \[73\] \[74\] The Sequence Ontology can type genome annotation objects such as regions and transcripts; Rhea can supply reaction and participant semantics. Their native genomic and chemical meanings are retained when connected to conditional capacities. \[75\] \[76\]

The Cell Ontology already connects cell types to GO processes through relations such as capable of. \[94\] For example, the definition and axioms of CL:0000235 (macrophage) involve phagocytosis and antigen processing/presentation. \[98\] The profile neither reinvents the cell type nor denies existing capability semantics: type-level axioms, actual cell identity, an episode of phagocytosis and host defense capacity are separately registered. This defines a concrete complementary interface.

## 10 Catalogue maintenance, semantic checks and scientific use

A useful registration workflow starts with a question: select the capacity to be described, identify its bearer and realization type, and specify conditions and evidence sufficient to distinguish relevant alternatives. The entry is then reviewed for duplication, disguised process labels and unwarranted extrapolation from a measurement. New capacities may be added, but additions, merges, splits and retirements require version records. Withdrawal of a source affects assertions that depend on it rather than indiscriminately erasing every neighboring relation.

Table 6 turns a capacity specification into constructed records and permitted connections. Existing research provides the biological background for CFTR channel activity, \[49\] whereas b1, c1, p1, E1 and the time interval are symbols stipulated to explain the rules, not a new experiment. The support target is the epithelial tissue’s capacity for directed ion transport; an actual or admissible transport process is represented separately as an intermediary. Given process evidence, a realization can be recorded explicitly while its conditional connection to system capacity is retained. Where an individual chain is unavailable, the general mechanism and supported local realization remain separately usable.

Table 6. Constructed example from a capacity specification to an instance assertion

| **Record level**                  | **Stipulated content**                                                                                                                                                                                                                          | **Permitted connection or output**                                                                                  |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Type specification                | K-CFTR-01: CFTR in the relevant membrane environment; P is chloride-channel activity.                                                                                                                                                           | Connects the specification to a realization type without asserting a current personal event.                        |
| Conditions and criteria           | Γ retains gating, membrane and electrochemical conditions; T requires identifiable channel activity within the specified observation window; Q requires evidence attributing chloride conduction in that activity to the specified CFTR bearer. | Interprets evidence under the same specification; total current alone is not CFTR-specific activity.                |
| Limits and evidence specification | L excludes extrapolation to maxima, long-term maintenance and recovery; E_spec retains channel-mechanism sources and requirements for process attribution.                                                                                      | Knowledge sources support the specification; instance evidence E1 is recorded separately.                           |
| Constructed input                 | Stipulate E1 identifying actual chloride conduction by bearer b1 in process p1 within those conditions and interval, with attribution evidence meeting Q.                                                                                       | E1 is stipulated demonstration evidence with method and provenance, not new experimental data.                      |
| Local instance assertion          | c1 is the capacity instance borne by b1 and described by K-CFTR-01.                                                                                                                                                                             | inheres_in(c1,b1), participates_in(b1,p1), realized_in(c1,p1).                                                      |
| Cross-scale support               | Target: epithelial capacity for directed ion transport. Intermediaries: channel activity and epithelial transport under compatible organization.                                                                                                | Retains a qualified capacity-support assertion; type-level mechanism and instance-level connection remain distinct. |
| Whole-person level                | The person’s tissue conditions, demands and capacity evidence have not been supplied.                                                                                                                                                           | Preserves the supported local realization; whole-person adequacy remains a separate proposition.                    |

The completed contribution includes explicit constructed checks: R5 separates abundance from activity, R4 separates interpretations of zero flux, R7 blocks cross-study stitching into one person, and R8 distinguishes gain for a tumor clone from gain for its host. Further engineering checks can examine relation types, field completeness, units and version conflicts; expert review can examine mapping fidelity. These assess the semantic profile and knowledge interface. Numerical accuracy or intervention effects are evaluated separately for the empirical claims of the relevant specialized model, not combined into a single overall-model validity score.

### 10.1 Auditable coverage, unknowns and version management

Coverage answers at least three different questions. Domain coverage asks whether an entry point, example and boundary exist; resource coverage asks which objects within a named version and inclusion scope have been mapped, excluded or left for refinement; mechanistic completeness asks which steps are known, partly known or unknown. None is identical to the four evidential statuses—supported, refuted, unresolved and conflicting—for specific assertions in Section 6, or to an intact or impaired capacity. A domain may have a well-specified registration structure while an individual lacks evidence. A general mechanism may be established while its individual links remain unknown. GO’s open-world convention distinguishes missing annotation from absence of the corresponding activity, process involvement or location. \[65\] The present profile accordingly keeps annotation status separate from capacity judgment; an unknown node does not establish its mechanism.

A reviewable intake manifest retains resource name, release or snapshot date, identifier and definition, native type, species and biological context, evidence code and source, local target and mapping type, reviewer and decision, applicability and subsequent changes. Each target domain links to manifest rows and identifies whether a gap lies outside scope, awaits mapping, lacks sufficient granularity or remains scientifically unexplained. Any coverage proportion uses only the explicitly defined manifest population as its denominator and reports omissions and exclusions. A fraction of mapped database objects cannot be presented as coverage of all human molecular functions. SSSOM metadata can carry part of this record, while multiparty mechanistic assertions and their conditions require additional representation. \[54\] Reactome stable identifiers and record versions, and UniProt entry and sequence versions, provide concrete examples of version dimensions that must be retained separately. \[66\] \[67\]

Version updates compare additions, deprecations, renaming, definition changes and evidence changes, then review affected mappings and composed assertions. An unchanged label does not establish unchanged meaning, and a new release must not silently overwrite prior conclusions. Executable checks target detectable semantic errors: entities used as processes, process types used as actual instances, missing compartments or direction, incompatible units, unsourced causal relations and unlicensed links across species, samples or times. This article specifies such checks and provides inspectable examples without claiming full resource ingestion or completed automated execution. The 17 domains and 10 relation families consequently constrain an iterative knowledge organization rather than numerically certify that every mechanism is known. This arrangement lets a researcher trace a whole-person capacity question back to relevant local processes, or follow a local finding forward to the system claims it can support, while locating the connections that remain missing.

In study design, a capacity specification can identify the kind of evidence a question requires. Reduced tissue exchange under a load or perturbation can motivate structural, channel, supply or regulatory explanations, without itself prescribing a test. Measurement selection depends on the scientific question and appropriate methods. The profile makes explicit which uncertainty a new observation could reduce. When the evidence cannot distinguish alternatives, retaining several explanations is an appropriate output rather than a failure of the common semantics.

The finite resource register in Appendix C distinguishes the Reactome top-level directory, the three GO aspects, Cell Ontology capable-of relations, ENCODE registry versions and Rhea reaction intake. A release announcement, a locatable release, an inspected web record and a downloaded/hash-verified file snapshot are distinct. Complete fixed resource files were not obtained, so no all-term or all-reaction mapping proportion is reported.

## 11 Discussion

The relationship to the preceding paper is methodological extension. That paper used disease mechanisms to explain why local capability, whole-person capacity, actual operation and outcome require separate representations. The present paper specifies how these objects are registered, classified, related and used in inference. Together they support human function as a coordinate for studying the same person. The 48 entries are not merely renamed groupings; they attach bearer, conditions, realization and contribution boundaries to reusable specifications. Appendix B organizes these local processes in the reverse direction by whole-person capacity question. Code coverage does not certify every support edge empirically; it makes omissions, scope and evidence needs locatable.

Unification does not require calculating every molecule whenever a bodily question is asked. Resolution should be selected by the question and available evidence. A tissue-level model may already answer the selected query without expanding every gene; molecular evidence becomes relevant when it discriminates among competing explanations. The requirement is continuity of the question across levels, not completion of every level before reasoning is permitted.

Completeness is relative to the stated representational aims. The 17-domain matrix supplies entry points for small molecules, matrix, immunity, rhythms, reproduction and development, while the 10 relation families preserve major connection meanings. They do not establish enumeration of every molecule, cell subtype, relation or individual realization chain. The 48 capacities remain representative, and candidate mappings require individual review. No deployable OWL ontology, complete resource snapshot or automated consistency-test result is released here. Philosophical interpretations, system boundaries and identifiability remain question-specific. Being representable, being mapped, having a known mechanism and possessing an individual capacity are distinct conclusions.

Table A8 shows that all 29 inspected Reactome top-level entries have a registration route in the proposed profile. Disease and drug ADME retain object roles distinct from ordinary capacities, and additional examples refine hemostasis, sensory transduction and stress responses. This establishes entry-route coverage only for a finite external directory. It does not establish that all descendant events are represented. Further identifier-level manifests should independently enumerate GO activities, Reactome events, genomic and protein objects within explicit source releases and inclusion scopes, retaining one-to-many, unmapped and disputed cases. A fair comparison also asks whether other semantic systems preserve the same warranted conclusions and limitations with the same evidence; uniqueness of terminology or software decomposition is not the result. Appendix C specifies intake denominators, mapping types and pending review states, with checked cell-type and process-relation examples.

Subsequent work can extend a domain-specific catalogue, source mappings and model interfaces while applying the same rules to ordinary realization, restricted realization, contextual change and organizational change. The interface to bodily-experience research is also explicit. Experience and its report are additional explanatory objects rather than capacity entries. Whether a capacity change contributes to pain, fatigue or fullness requires separate sensory and physiological relations. A companion article can inherit this profile without treating registration of a microscopic capacity as a causal explanation of a symptom.

## 12 Conclusion

A unified account from molecules and cells to the whole person requires reusable answers to who can do what, under which conditions, through which processes and with what contribution to which system. Building on UOHF’s definition and cross-scale mechanisms framework, this article specifies conditional capacities, multidimensional classification, 48 examples, a 17-domain coverage matrix, 10 typed relation families and inference boundaries. Distinguishing realization, material and energetic conditions, organizational constraints and cross-scale contribution connects local mechanisms with whole-person capacities while retaining known, partly known and unknown steps and the scientific content of the contributing disciplines. The 29-entry external directory crosswalk and CFTR identifier example make entry coverage and knowledge connections inspectable without replacing reaction- and capacity-specific evidence review. The 18-core/104-specific reverse index, conditional support routes and resource ledger permit item-addressable review of the path from local mechanism to whole-person demand.

The extension is a shared semantic and interface specification. It neither reduces whole-person capacity to a sum of local capacities nor introduces a new force separate from biology. Its purpose is to enable molecular biology, cell biology, physiology and whole-person research to make inspectable, revisable and proportionate claims about the same embodied person.

## Appendix A. Representative capacity registration catalogue

The following entries are semantic examples organized from established biological knowledge. Their labels are proposed capacity descriptions, while the processes retain disciplinary meanings. Only salient conditions are shown; an actual study must additionally specify sample, protocol, time, units and criteria. Biological grounding includes molecular genetics, membrane transport, organelles, tissue junctions and the case literature. Whole-person entries directly inherit the UOHF catalogue. \[13\] \[24\] \[25\] \[30\] \[7\] \[6\]

Table A1. Genetic and molecular bearers

| **ID** | **Bearer and capacity description**                     | **Realization and salient conditions**                                                  | **Contribution and boundary**                                                                            |
|--------|---------------------------------------------------------|-----------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| A01    | DNA region: conditional transcription-template capacity | Serves as a transcription template with suitable chromatin and transcription machinery. | Supports expression; not autonomous DNA catalysis or protein-product capability.                         |
| A02    | Cis-regulatory region: conditional regulatory potential | Participates in expression regulation with compatible factors and chromatin context.    | Retain sequence, cell type and state; a gene label does not establish regulation.                        |
| A03    | mRNA: translation-template potential                    | Serves as a template given suitable integrity, localization and translation machinery.  | Supports protein production; abundance is not protein activity.                                          |
| A04    | Ribosomal complex: polypeptide synthesis                | Requires template, aminoacyl-tRNAs, energy and associated factors.                      | Participates in translation; does not guarantee correct folding or localization.                         |
| A05    | SERCA: ATP-coupled calcium transport                    | Requires calcium, ATP, membrane context and compatible conformations.                   | Supports calcium handling; not identical to muscle-cell relaxation or whole-person circulatory capacity. |
| A06    | Ion channel: selective conductance                      | Qualified by ion species, electrochemical gradients and gating conditions.              | Supports signaling or transport; channel presence does not establish opening.                            |
| A07    | Receptor complex: signal transduction                   | Specify ligand recognition and compatible downstream coupling separately.               | Binding and downstream activity differ; neither alone establishes the whole-cell response.               |
| A08    | Enzyme: catalysis of a specified reaction               | Specify substrate, cofactors, temperature, pH and reaction scope.                       | One reaction rate does not establish pathway-level capacity.                                             |

Table A2. Molecular motors, organelles and cells

| **ID** | **Bearer and capacity description**               | **Realization and salient conditions**                                             | **Contribution and boundary**                                                       |
|--------|---------------------------------------------------|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| A09    | Molecular motor: mechanochemical coupling         | Requires energy, tracks or partners, and a specified load.                         | Supports force or transport; not equivalent to cellular or personal force capacity. |
| A10    | Mitochondrion: oxidative ATP provision            | Specify substrates, oxygen, ADP, membrane state and coupling.                      | Supports ATP supply; count or membrane potential is not the complete capacity.      |
| A11    | Endoplasmic reticulum: folding and processing     | Requires substrates, chaperones, local conditions and transport coupling.          | Supports maturation; product function remains a separate question.                  |
| A12    | Lysosome: material degradation                    | Requires substrate delivery, acidification and hydrolytic machinery.               | Supports turnover; accumulation does not uniquely localize a hydrolytic defect.     |
| A13    | Vesicular system: directed delivery               | Budding, localization, recognition and fusion contribute distinct steps.           | Supports cargo placement; cargo presence is not completed delivery.                 |
| A14    | Neuron: excitability and signaling                | Depends on membrane state, channels, connectivity and stimulation.                 | Supports information processes; firing is not identical to subjective sensation.    |
| A15    | Muscle cell: regulated contraction                | Calcium handling, filaments, energy and load jointly constrain realization.        | Supports tissue force; one shortening episode is not whole-person force output.     |
| A16    | Pancreatic beta cell: regulated insulin secretion | Specify stimulus, cell condition, secretion process and observation window. \[68\] | Supports glucose regulation; circulating insulin also depends on clearance. \[69\]  |

Table A3. Cells and tissues

| **ID** | **Bearer and capacity description**               | **Realization and salient conditions**                                               | **Contribution and boundary**                                                                    |
|--------|---------------------------------------------------|--------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| A17    | Cytotoxic T cell: target-cell killing             | Requires compatible recognition, contact, effector and regulatory conditions. \[34\] | Supports defense; ex vivo potential does not equal tumor control in vivo.                        |
| A18    | Phagocyte: uptake and clearance                   | Distinguish recognition, uptake, intracellular processing and disposal. \[35\]       | Supports clearance; particle uptake does not prove killing or degradation.                       |
| A19    | Stem/progenitor population: lineage replenishment | Specify cell type, lineage restrictions, niche and timing. \[36\]                    | Supports renewal; more proliferation does not establish better repair.                           |
| A20    | Epithelial cell: polarized transport              | Requires apical–basolateral organization, transporters and gradients.                | Supports directed exchange; one transporter does not establish net transport.                    |
| A21    | Epithelial tissue: selective barrier              | Qualified by junctions, continuity, renewal and external conditions.                 | Supports protection and exchange; a cell inventory does not establish the barrier.               |
| A22    | Connective tissue: load transmission              | Specify organization, direction, loading rate and duration.                          | Supports load bearing; local strength is not whole-person tolerance.                             |
| A23    | Excitable tissue: coordinated propagation         | Requires connectivity, excitability and spatiotemporal conditions.                   | Supports coordinated activation; single-cell excitability does not guarantee tissue propagation. |
| A24    | Tissue repair system: organized repair            | Inflammation, matrix, cell replacement and remodeling interact over time. \[70\]     | Supports recovery; one elevated repair marker does not establish restoration.                    |

Table A4. Organs, systems and the whole person

| **ID** | **Bearer and capacity description**                                      | **Realization and salient conditions**                                       | **Contribution and boundary**                                                                 |
|--------|--------------------------------------------------------------------------|------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| A25    | Heart: forward pumping                                                   | Specify filling, rhythm, valves, loading and duration.                       | Supports circulation; ejection fraction is not complete pumping reserve.                      |
| A26    | Lung: gas exchange                                                       | Requires ventilation, perfusion, exchange interface and gas conditions.      | Supports respiratory regulation; one resting measure does not cover varying demand.           |
| A27    | Kidney: filtration and selective handling                                | Model filtration and tubular processes separately before their coupling.     | Supports internal regulation; a filtration measure does not represent every renal capacity.   |
| A28    | Liver: substrate transformation and allocation                           | Specify substrate, hormonal, perfusion and temporal context.                 | Supports material and energy regulation; one laboratory test is not total metabolic capacity. |
| A29    | Circulatory system: perfusion and transport                              | Heart, vessels, blood and tissue requirements jointly constrain realization. | Connects organs; one organ’s output does not establish integrated transport.                  |
| A30    | Whole person: Homeostatic and Internal Physiological Regulation Capacity | Inherits C14 and its specific capacities under relevant internal demands.    | The person is the bearer; one molecular activity does not establish C14 sufficiency.          |
| A31    | Whole person: Sustained Task Endurance Capacity                          | Inherits C07 with intensity, duration, repetition, quality and cost.         | Integrates systems; not identical to ATP-production capacity of a cell.                       |
| A32    | Whole person: Sensory-Perceptual Information Integration Capacity        | Inherits C06 with internal/external signals and usable representations.      | Capacity, current experience and reported experience remain distinct.                         |

Tables A1–A5 and A7 provide 48 representative capacity-registration examples (A01–A48). Granularity differs: some entries concern one activity, while others describe coordinated capacity bundles. Inference or quantification requires further resolution by bearer, realization process, conditions and criteria; one successful component does not establish the whole bundle. B01–B17 in Table A6 locate domains, and RF01–RF10 in Table 3 locate explanatory uses of relations; neither set comprises formal ontology identifiers. Candidate resources in A6 identify interfaces for review, not completed exact mappings. Rows may include material entities, qualities, processes, conditions and records as well as capacities. Their overlapping scopes do not replace the 18 core and 104 specific whole-person capacities or establish exhaustive biological coverage through entry count.

Table A5. Additional entries for genetic maintenance, expression processing and cell fate

| **ID** | **Bearer and capacity description**                                                       | **Realization and salient conditions**                                                                                                                     | **Contribution and boundary**                                                                                                                                                   |
|--------|-------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A33    | Delimited DNA replication machinery: template-copying capacity \[16\]                     | Replicates DNA with suitable templates, substrates, enzymes and cellular conditions; specify the nuclear or mitochondrial system.                          | Supports genetic copying; the DNA region is a template, and replication speed and fidelity are assessed separately.                                                             |
| A34    | Specified DNA repair system: capacity to repair a defined lesion \[17\]                   | Specify lesion type, repair route, template requirements where applicable and cell-cycle conditions.                                                       | Supports DNA integrity; completion does not guarantee a mutation-free product, and DNA repair differs from tissue repair.                                                       |
| A35    | Spliceosome: capacity to splice a specified pre-mRNA \[20\]                               | Specify precursor RNA, splice sites and compatible molecular conditions for spliceosome-mediated intron removal and exon joining.                          | Supports RNA processing; completed splicing does not establish sufficient production of a target isoform, translation or protein function.                                      |
| A36    | Specified miRNA-loaded RISC: capacity for post-transcriptional target repression \[21\]   | Depends on the guide miRNA, accessible target sites and effector mechanisms; distinguish translational repression from target-RNA degradation.             | Supports expression regulation; miRNA presence does not establish target action or represent every noncoding-RNA capacity.                                                      |
| A37    | Ubiquitin–proteasome system: capacity to recognize and degrade a specified protein \[22\] | Specify the substrate and applicable ubiquitin tagging, delivery, recognition and proteolysis conditions.                                                  | Supports protein turnover; ubiquitination is not completed degradation and does not establish lysosomal or autophagic degradation capacity.                                     |
| A38    | Cell: regulatory capacity of a specified cell-cycle checkpoint \[18\]                     | Specify checkpoint, triggering conditions and time window; distinguish the corresponding restraint or regulation of cycle progression.                     | Supports cell-cycle coordination; arrest can be protective, and arrest alone proves neither effective checkpoint function nor cellular impairment.                              |
| A39    | Cell: capacity for mitosis and cytokinesis \[18\]                                         | Specify cell type, replication state, segregation machinery, energy supply and tissue constraints; record nuclear division and cytokinesis separately.     | Nuclear division does not guarantee cytokinesis; daughter-cell production does not establish long-term survival, differentiation or tissue replenishment.                       |
| A40    | Cell: capacity to execute intrinsic apoptosis \[37\]                                      | Represent mitochondrial outer-membrane permeabilization and downstream execution for the specified mechanism, retaining survival or inhibitory conditions. | Distinguish apoptotic capacity, an actual episode and host benefit. One marker does not establish completion; this entry does not cover all regulated or programmed cell death. |

Table A6. Coverage, mechanism connections and refinement boundaries across 17 biological domains

| **Domain**                                        | **Bearers, capacities and other objects**                                                                                                                                               | **Mechanism direction and key conditions**                                                                                                                                                                                | **Candidate resources, refinement and limits**                                                                                                                                                                                                                         |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| B01 DNA and genome                                | Material DNA regions, nuclear/mitochondrial genomes and replication/repair systems; template participation differs from system capacity. A01, A33, A34.                                 | Template and copying system participate in replication; repair targets a specified lesion. Recombination and chromosome segregation are separate. Conditions include sequence, lesion class, cell stage and organization. | Candidates: GO and Reactome DNA replication/repair; refine variants, lesions and genomic context. Sequence records differ from material entities; variant labels do not complete their consequences. \[13\] \[16\] \[17\] \[18\]                                       |
| B02 Gene regulation                               | Cis-regulatory regions, chromatin, transcription factors and regulatory complexes; region roles differ from regulatory activity. A02. Additional examples: A41.                         | Binding/chromatin processes alter transcription in a specified cellular setting; epigenetic modifications, spatial contacts and sequence conditions are separately represented.                                           | Candidates: ENCODE, GO, Reactome; refine cellular/developmental context and targets. Accessibility and candidate-element annotations alone establish neither target-gene effects nor individual necessity. \[19\]                                                      |
| B03 RNA                                           | mRNA, rRNA, tRNA, regulatory noncoding RNAs and processing complexes; RNA entities, classes and expression records remain distinct. A03, A04, A35, A36.                                 | Post-transcriptional processing/splicing, transport, translation participation, regulation and degradation specify RNA form, substrate or target, compartment and conditions.                                             | Candidates: GO and Reactome RNA pathways; refine editing, stability, localization and noncoding subtypes. Transcript amount does not directly determine protein form or activity. \[13\] \[20\] \[21\]                                                                 |
| B04 Proteins and complexes                        | Protein forms, complexes, enzymes, receptors, motors and structural components. A04–A09, A37.                                                                                           | Translation, folding, modification, assembly and localization generate the activity-bearing organization; binding/catalysis/mechanics act on targets, and degradation changes abundance.                                  | Candidates: UniProt, GO, Reactome; refine isoforms, modifications, ligands and compartments. Annotation, abundance, activity and capacity estimates remain distinct. \[13\] \[22\] \[23\]                                                                              |
| B05 Small molecules, ions and water               | Chemical entities and substrate, ligand, cofactor or solvent roles; concentrations and chemical states are initially conditions/quantities.                                             | Ions, gases, carbohydrates, lipids and metabolites participate in transport/conversion; water and ions contribute to osmotic/electrochemical conditions. Record chemical form, compartment, quantity and direction.       | Candidates: ChEBI, Reactome, OPB. Refine reaction roles and conditions; a substance name or mere presence neither creates a capacity nor establishes sufficient supply. \[24\] \[26\]                                                                                  |
| B06 Membranes and transmembrane transport         | Lipid membranes, channels, carriers, pumps and vesicular systems; barrier qualities and transport capacities are separate. A05, A06, A13, A20.                                          | Passive passage, coupled transport and vesicular delivery link source/target compartments; selectivity, permeability, localization and gradients qualify the process.                                                     | Candidates: GO, Reactome transport, ChEBI. Refine substrates and direction; static permeability or one flux value does not directly establish sustained or maximum transport capability. \[24\]                                                                        |
| B07 Organelles and compartments                   | Endoplasmic reticulum, Golgi apparatus, mitochondria, lysosomes, peroxisomes and maintenance systems. A10–A13.                                                                          | Intracompartment activities connect with intercompartment delivery; formation, renewal, autophagy and clearance change structure. Specify cargo, destination, pH and supply.                                              | Candidates: GO cellular component, Reactome organelle/autophagy. Refine subtypes and contacts; structural counts alone do not establish completion of an entire quality-control sequence. \[25\] \[28\] \[29\]                                                         |
| B08 Metabolism and energetic coupling             | Enzyme networks, metabolic compartments and organized energetic systems; substrate pools, ATP and redox quantities are states. A08, A10, A28. Additional examples: A48.                 | Degradation, synthesis, storage, conversion and clearance interconnect; reaction coupling and gradients are specified under substrate, oxygen, cofactor and load conditions.                                              | Candidates: Reactome metabolism, ChEBI, OPB/SemSim; refine stoichiometry, flux and alternatives. Energetic feasibility, actual flux, supply and systemic demand require separate judgments. \[25\] \[27\]                                                              |
| B09 Signaling, feedback and regulation            | Receptors, signaling complexes, excitable cells and local circuits. A07, A14, A16, A38. Additional examples: A42, A43, A44.                                                             | Recognition/binding connects through activities and mediators to a response; feedback specifies time, sign and threshold, and neural/endocrine examples retain transmission routes.                                       | Candidates: GO-CAM, RO causal relations, Reactome signal pathways. Refine mediators and context; concentration, binding, activation and systemic response are not interchangeable. \[2\] \[68\] \[46\]                                                                 |
| B10 Mechanics and active movement                 | Molecular motors, cytoskeleton, contractile cells and loaded tissue; stiffness, geometry and load are qualities/conditions. A09, A15, A22, A25.                                         | Chemical–mechanical coupling links force generation and transmission with deformation. Specify connectivity, load, direction, boundaries and time.                                                                        | Candidates: GO, Reactome muscle pathways, OPB and anatomical ontologies; refine material and active/passive responses. Local force, deformation and whole-person task capacity remain separate. \[30\] \[31\]                                                          |
| B11 Growth, differentiation, senescence and death | Cells and fate-control systems, lineages and before/after states; growth, quiescence, senescence and death remain distinct. A19, A24, A38–A40.                                          | Cycle entry/checkpoints/division, lineage change, damage response and different death processes alter bearers and tissues; retain life stage and time.                                                                    | Candidates: GO, Cell Ontology, Reactome cell cycle/senescence and death nomenclature. Refine fate subtypes; one marker does not define a state, and cell loss does not directly establish system loss. \[36\] \[18\] \[37\] \[38\]                                     |
| B12 Intercellular communication and cooperation   | Sender/receiver cells, contact structures, soluble mediators and joint tissue processes. A17–A24.                                                                                       | Contact or mediator transfer connects responses with shared outputs; specify participants, spatial relations, resource exchange, timing and target system.                                                                | Candidates: GO-CAM, Reactome cell–cell, Cell Ontology/HCA. Refine multiparty dependencies; shared location or atlas cluster alone establishes neither communication, synergy nor causation. \[33\] \[64\]                                                              |
| B13 Immunity and defense regulation               | Innate/adaptive cells and molecular recognition/effector systems; defense, tolerance/inhibition and host consequences are assessed separately. A17, A18. Additional examples: A45–A47.  | Recognition–signaling–effector/clearance routes connect with regulation; presentation, cytotoxicity, phagocytosis and humoral processes specify targets and conditions.                                                   | Candidates: GO, Reactome immune pathways, Cell Ontology; refine response stage, memory and regulation. Increased effector activity is not host benefit, and a local readout does not replace systemic defense capacity. \[34\] \[35\] \[39\]                           |
| B14 Extracellular matrix and micro­environment     | Matrix networks, proteoglycans, basement membranes and associated cells; material qualities differ from formation/remodeling capacities. A21, A22, A24.                                 | Deposition, organization, crosslinking and degradation alter support, passage and cellular-interaction conditions; geometry, load, hydration and repair stage qualify interpretation.                                     | Candidates: GO, Reactome ECM, Uberon, OPB; refine structure and material. Matrix amount or stiffness is not a generic health score; remodeling and tissue benefit require separate evidence. \[30\] \[32\]                                                             |
| B15 Tissue, organ and system realization          | Functional tissue units, organs and systems; organizational relations connect local bearers into realization routes. A21–A29. Additional examples: A43–A48.                             | Barrier, digestion/absorption, pumping, exchange, filtration, transformation, perfusion and waste removal link local processes to system outputs under supply, structure, feedback and load conditions.                   | Candidates: Uberon, Cell Ontology, Physiome, functional tissue units; refine organization and boundaries. Equal components do not guarantee equal tissue capacity, and an organ measurement does not directly establish demand satisfaction. \[1\] \[4\] \[40\] \[41\] |
| B16 Cross-system regulation and circadian rhythms | Neural–endocrine–immune and supply/clearance networks; central/peripheral rhythmic processes and whole-person demands are identified separately. A29–A32. Additional examples: A44–A48. | System outputs become inputs or conditions for other processes; rhythmic coupling retains phase, amplitude, synchronization cues, time and behavioral context.                                                            | Candidates: Reactome clock, GO, Physiome; refine mediators and periodic conditions. A time-point difference alone does not establish capacity change; internal/external bearer and resource boundaries remain explicit. \[45\] \[42\]                                  |
| B17 Reproduction and development                  | Germ cells, gametes, embryonic/fetal tissues, associated organs and maternal bearers retain distinct boundaries. A19 provides a partial related example.                                | Gametogenesis, meiosis, fertilization, lineage specification and morphogenesis connect by stage; identify inheritance, tissue formation and inter-bearer supply relations.                                                | Candidates: Reactome reproduction/development, GO, Cell Ontology, Uberon; develop stage-specific specifications. Adult references or one reproductive readout do not directly determine overall reproductive capacity or developmental outcome. \[43\] \[44\]          |

Table A7. Eight additional capacity registration examples following external coverage review

| **ID** | **Bearer and capacity description**                                         | **Realization and salient conditions**                                                              | **Contribution and boundary**                                                                                                           |
|--------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| A41    | ATP-dependent chromatin remodeling complex: nucleosome remodeling potential | Specify complex, nucleosome substrate, ATP, and chromatin context. \[77\]                           | Supports context-specific accessibility; does not establish transcription of a target gene.                                             |
| A42    | Cellular stress-response system: response to a defined perturbation         | Specify stressor (e.g., heat or oxidative stress), response pathway, magnitude and duration. \[78\] | Response and survival are distinct; successful adaptation requires an independently specified criterion.                                |
| A43    | Retinal photoreceptor: light-to-signal transduction                         | Specify photoreceptor type, light stimulus, molecular transduction and cellular state. \[79\]       | Supports visual processing; electrical response does not establish a particular visual experience.                                      |
| A44    | Presynaptic terminal: stimulus-dependent neurotransmitter release           | Specify transmitter, calcium entry, vesicle machinery, stimulus and synaptic conditions. \[80\]     | Supports synaptic communication; release is not equivalent to postsynaptic effect or perception.                                        |
| A45    | Platelet population: adhesion and aggregation under defined conditions      | Specify injury surface, flow, relevant receptors, agonists and observation window. \[81\]           | Supports primary hemostasis; platelet count or one assay is not total bleeding control.                                                 |
| A46    | Coagulation system: capacity to generate a fibrin clot                      | Specify reaction constituents, activation context, calcium, surfaces and timing. \[81\]             | Supports hemostasis; clot formation is not intrinsically beneficial and does not certify the whole-person safety boundary.              |
| A47    | Fibrinolytic system: capacity to degrade a specified fibrin clot            | Specify fibrin substrate, plasminogen activation, inhibitors and local conditions. \[81\]           | Supports controlled clot removal; increased lysis is not a universal improvement.                                                       |
| A48    | Hepatocyte enzyme system: transformation of a specified xenobiotic          | Specify compound, enzyme forms, cofactors, transport, concentration and exposure window. \[82\]     | Supports part of disposition; biotransformation may produce active or toxic metabolites and is not identical to whole-person clearance. |

Table A8. Crosswalk of 29 human Reactome top-level pathways (source entries and proposed registration routes; not exact ontology equivalences)

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 32%" />
<col style="width: 42%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Pathway ID and name</strong></th>
<th><strong>Domain route</strong></th>
<th><strong>Review focus</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>R-HSA-9612973<br />
Autophagy</td>
<td>B07, B11</td>
<td>Cargo turnover and delivery; A12–A13</td>
</tr>
<tr class="even">
<td>R-HSA-1640170<br />
Cell Cycle</td>
<td>B01, B11</td>
<td>Checkpoints, genome duplication, division; A33, A38–A39</td>
</tr>
<tr class="odd">
<td>R-HSA-1500931<br />
Cell-Cell communication</td>
<td>B09, B12</td>
<td>Sender, receiver, contacts, mediators</td>
</tr>
<tr class="even">
<td>R-HSA-8953897<br />
Cellular responses to stimuli</td>
<td>B09, B11, B13</td>
<td>Stress adaptation, A42; do not equate response with benefit</td>
</tr>
<tr class="odd">
<td>R-HSA-4839726<br />
Chromatin organization</td>
<td>B01, B02</td>
<td>Nucleosome organization and remodeling, A41</td>
</tr>
<tr class="even">
<td>R-HSA-9909396<br />
Circadian clock</td>
<td>B02, B16</td>
<td>Phase, synchronization and regulation</td>
</tr>
<tr class="odd">
<td>R-HSA-73894<br />
DNA Repair</td>
<td>B01, B11</td>
<td>Defined lesions and repair routes; A34</td>
</tr>
<tr class="even">
<td>R-HSA-69306<br />
DNA Replication</td>
<td>B01</td>
<td>Template and copying machinery; A33</td>
</tr>
<tr class="odd">
<td>R-HSA-1266738<br />
Developmental Biology</td>
<td>B11, B17</td>
<td>Lineage and morphogenesis; stage-specific refinement</td>
</tr>
<tr class="even">
<td>R-HSA-8963743<br />
Digestion and absorption</td>
<td>B05, B06, B15</td>
<td>Substrate conversion and epithelial transfer; A20</td>
</tr>
<tr class="odd">
<td>R-HSA-1643685<br />
Disease</td>
<td>B01–B17 (as relevant)</td>
<td>Separate pathological process and condition; no universal capacity entry</td>
</tr>
<tr class="even">
<td>R-HSA-9748784<br />
Drug ADME</td>
<td>B05, B06, B08, B15</td>
<td>Exposure, disposition and clearance; A48; retain pharmacodynamics separately</td>
</tr>
<tr class="odd">
<td>R-HSA-1474244<br />
Extracellular matrix organization</td>
<td>B10, B14</td>
<td>Matrix formation, remodeling, material qualities; A22, A24</td>
</tr>
<tr class="even">
<td>R-HSA-74160<br />
Gene expression (Transcription)</td>
<td>B01–B03</td>
<td>Template, transcription and regulation; A01–A03, A41</td>
</tr>
<tr class="odd">
<td>R-HSA-109582<br />
Hemostasis</td>
<td>B09, B13–B16</td>
<td>Platelet, coagulation and fibrinolysis; A45–A47; C15-D04 is person-level</td>
</tr>
<tr class="even">
<td>R-HSA-168256<br />
Immune System</td>
<td>B09, B12, B13</td>
<td>Recognition, effector function and regulation; A17–A18</td>
</tr>
<tr class="odd">
<td>R-HSA-1430728<br />
Metabolism</td>
<td>B05, B08</td>
<td>Reactions, fluxes, coupling and conditions; A08, A10, A28</td>
</tr>
<tr class="even">
<td>R-HSA-8953854<br />
Metabolism of RNA</td>
<td>B03</td>
<td>Processing, modification, localization and turnover; A35–A36</td>
</tr>
<tr class="odd">
<td>R-HSA-392499<br />
Metabolism of proteins</td>
<td>B04, B07, B08</td>
<td>Synthesis, folding, modification and turnover; A04, A11, A37</td>
</tr>
<tr class="even">
<td>R-HSA-397014<br />
Muscle contraction</td>
<td>B09, B10, B15</td>
<td>Excitation, force and mechanical boundary; A05, A09, A15</td>
</tr>
<tr class="odd">
<td>R-HSA-112316<br />
Neuronal System</td>
<td>B09, B12, B15, B16</td>
<td>Excitability, synaptic transfer and coordination; A14, A23, A44</td>
</tr>
<tr class="even">
<td>R-HSA-1852241<br />
Organelle biogenesis and maintenance</td>
<td>B07, B11</td>
<td>Organelle formation, localization and maintenance; A10–A13</td>
</tr>
<tr class="odd">
<td>R-HSA-5357801<br />
Programmed Cell Death</td>
<td>B11, B13</td>
<td>Distinguish death mechanisms, cell and host effects; A40</td>
</tr>
<tr class="even">
<td>R-HSA-9609507<br />
Protein localization</td>
<td>B04, B06, B07</td>
<td>Targeting and trafficking; A11, A13</td>
</tr>
<tr class="odd">
<td>R-HSA-1474165<br />
Reproduction</td>
<td>B17</td>
<td>Gametes, meiosis, fertilization; stage and bearer matter</td>
</tr>
<tr class="even">
<td>R-HSA-9709957<br />
Sensory Perception</td>
<td>B09, B15, B16</td>
<td>Stimulus transduction and neural processing; A43, A44; not experience itself</td>
</tr>
<tr class="odd">
<td>R-HSA-162582<br />
Signal Transduction</td>
<td>B02, B09, B12</td>
<td>Input, mediation, target, sign and time; A07, A16</td>
</tr>
<tr class="even">
<td>R-HSA-382551<br />
Transport of small molecules</td>
<td>B05, B06, B08</td>
<td>Substrate, direction, compartment and gradient; A05–A06</td>
</tr>
<tr class="odd">
<td>R-HSA-5653656<br />
Vesicle-mediated transport</td>
<td>B06, B07, B12</td>
<td>Cargo recognition, movement, fusion; A13, A44</td>
</tr>
</tbody>
</table>

Source: official Reactome human TopLevelPathway directory. \[71\] The crosswalk concerns only the listed top-level entries; the B codes and capacity IDs are the present analytical assignments. Disease retains condition and pathological-process identities, and xenobiotic disposition retains exposure and bodily handling. Descendant pathways, reactions, bearers and evidence require separate review; resource ingestion is not claimed.

## Appendix B. Whole-person-capacity-directed multiscale realization matrix

Table B1 groups 43 routes by the definitions in \[6\] and code register in \[83\], covering 18 core indices, 104 specific codes and the C07 core-only entry. Each target retains its formal definition. Route phrases do not replace capacity names or CUIs. Local bearers and potentials contribute through processes; cross-scale support is asserted only with compatible subject, conditions, time and realization target. The demand and evidence columns are not new clinical thresholds or a requirement to measure every scale.

Mechanism sources locate disciplinary knowledge; textbooks serve as domain references. Full cross-scale routes and groupings are proposed knowledge connections, not independently confirmed individual chains. A system may traverse downward to relevant models or upward to qualified interpretations, leaving unestablished intermediates unresolved.

Table B1. Code-addressed support routes from multiscale biological capacities to the 18+104 person-level catalogue

<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 29%" />
<col style="width: 21%" />
<col style="width: 26%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Whole-person target / codes</strong></th>
<th><strong>Local realization and coordinated process</strong></th>
<th><strong>Demand and functional question</strong></th>
<th><strong>Evidence and inference boundary</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>C01 Usable Range of Motion Capacity<br />
C01-D01, C01-D02<br />
Range access and traversal</td>
<td>Collagen networks, joint surfaces and musculotendinous deformation or sliding; sarcomere contraction and joint motion. [30] [31] [32] [84]</td>
<td>Joint positions and continuous trajectories needed for dressing or bending.</td>
<td>Record angle, speed, active/passive mode, assistance and symptoms; passive mobility is not active usability.</td>
</tr>
<tr class="even">
<td>C01 Usable Range of Motion Capacity<br />
C01-D03<br />
Control within the range</td>
<td>Spindle afference, spinal and descending control, motor-unit output and tendon force transmission stabilize the joint. [84] [85]</td>
<td>Stable manipulation, holding or transition within the required range.</td>
<td>Require control and repeatability at the matched load; angle alone is insufficient.</td>
</tr>
<tr class="odd">
<td>C02 Force Output Capacity<br />
C02-D01, C02-D02<br />
Force establishment and magnitude</td>
<td>Excitation–contraction coupling, calcium release, actin–myosin interaction and motor-unit recruitment realize force. [51] [84] [90]</td>
<td>Establish and attain the force needed to rise, lift or support.</td>
<td>Record angle, direction, load, effort and force–time curve; muscle size cannot substitute for capacity.</td>
</tr>
<tr class="even">
<td>C02 Force Output Capacity<br />
C02-D03, C02-D05, C02-D06A<br />
Force regulation, holding and braking</td>
<td>Motor-unit recruitment and firing, feedback and contraction during active length change; energy supply and calcium cycling support output. [51] [84] [92]</td>
<td>Distinct force–time demands for grip control, short holds or stair-descent braking.</td>
<td>Assess peak, stability, duration and braking separately; do not copy a peak-force verdict.</td>
</tr>
<tr class="odd">
<td>C02 Force Output Capacity<br />
C02-D04<br />
Force transmission</td>
<td>Tendon, extracellular matrix and skeletal connections transmit load; active force and passive structures interact. [4] [30] [31] [32]</td>
<td>Transmit force to the target during pushing, pulling, support or movement.</td>
<td>Require load-path, direction and output evidence; local contraction need not yield effective distal transmission.</td>
</tr>
<tr class="even">
<td>C03 Load-Bearing and Load-Tolerance Capacity<br />
C03-D01, C03-D02<br />
Body-weight and external-load support</td>
<td>Load distribution through bone, cartilage, collagen and tendon, active muscle support and tissue mechanics. [31] [32] [84] [90]</td>
<td>Standing or carrying at specified mass, posture and duration.</td>
<td>Separate load bearing, tissue risk, cost and assistance; one success does not establish maximum tolerance.</td>
</tr>
<tr class="odd">
<td>C03 Load-Bearing and Load-Tolerance Capacity<br />
C03-D03, C03-D04<br />
Repeated and cumulative load</td>
<td>Mechanical exposure, metabolic expenditure, cellular stress, inflammation and tissue remodeling vary across repeated exposure and recovery. [70] [78] [92]</td>
<td>Repeated carrying, work or exercise; cumulative exposure and intervals.</td>
<td>Require dose, post-load response and recovery series; a single exposure is not sufficient.</td>
</tr>
<tr class="even">
<td>C03 Load-Bearing and Load-Tolerance Capacity<br />
C03-D05<br />
Impact and rapid load</td>
<td>Tissue viscoelasticity, joint/tendon deformation, rapid motor recruitment and postural feedback distribute impact. [31] [32] [84] [85]</td>
<td>Controlled landing or rapid changes in load.</td>
<td>Specify speed, direction, surface and safety; no hazardous challenge to establish an upper limit.</td>
</tr>
<tr class="odd">
<td>C04 Postural and Balance Control Capacity<br />
C04-D01, C04-D02<br />
Postural establishment and maintenance</td>
<td>Vestibular, visual and proprioceptive input with brainstem/spinal networks coordinates muscle activity and support. [84] [85]</td>
<td>Establish and maintain support and center-of-mass control during sitting or standing.</td>
<td>Match support, vision, duration and assistance; stable standing is not total balance capacity.</td>
</tr>
<tr class="even">
<td>C04 Postural and Balance Control Capacity<br />
C04-D03, C04-D04, C04-D05<br />
Anticipatory, reactive and transition stability</td>
<td>Feedforward postural adjustment, sensory feedback, brainstem/cerebellar regulation and rapid muscle mechanics. [84] [85]</td>
<td>Sit-to-stand, turning and appropriate predictable/unpredictable perturbations.</td>
<td>Observe anticipation, recovery after perturbation and transition stability separately.</td>
</tr>
<tr class="odd">
<td>C05 Movement Organization and Coordination Capacity<br />
C05-D01, C05-D02, C05-D03<br />
Initiation, sequencing and timing</td>
<td>Cortical–basal ganglia–brainstem/spinal circuits select and initiate action; rhythm and motor-unit timing realize it. [84]</td>
<td>Walking, sequential manipulation or timed actions.</td>
<td>Record latency, sequence and timing separately; completion does not distinguish them.</td>
</tr>
<tr class="even">
<td>C05 Movement Organization and Coordination Capacity<br />
C05-D04, C05-D05<br />
Scaling, direction and multisegment coordination</td>
<td>Sensorimotor transformation, descending control, cerebellar regulation and multimuscle mechanics. [84] [85]</td>
<td>Reaching, bimanual tasks and hand–eye coordination.</td>
<td>Require target, trajectory, direction, accuracy and coordination evidence; atypical movement alone is not abnormal.</td>
</tr>
<tr class="odd">
<td>C05 Movement Organization and Coordination Capacity<br />
C05-D06A, C05-D07A, C05-D07B<br />
Correction, switching and termination</td>
<td>Error signals, sensory feedback and motor selection/inhibition circuits adjust or terminate motion. [84]</td>
<td>Correct errors, switch movement and stop in a controlled manner.</td>
<td>Observe response to errors, transitions and stopping conditions; one reaction time cannot determine all.</td>
</tr>
<tr class="even">
<td>C06 Sensory-Perceptual Information Integration Capacity<br />
C06-D01<br />
Interoceptive integration</td>
<td>Visceral mechano-/chemosensation, afferent pathways and brainstem/brain integration; humoral signals can contribute. [79] [84] [90]</td>
<td>Use internal bodily information to regulate current demands and behavior.</td>
<td>Separate detection, integration, experience and report; intensity is not integration capacity.</td>
</tr>
<tr class="odd">
<td>C06 Sensory-Perceptual Information Integration Capacity<br />
C06-D02, C06-D05A, C06-D05B<br />
Proprioceptive position, body schema and spatial orientation</td>
<td>Spindles, skin/joint receptors, vestibular hair cells and vision support body-position and spatial representations. [79] [84] [85]</td>
<td>Orientation, position sense, action planning and guidance.</td>
<td>Distinguish position/motion, body representation and spatial orientation; illusion does not localize a lesion.</td>
</tr>
<tr class="even">
<td>C06 Sensory-Perceptual Information Integration Capacity<br />
C06-D03, C06-D04, C06-D06, C06-D07<br />
Discrimination, integration, reweighting and updating</td>
<td>Receptor transduction, synaptic transmission and multisensory networks form/update information as cue reliability changes. [79] [80] [84] [85]</td>
<td>Discriminate stimuli, combine inputs and respond to changed conditions.</td>
<td>Require modality, stimulus, interference and reweighting evidence; receptor response is not person-level perception.</td>
</tr>
<tr class="odd">
<td>C07 Sustained Task Endurance Capacity<br />
C07<br />
Core-only item; no child entries</td>
<td>Muscle ATP turnover, neural drive, respiratory/circulatory transport, metabolism and regulation jointly support sustained performance. [25] [27] [90] [92]</td>
<td>Sustain work at specified intensity, duration, frequency and quality.</td>
<td>Observe duration/quality, load, cost and recovery; neither fatigue nor brief output is endurance.</td>
</tr>
<tr class="even">
<td>C08 Intake and Swallowing Protection Capacity<br />
C08-D01, C08-D02, C08-D03A<br />
Oral preparation, processing and bolus transport</td>
<td>Oral sensation, salivation, masticatory and tongue movement interact; bolus properties affect transport. [40] [86] [90]</td>
<td>Safely process food or liquid of specified texture and volume.</td>
<td>Observe each oral stage, texture and assistance; chewing does not establish pharyngeal safety.</td>
</tr>
<tr class="odd">
<td>C08 Intake and Swallowing Protection Capacity<br />
C08-D03B, C08-D04, C08-D05<br />
Pharyngeal transport, airway protection and respiratory coordination</td>
<td>Medullary swallowing circuits, afferent feedback, pharyngolaryngeal muscles and respiratory timing realize swallowing. [86] [90]</td>
<td>Bolus passage and airway protection for the specified intake demand.</td>
<td>Professional assessment distinguishes transport, airway events and respiratory timing; absence of reported cough does not exclude risk.</td>
</tr>
<tr class="even">
<td>C09 Elimination and Pelvic Floor Control Capacity<br />
C09-D01, C09-D02<br />
Elimination sensation and storage</td>
<td>Bladder or rectal filling, mechanosensory afference, smooth muscle and storage regulation; sites and processes differ. [87] [90]</td>
<td>Sense the requirement and store under appropriate conditions.</td>
<td>Distinguish urge, volume and storage; bladder evidence cannot substitute for bowel evidence.</td>
</tr>
<tr class="odd">
<td>C09 Elimination and Pelvic Floor Control Capacity<br />
C09-D03, C09-D04, C09-D05<br />
Continence, initiation and coordinated emptying</td>
<td>Brain–spinal–autonomic/somatic networks coordinate sphincters, pelvic floor and visceral muscles. [87] [90]</td>
<td>Maintain continence, initiate and complete elimination in suitable contexts.</td>
<td>Record output, control conditions and specialist evidence; incomplete-emptying sensation is not residual volume or incontinence.</td>
</tr>
<tr class="even">
<td>C10 Recovery and Adaptation Capacity<br />
C10-D01, C10-D04<br />
Acute and between-demand recovery</td>
<td>Substrate replenishment, ionic/fluid regulation, neuromuscular recovery and systemic change during rest. [90] [92]</td>
<td>Return to a specified usable state after one or repeated demands.</td>
<td>Require comparable conditions, recovery interval and next-task evidence; rest duration is not recovery.</td>
</tr>
<tr class="odd">
<td>C10 Recovery and Adaptation Capacity<br />
C10-D05, C10-D06<br />
Adaptation, retention and transfer</td>
<td>Gene expression, protein turnover, tissue remodeling and neural plasticity may support lasting change. [32] [70] [84] [90]</td>
<td>Develop, retain and transfer capacity after repeated exposure.</td>
<td>Compare long-term matched and transfer tasks; biomarkers or short-term gains do not establish retention/transfer.</td>
</tr>
<tr class="even">
<td>C10 Recovery and Adaptation Capacity<br />
C10-N01<br />
Tissue repair</td>
<td>Stage-specific inflammation, cell migration/proliferation, matrix deposition and remodeling. [70]</td>
<td>Restore tissue integrity and relevant function after damage.</td>
<td>Retain damage, stage, repair process, load outcome and risk; wound closure is not overall recovery.</td>
</tr>
<tr class="odd">
<td>C11 Cognitive and Executive Capacity<br />
C11-D01, C11-D02A, C11-D02B, C11-D03, C11-N01<br />
Comprehension, attention, working and longer-term memory</td>
<td>Neural transmission and synaptic plasticity with distributed networks support maintenance, selection, encoding and retrieval. [80] [84] [88]</td>
<td>Understand rules, sustain/divide attention and use current/prior information.</td>
<td>Specify task, sensory/language conditions and time; activation does not establish a cognitive capacity.</td>
</tr>
<tr class="even">
<td>C11 Cognitive and Executive Capacity<br />
C11-D04, C11-D05A, C11-D05B<br />
Planning, decision and problem solving</td>
<td>Prefrontal and distributed networks maintain goals and integrate rules and feedback. [84] [88]</td>
<td>Organize multistep activity, compare options and solve new problems.</td>
<td>Consider knowledge, opportunity, environment and choice; regional signals do not establish correct decisions.</td>
</tr>
<tr class="odd">
<td>C11 Cognitive and Executive Capacity<br />
C11-D06A, C11-D06B, C11-D07<br />
Inhibition, monitoring and cognitive switching</td>
<td>Cognitive-control networks regulate competing responses, goals and error feedback. [84] [88]</td>
<td>Inhibit irrelevant responses, monitor errors and switch rules or attention.</td>
<td>Use distinct matched tasks; slow performance is not absence of capacity.</td>
</tr>
<tr class="even">
<td>C12 Emotional and Behavioral Regulation Capacity<br />
C12-D01, C12-D02<br />
Emotion recognition and regulation</td>
<td>Bodily signals, attention, memory and neurocognitive regulation contribute to recognition and regulation. [84] [89]</td>
<td>Recognize and regulate emotions in meaningful contexts.</td>
<td>Distinguish experience, strategy, effect and choice; heart rate or one report cannot determine capacity.</td>
</tr>
<tr class="odd">
<td>C12 Emotional and Behavioral Regulation Capacity<br />
C12-D03, C12-D04, C12-D05, C12-D06, C12-N01<br />
Goal-directed activation, initiation, persistence, adjustment and termination</td>
<td>Goal/reward-related neural systems, cognitive control and bodily resource conditions contribute to action selection and maintenance. [84] [88] [89]</td>
<td>Initiate, persist, adjust or stop behavior under goals and permitted conditions.</td>
<td>Require opportunity, goals, choice and behavioral process; refusal is not incapacity.</td>
</tr>
<tr class="even">
<td>C13 Communication and Expression Capacity<br />
C13-D01, C13-D02, C13-D03<br />
Reception, comprehension and organization of messages</td>
<td>Auditory, visual or other sensory inputs are integrated with language and cognitive networks. [84] [88]</td>
<td>Receive, understand and organize messages.</td>
<td>Match language, modality and assistance; hearing or one language result is not total communication capacity.</td>
</tr>
<tr class="odd">
<td>C13 Communication and Expression Capacity<br />
C13-D04, C13-D05A, C13-D05B, C13-N01<br />
Multimodal expression, phonation, articulation and fluency/prosody</td>
<td>Respiratory airflow, vocal-fold vibration, articulatory movement and neural timing support speech; gesture/writing have distinct routes. [84] [90]</td>
<td>Express comprehensible information in the selected modality.</td>
<td>Evaluate voice, articulation, prosody and other modes separately; no voice does not mean no communication.</td>
</tr>
<tr class="even">
<td>C13 Communication and Expression Capacity<br />
C13-D06, C13-D07<br />
Interaction maintenance and clarification/repair</td>
<td>Multimodal perception, working memory, language organization and feedback support turn-taking and repair. [84] [88]</td>
<td>Maintain interaction and resolve misunderstandings.</td>
<td>Require actual interaction and partner feedback; one missing answer does not establish impairment.</td>
</tr>
<tr class="odd">
<td>C14 Homeostatic and Internal Physiological Regulation Capacity<br />
C14-D01, C14-D02, C14-D03<br />
Temperature, fluid/electrolyte and acid–base regulation</td>
<td>Thermal/osmotic sensing, neuroendocrine control, renal tubular transport, respiratory CO₂ elimination and buffering have distinct roles. [24] [41] [90]</td>
<td>Maintain relevant regulation under specified environment and internal load.</td>
<td>Assess dynamic variables, exposure, compensating processes and boundaries; one normal test is not reserve.</td>
</tr>
<tr class="even">
<td>C14 Homeostatic and Internal Physiological Regulation Capacity<br />
C14-D04, C14-D07<br />
Glucose/energy and nutritional availability</td>
<td>Beta-cell secretion, insulin signaling, tissue glucose transport and metabolism; digestion/absorption and hepatic handling. [40] [68] [69] [90]</td>
<td>Support energy and nutrient availability and regulation.</td>
<td>Separate intake, absorption, transport, storage and use; one glucose or intake value is not total capacity.</td>
</tr>
<tr class="odd">
<td>C14 Homeostatic and Internal Physiological Regulation Capacity<br />
C14-D05, C14-D06<br />
Respiratory exchange and circulatory transport</td>
<td>Alveolar–capillary exchange, ventilation/perfusion, hemoglobin transport, cardiac electromechanics and vascular regulation. [1] [49] [50] [90]</td>
<td>Support gas exchange and material delivery at specified activity or rest demands.</td>
<td>Interpret respiratory/circulatory variables, load and perfusion separately; CFTR epithelial mechanisms require intermediates and are not gas exchange.</td>
</tr>
<tr class="even">
<td>C15 Protection and Defense Regulation Capacity<br />
C15-D01, C15-D02, C15-D05, C15-D06<br />
Protection recruitment, scaling, pain regulation and downregulation</td>
<td>Nociceptive transduction, neuronal excitability, spinal/brain modulation, reflexes and protective behavior. [79] [84] [90]</td>
<td>Recruit, scale and terminate protection appropriate to a specified threat.</td>
<td>Response, pain experience and protective capacity are distinct; persistent or absent pain alone cannot determine capacity.</td>
</tr>
<tr class="odd">
<td>C15 Protection and Defense Regulation Capacity<br />
C15-D03<br />
Biological defense regulation</td>
<td>Receptor recognition, antigen presentation, phagocytosis, cytotoxicity, inflammatory mediators and immune regulation. [34] [35] [39] [98]</td>
<td>Control a specified biological threat while limiting host damage.</td>
<td>Require threat, immune process and host outcomes; greater effector activity need not benefit the host.</td>
</tr>
<tr class="even">
<td>C15 Protection and Defense Regulation Capacity<br />
C15-D04<br />
Hemostasis and damage control</td>
<td>Platelet adhesion/aggregation, coagulation reactions, fibrin formation and fibrinolysis interact. [81] [90]</td>
<td>Control bleeding under injury conditions while limiting inappropriate clotting.</td>
<td>Use scoped professional evidence for bleeding/thrombotic risk; one coagulation measure is not total safety.</td>
</tr>
<tr class="odd">
<td>C16 Consciousness, Sleep–Wake and Arousal Regulation Capacity<br />
C16-D01, C16-D02, C16-D03<br />
Circadian phase, sleep initiation and maintenance</td>
<td>Clock-gene feedback, central/peripheral rhythms, sleep pressure and arousal networks interact. [42] [91]</td>
<td>Establish appropriate sleep and phase under specified timing and environment.</td>
<td>Separate phase, latency, continuity and experience; duration alone is insufficient.</td>
</tr>
<tr class="even">
<td>C16 Consciousness, Sleep–Wake and Arousal Regulation Capacity<br />
C16-D04, C16-D05<br />
Wakefulness/arousal and conscious awareness</td>
<td>Brainstem, hypothalamic and other arousal networks interact with cortical activity and bodily state. [84] [91]</td>
<td>Maintain wakefulness and available awareness under suitable conditions.</td>
<td>Distinguish arousal, awareness and reportability; lack of response alone is not unconsciousness.</td>
</tr>
<tr class="odd">
<td>C17 Sexual and Reproductive Function Capacity<br />
C17-D01, C17-D02, C17-D03<br />
Sexual response, reproductive cycle and fertility potential</td>
<td>Neurovascular/endocrine responses, hypothalamic–pituitary–gonadal regulation, gametogenesis and relevant tissue processes. [43] [90]</td>
<td>Sexual and reproductive demands applicable to life stage and choice.</td>
<td>Experience, cycle, gamete and conception evidence have separate scope; inapplicability or choice is not deficit.</td>
</tr>
<tr class="even">
<td>C17 Sexual and Reproductive Function Capacity<br />
C17-D04, C17-D05, C17-D06<br />
Pregnancy support, parturition and lactation</td>
<td>Maternal–placental–fetal exchange, endocrine regulation, uterine contraction and mammary secretion/ejection have distinct roles. [43] [44] [90]</td>
<td>Support applicable pregnancy, childbirth and lactation demands separately.</td>
<td>Specify maternal/fetal bearer and stage; one outcome cannot proxy other capacities; specialist safety remains independent.</td>
</tr>
<tr class="odd">
<td>C18 Growth and Developmental Maturation Capacity<br />
C18-D01, C18-D02<br />
Somatic growth and biological maturation</td>
<td>Gene expression, proliferation/differentiation, tissue formation and nutrition/GH–IGF signaling interact. [36] [44] [90]</td>
<td>Support growth and maturation at the applicable life stage.</td>
<td>Use age, stage and longitudinal growth/maturation evidence; adult growth demands may not apply, and height or one hormone is not potential.</td>
</tr>
</tbody>
</table>

Coverage check: the 104 specific codes and C07 core-only entry each occur once in Table B1; all 18 cores have routes. A one-time index assignment does not make these the unique mechanisms; alternative paths may be added without changing codes. The denominator does not include every known or unknown molecule, cell or interaction.

Table B2. Three discriminating questions with shared mechanism knowledge (constructed settings)

| **Shared available knowledge**                                                 | **Changed condition or evidence**                                                                                                                                        | **Warranted conclusion and boundary**                                                                                                              |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Candidate ΔF508 CFTR processing/membrane-localization mechanisms (MBC \[15\]). | Both cases share this general knowledge; only A has current evidence in a specified epithelial preparation. Neither person’s actual gas exchange or defense is measured. | Retain A’s scoped local realization evidence; C14-D05 and C15-D03 remain unresolved in both persons. Membrane abundance does not determine either. |
| Same neuromuscular/load-bearing mechanism background.                          | One person has evidence for a specified short walk; duration is increased, or external support is added to the original task.                                            | Recompare the changed demand; assistance may improve feasibility without demonstrating C07 or C03 recovery.                                        |
| Same background knowledge of remodeling and proliferation.                     | Ordinary wound repair and malignant proliferation have different bearers, regulation and tissue consequences.                                                            | C10-N01 and C15-D03 require host-level evidence; increased local proliferation is not improved human function.                                     |

## Appendix C. External resource versions, coverage denominators and intake status

The ledger distinguishes D (directory or release metadata inspected), I (listed identifiers/relations checked), and P (fixed file or item-level mapping pending). D and I do not constitute personal capacity evidence; a resource may have all three statuses. Full mapping must retain file URI, release, SHA-256, inclusion filters, identifier/term version, semantic/evidence type and review decision. Additions, withdrawals and changes trigger review of affected relations only.

Table C1. Independent resource intake register and actual coverage

| **Resource**                                                            | **Locatable source**                                                                                                    | **Coverage and pending denominator**                                                                                                                                      | **Semantic boundary**                                                                                          |
|-------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Reactome \[71\] \[97\]                                                  | Human top-level directory (4 Dec 2026); release site displays release 98.                                               | D: 29/29 top-level paths in A8. P: release-98 file not verified; enumerate human descendant events, reactions and participants separately.                                | Pathways are scope entries; disease and drug ADME retain native roles.                                         |
| GO MF \[10\] \[65\] \[74\] \[93\]                                       | Archive 2025-06-01 located as a reproducible target; current GO:0005254 checked.                                        | D/I: molecular activity type and example. P: fixed ontology and human annotations; nonobsolete MF classes and eligible human annotations use separate denominators.       | Activity type is not capacity instance; missing annotation is not absence.                                     |
| GO BP, CC and GO-CAM \[2\] \[10\] \[65\] \[93\]                         | Same archive directory; GO-CAM requires its model release and ID.                                                       | D: BP is process; CC is component/location. P: enumerate nonobsolete BP, CC, human annotations and designated GO-CAM models separately.                                   | Retain process, location and activity-network types; no automatic personal capacity conversion.                |
| Cell Ontology \[94\] \[98\] \[99\]                                      | Release 2026-11-13 listed by Ontobee; separate class pages in C2.                                                       | D/I: three classes and selected capable-of relations. P: obtain fixed CL product; separate imports and native nonobsolete cell types, screen human applicability.         | Type-level capability does not establish cell identity or realization.                                         |
| ENCODE / SCREEN \[19\] \[95\]                                           | Select Registry V2 (2019, human hg38) matching the cited publication; directory lists subsequent versions including V3. | D: version and object-type review. P: fixed V2 cCRE files, genome assembly, cell/tissue type, assay and candidate/validated status.                                       | A cCRE is candidate regulatory information, not an individual expression/capacity change.                      |
| Rhea \[76\] \[96\]                                                      | Official reaction browser and release archive; no fixed reaction file obtained.                                         | D: reaction, participant, direction, protein and GO routes. P: select a release; count eligible human-relevant reactions, directions and participant mappings separately. | Equation/enzyme annotation is not individual flux; retain unclassified and unknown applicability.              |
| NCBI Gene, UniProt, SO, ChEBI \[23\] \[26\] \[67\] \[72\] \[73\] \[75\] | CFTR records inspected; gene, protein, sequence and chemical identities registered separately.                          | I: CFTR Gene 1080, P13569, GO:0005254; P: fixed entry/sequence releases and eligible human-object files, reconciled by type.                                              | Identity and annotation are not an actual process; do not merge gene, protein form, compartment and condition. |

Table C2. Minimal cross-scale examples with checked cell/activity identifiers

| **Source object and native type**                                                                                | **Proposed registration route**                                                                                                  | **Claim not directly warranted**                                                                        |
|------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| CL:0000235 macrophage; class record includes capable-of phagocytosis and antigen processing/presentation. \[98\] | B13; routes around A17/A18; connect phagocytic process to C15-D03 host defense question.                                         | Does not establish actual phagocytosis, adequate individual immunity or current etiology.               |
| CL:0000182 hepatocyte; cell type. \[99\]                                                                         | B08/B15/B16; connect metabolic and A48 xenobiotic transformation processes; specify enzymes, substrates and reactions.           | Type does not establish individual metabolism, drug clearance or C14-D07.                               |
| CL:0000540 neuron; class record relates to nerve-impulse transmission. \[99\]                                    | B09; A44 terminal release and related routes require subtype, site and process; locate mechanisms relevant to C05/C06 questions. | Neuron type does not establish a particular sensation, movement or cognitive state.                     |
| GO:0005254 chloride channel activity; GO MF type; CFTR records in Section 9. \[72\] \[73\] \[74\]                | B06; realization-activity type for A06; register localization, gradient, channel state and epithelial transport separately.      | GO activity or gene presence does not establish actual conductance or person-level respiration/defense. |

The checked web records in C1–C2 must be reconciled against the identified release files before batch ingestion. A release is not marked mapped when its fixed file has not been reviewed item by item. The contribution is a source-specific review denominator and finite examples, not full GO, CL, ENCODE or Rhea ingestion.

## Materials and declarations

The article reports targeted literature analysis and an original semantic synthesis. It contains no new participant dataset, animal experiment or fitted prediction results. The specifications, relations and appendix are methodological outputs proposed in this article, not a released UOHF production database or complete microscopic ontology. The Chinese and English manuscripts are language editions of the same study, not independent studies.

The author originated UOHF/HFWM and is affiliated with MoveTips Technology (Beijing) Co., Ltd., which develops related ontology, software, training and service assets. Citations preserve the scientific content of the source publications and do not imply endorsement of the present framework by their institutions.

Manuscript preparation: AI-assisted tools were used in literature navigation, drafting, translation and formatting of this manuscript. These tools are not authors; the named author retains responsibility for confirming the arguments, references and submission version.

Data availability: No new individual or experimental dataset was generated. The methods, representative entries and bounded directory crosswalk are provided in the text and appendices. The source materials are identified by references and persistent identifiers where available. Appendices B and C contain the person-capacity index and finite resource crosswalk; no full external mapping dataset is claimed.

## References

\[1\] Hunter PJ, Borg TK. Integration from proteins to organs: the Physiome Project. Nature Reviews Molecular Cell Biology. 2003;4(3):237–243. doi:10.1038/nrm1054. [<u>https://doi.org/10.1038/nrm1054</u>](https://doi.org/10.1038/nrm1054)

\[2\] Thomas PD, Hill DP, Mi H, et al. Gene Ontology Causal Activity Modeling (GO-CAM) moves beyond GO annotations to structured descriptions of biological functions and systems. Nature Genetics. 2019;51(10):1429–1433. doi:10.1038/s41588-019-0500-1. [<u>https://doi.org/10.1038/s41588-019-0500-1</u>](https://doi.org/10.1038/s41588-019-0500-1)

\[3\] Hoehndorf R, Ngonga Ngomo AC, Kelso J. Applying the functional abnormality ontology pattern to anatomical functions. Journal of Biomedical Semantics. 2010;1:4. doi:10.1186/2041-1480-1-4. [<u>https://doi.org/10.1186/2041-1480-1-4</u>](https://doi.org/10.1186/2041-1480-1-4)

\[4\] de Bono B, Grenon P, Baldock R, Hunter P. Functional tissue units and their primary tissue motifs in multi-scale physiology. Journal of Biomedical Semantics. 2013;4:22. doi:10.1186/2041-1480-4-22. [<u>https://doi.org/10.1186/2041-1480-4-22</u>](https://doi.org/10.1186/2041-1480-4-22)

\[5\] Che L. UOHF Definition 2.1: Unified Ontology of Human Function. Nomenclature revision 2.1.1. 28 July 2026. Author preprint; supplied manuscript and author repository. [<u>https://github.com/dlehche/Unified-Ontology-Of-Human-Function</u>](https://github.com/dlehche/Unified-Ontology-Of-Human-Function)

\[6\] Che L. The UOHF Human Function Capacity System, Version 1.0: Unified Definitions of 18 Core and 104 Specific Human Functional Capacities. 17 August 2026. Author-repository preprint; supplied source manuscript. Author-reported DOI: 10.5281/zenodo.21975100. <https://github.com/dlehche/Unified-Ontology-Of-Human-Function/blob/main/papers/capacity-system/README.md>

\[7\] Che L. Human Function: A Unified Framework for Understanding Biological Mechanisms and Disease Across Scales. 2026. Supplied author manuscript.

\[8\] Che L. Human-Function Relations as Necessary Conditions for Whole-Person Judgment: Task–Mechanism Mapping, Evidence-Constrained Inference and Longitudinal Revision. Version 1.3. 23 October 2026. Author preprint; supplied manuscript. [<u>https://github.com/dlehche/Unified-Ontology-Of-Human-Function</u>](https://github.com/dlehche/Unified-Ontology-Of-Human-Function)

\[9\] Arp R, Smith B, Spear AD. Building Ontologies with Basic Formal Ontology. Cambridge, MA: MIT Press; 2015. doi:10.7551/mitpress/9780262527811.001.0001. [<u>https://doi.org/10.7551/mitpress/9780262527811.001.0001</u>](https://doi.org/10.7551/mitpress/9780262527811.001.0001)

\[10\] Gene Ontology Consortium. Gene Ontology overview. Official documentation. Accessed 4 December 2026. [<u>https://www.geneontology.org/docs/ontology-documentation/</u>](https://www.geneontology.org/docs/ontology-documentation/)

\[11\] Thomas PD. The Gene Ontology and the Meaning of Biological Function. Methods in Molecular Biology. 2017;1446:15–24. doi:10.1007/978-1-4939-3743-1_2. [<u>https://doi.org/10.1007/978-1-4939-3743-1_2</u>](https://doi.org/10.1007/978-1-4939-3743-1_2)

\[12\] Edelman GM, Gally JA. Degeneracy and complexity in biological systems. Proceedings of the National Academy of Sciences of the USA. 2001;98(24):13763–13768. doi:10.1073/pnas.231499798. [<u>https://doi.org/10.1073/pnas.231499798</u>](https://doi.org/10.1073/pnas.231499798)

\[13\] Alberts B, Johnson A, Lewis J, et al. How Cells Read the Genome: From DNA to Protein. In: Molecular Biology of the Cell. 4th ed. New York: Garland Science; 2002. Chapter 6. [<u>https://www.ncbi.nlm.nih.gov/books/NBK21050/</u>](https://www.ncbi.nlm.nih.gov/books/NBK21050/)

\[14\] Cheng SH, Gregory RJ, Marshall J, et al. Defective intracellular transport and processing of CFTR is the molecular basis of most cystic fibrosis. Cell. 1990;63(4):827–834. doi:10.1016/0092-8674(90)90148-8. [<u>https://doi.org/10.1016/0092-8674(90)90148-8</u>](https://doi.org/10.1016/0092-8674(90)90148-8)

\[15\] Hansen J, Meretzky D, Woldesenbet S, Stolovitzky G, Iyengar R. A flexible ontology for inference of emergent whole cell function from relationships between subcellular processes. Scientific Reports. 2017;7:17689. doi:10.1038/s41598-017-16627-4. <https://doi.org/10.1038/s41598-017-16627-4>

\[16\] Reactome contributors. DNA Replication. Homo sapiens pathway R-HSA-69306. Official curated pathway record. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-69306>

\[17\] Reactome contributors. DNA Repair. Homo sapiens pathway R-HSA-73894. Official curated pathway record. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-73894>

\[18\] Reactome contributors. Cell Cycle. Homo sapiens pathway R-HSA-1640170. Official curated pathway record, including cell-cycle checkpoint pathways. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-1640170>

\[19\] ENCODE Project Consortium; Moore JE, Purcaro MJ, Pratt HE, et al. Expanded encyclopaedias of DNA elements in the human and mouse genomes. Nature. 2020;583(7818):699–710. doi:10.1038/s41586-020-2493-4. <https://doi.org/10.1038/s41586-020-2493-4>

\[20\] Reactome contributors. mRNA Splicing. Homo sapiens pathway R-HSA-72172. Official curated pathway record. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-72172>

\[21\] Reactome contributors. Post-transcriptional silencing by small RNAs. Homo sapiens pathway R-HSA-426496. Official curated pathway record. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-426496>

\[22\] Reactome contributors. Antigen processing: Ubiquitination & Proteasome degradation. Homo sapiens pathway R-HSA-983168. Official curated pathway record. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-983168>

\[23\] UniProt Consortium. UniProtKB \[official help documentation\]. Accessed 4 December 2026. <https://www.uniprot.org/help/uniprotkb>

\[24\] Alberts B, Johnson A, Lewis J, et al. Principles of Membrane Transport. In: Molecular Biology of the Cell. 4th ed. New York: Garland Science; 2002. [<u>https://www.ncbi.nlm.nih.gov/books/NBK26815/</u>](https://www.ncbi.nlm.nih.gov/books/NBK26815/)

\[25\] Alberts B, Johnson A, Lewis J, et al. The Mitochondrion. In: Molecular Biology of the Cell. 4th ed. New York: Garland Science; 2002. [<u>https://www.ncbi.nlm.nih.gov/books/NBK26894/</u>](https://www.ncbi.nlm.nih.gov/books/NBK26894/)

\[26\] EMBL-EBI. ChEBI: Chemical Entities of Biological Interest \[official database description\]. Accessed 4 December 2026. <https://www.ebi.ac.uk/chebi>

\[27\] Reactome. Metabolism. Homo sapiens pathway R-HSA-1430728 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-1430728>

\[28\] Reactome. Organelle biogenesis and maintenance. Homo sapiens pathway R-HSA-1852241 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-1852241>

\[29\] Reactome. Autophagy. Homo sapiens pathway R-HSA-9612973 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-9612973>

\[30\] Alberts B, Johnson A, Lewis J, et al. Cell–Cell Adhesion. In: Molecular Biology of the Cell. 4th ed. New York: Garland Science; 2002. [<u>https://www.ncbi.nlm.nih.gov/books/NBK26937/</u>](https://www.ncbi.nlm.nih.gov/books/NBK26937/)

\[31\] Cook DL, Neal ML, Bookstein FL, Gennari JH. Ontology of physics for biology: representing physical dependencies as a basis for biological processes. Journal of Biomedical Semantics. 2013;4:41. doi:10.1186/2041-1480-4-41. <https://doi.org/10.1186/2041-1480-4-41>

\[32\] Reactome. Extracellular matrix organization. Homo sapiens pathway R-HSA-1474244 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-1474244>

\[33\] Reactome. Cell-Cell communication. Homo sapiens pathway R-HSA-1500931 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-1500931>

\[34\] de Saint Basile G, Ménasché G, Fischer A. Molecular mechanisms of biogenesis and exocytosis of cytotoxic granules. Nature Reviews Immunology. 2010;10(8):568–579. doi:10.1038/nri2803. <https://pubmed.ncbi.nlm.nih.gov/20634814/>

\[35\] Flannagan RS, Jaumouillé V, Grinstein S. The Cell Biology of Phagocytosis. Annual Review of Pathology: Mechanisms of Disease. 2012;7:61–98. doi:10.1146/annurev-pathol-011811-132445. <https://www.annualreviews.org/content/journals/10.1146/annurev-pathol-011811-132445>

\[36\] Morrison SJ, Spradling AC. Stem Cells and Niches: Mechanisms That Promote Stem Cell Maintenance throughout Life. Cell. 2008;132(4):598–611. doi:10.1016/j.cell.2008.01.038. <https://pmc.ncbi.nlm.nih.gov/articles/PMC4505728/>

\[37\] Galluzzi L, Vitale I, Aaronson SA, et al. Molecular mechanisms of cell death: recommendations of the Nomenclature Committee on Cell Death 2018. Cell Death & Differentiation. 2018;25(3):486–541. doi:10.1038/s41418-017-0012-4. <https://doi.org/10.1038/s41418-017-0012-4>

\[38\] Reactome. Cellular Senescence. Homo sapiens pathway R-HSA-2559583 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-2559583>

\[39\] Reactome. Immune System. Homo sapiens pathway R-HSA-168256 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-168256>

\[40\] Reactome. Digestion and absorption. Homo sapiens pathway R-HSA-8963743 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-8963743>

\[41\] National Institute of Diabetes and Digestive and Kidney Diseases. Your Kidneys & How They Work \[official physiological overview\]. Accessed 4 December 2026. <https://www.niddk.nih.gov/health-information/kidney-disease/kidneys-how-they-work>

\[42\] Reactome. Regulation of the circadian clock. Homo sapiens pathway R-HSA-9859713 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-9859713>

\[43\] Reactome. Reproduction. Homo sapiens pathway R-HSA-1474165 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-1474165>

\[44\] Reactome. Developmental Biology. Homo sapiens pathway R-HSA-1266738 \[knowledgebase record\]. Accessed 4 December 2026. <https://reactome.org/content/detail/R-HSA-1266738>

\[45\] Noble D. A theory of biological relativity: no privileged level of causation. Interface Focus. 2012;2(1):55–64. doi:10.1098/rsfs.2011.0067. [<u>https://doi.org/10.1098/rsfs.2011.0067</u>](https://doi.org/10.1098/rsfs.2011.0067)

\[46\] OBO Relation Ontology contributors. Relation Ontology: reference guide \[official documentation\]. Accessed 4 December 2026. <https://oborel.github.io/obo-relations/>

\[47\] Gene Ontology Consortium. Relations in the Gene Ontology \[official documentation\]. Accessed 4 December 2026. <https://geneontology.org/docs/ontology-relations/>

\[48\] Gennari JH, Neal ML, Galdzicki M, Cook DL. Multiple ontologies in action: composite annotations for biosimulation models. Journal of Biomedical Informatics. 2011;44(1):146–154. doi:10.1016/j.jbi.2010.06.007. <https://doi.org/10.1016/j.jbi.2010.06.007>

\[49\] Van Goor F, Hadida S, Grootenhuis PDJ, et al. Rescue of CF airway epithelial cell function in vitro by a CFTR potentiator, VX-770. Proceedings of the National Academy of Sciences of the USA. 2009;106(44):18825–18830. doi:10.1073/pnas.0904709106. [<u>https://doi.org/10.1073/pnas.0904709106</u>](https://doi.org/10.1073/pnas.0904709106)

\[50\] Ramsey BW, Davies J, McElvaney NG, et al. A CFTR potentiator in patients with cystic fibrosis and the G551D mutation. New England Journal of Medicine. 2011;365(18):1663–1672. doi:10.1056/NEJMoa1105185. [<u>https://doi.org/10.1056/NEJMoa1105185</u>](https://doi.org/10.1056/NEJMoa1105185)

\[51\] Kabashima Y, Ogawa H, Nakajima R, Toyoshima C. What ATP binding does to the Ca2+ pump and how nonproductive phosphoryl transfer is prevented in the absence of Ca2+. Proceedings of the National Academy of Sciences of the USA. 2020;117(31):18448–18458. doi:10.1073/pnas.2006027117. [<u>https://doi.org/10.1073/pnas.2006027117</u>](https://doi.org/10.1073/pnas.2006027117)

\[52\] Hanahan D. Hallmarks of Cancer: New Dimensions. Cancer Discovery. 2022;12(1):31–46. doi:10.1158/2159-8290.CD-21-1059. [<u>https://doi.org/10.1158/2159-8290.CD-21-1059</u>](https://doi.org/10.1158/2159-8290.CD-21-1059)

\[53\] Aktipis CA, Boddy AM, Jansen G, et al. Cancer across the tree of life: cooperation and cheating in multicellularity. Philosophical Transactions of the Royal Society B: Biological Sciences. 2015;370:20140219. doi:10.1098/rstb.2014.0219. [<u>https://doi.org/10.1098/rstb.2014.0219</u>](https://doi.org/10.1098/rstb.2014.0219)

\[54\] Matentzoglu N, Balhoff JP, Bello SM, et al. A Simple Standard for Sharing Ontological Mappings (SSSOM). Database. 2022;2022:baac035. doi:10.1093/database/baac035. [<u>https://doi.org/10.1093/database/baac035</u>](https://doi.org/10.1093/database/baac035)

\[55\] World Health Organization. Towards a Common Language for Functioning, Disability and Health: ICF. Geneva: World Health Organization; 2002. WHO/EIP/GPE/CAS/01.3. <https://www.who.int/docs/default-source/classification/icf/icfbeginnersguide.pdf>

\[56\] Milacic M, Beavers D, Conley P, et al. The Reactome Pathway Knowledgebase 2024. Nucleic Acids Research. 2024;52(D1):D672–D678. doi:10.1093/nar/gkad1025. [<u>https://doi.org/10.1093/nar/gkad1025</u>](https://doi.org/10.1093/nar/gkad1025)

\[57\] Meehan TF, Masci AM, Abdulla A, et al. Logical development of the cell ontology. BMC Bioinformatics. 2011;12:6. doi:10.1186/1471-2105-12-6. [<u>https://doi.org/10.1186/1471-2105-12-6</u>](https://doi.org/10.1186/1471-2105-12-6)

\[58\] Mungall CJ, Torniai C, Gkoutos GV, Lewis SE, Haendel MA. Uberon, an integrative multi-species anatomy ontology. Genome Biology. 2012;13:R5. doi:10.1186/gb-2012-13-1-r5. [<u>https://doi.org/10.1186/gb-2012-13-1-r5</u>](https://doi.org/10.1186/gb-2012-13-1-r5)

\[59\] Gargano MA, Matentzoglu N, Coleman B, et al. The Human Phenotype Ontology in 2024: phenotypes around the world. Nucleic Acids Research. 2024;52(D1):D1333–D1346. doi:10.1093/nar/gkad1005. [<u>https://doi.org/10.1093/nar/gkad1005</u>](https://doi.org/10.1093/nar/gkad1005)

\[60\] Kuang SY. A five-domain functional framework for integrative physiology: a coherent and operational approach to whole-body function. Frontiers in Physiology. 2026;17:1771189. doi:10.3389/fphys.2026.1771189. [<u>https://doi.org/10.3389/fphys.2026.1771189</u>](https://doi.org/10.3389/fphys.2026.1771189)

\[61\] Röhl J, Jansen L. Representing dispositions. Journal of Biomedical Semantics. 2011;2(Suppl 4):S4. doi:10.1186/2041-1480-2-S4-S4. <https://doi.org/10.1186/2041-1480-2-S4-S4>

\[62\] Beverley J, Limbaugh D, Merrell E, Koch PM, Smith B. Capabilities: An Ontology. CEUR Workshop Proceedings. 2024;3882. Proceedings of the Joint Ontology Workshops 2024. <https://ceur-ws.org/Vol-3882/ontocom-2.pdf>

\[63\] Reactome. Data Model \[official documentation\]. Accessed 4 December 2026. <https://reactome.org/documentation/data-model>

\[64\] Regev A, Teichmann SA, Lander ES, et al.; Human Cell Atlas Meeting Participants. The Human Cell Atlas. eLife. 2017;6:e27041. doi:10.7554/eLife.27041. <https://elifesciences.org/articles/27041>

\[65\] Gene Ontology Consortium. Introduction to GO annotations \[official documentation\]. Accessed 4 December 2026. <https://www.geneontology.org/docs/go-annotations/>

\[66\] Reactome. Explain the identifiers associated with entities and events \[official FAQ\]. Accessed 4 December 2026. <https://reactome.org/documentation/faq/37-general-website/201-identifiers>

\[67\] UniProt Consortium. Entry history \[official help documentation\]. Accessed 4 December 2026. <https://www.uniprot.org/help/entry_history>

\[68\] Rorsman P, Ashcroft FM. Pancreatic β-Cell Electrical Activity and Insulin Secretion: Of Mice and Men. Physiological Reviews. 2018;98(1):117–214. doi:10.1152/physrev.00008.2017. <https://journals.physiology.org/doi/10.1152/physrev.00008.2017>

\[69\] Piccinini F, Bergman RN. The Measurement of Insulin Clearance. Diabetes Care. 2020;43(9):2296–2302. doi:10.2337/dc20-0750. <https://pubmed.ncbi.nlm.nih.gov/32910777/>

\[70\] Gurtner GC, Werner S, Barrandon Y, Longaker MT. Wound repair and regeneration. Nature. 2008;453(7193):314–321. doi:10.1038/nature07039. <https://pubmed.ncbi.nlm.nih.gov/18480812/>

\[71\] Reactome. TopLevelPathway: Homo sapiens entries \[official pathway directory\]. Accessed 4 December 2026. https://reactome.org/content/schema/objects/TopLevelPathway

\[72\] National Center for Biotechnology Information. CFTR, Gene ID 1080, Homo sapiens \[Gene record\]. Accessed 4 December 2026. https://www.ncbi.nlm.nih.gov/gene/1080

\[73\] UniProt Consortium. CFTR_HUMAN, UniProtKB P13569 \[reviewed protein entry\]. Accessed 4 December 2026. https://www.uniprot.org/uniprotkb/P13569/entry

\[74\] Gene Ontology Consortium. GO:0005254, chloride channel activity \[term record\]. Accessed 4 December 2026. https://amigo.geneontology.org/amigo/term/GO%3A0005254

\[75\] Eilbeck K, Lewis SE, Mungall CJ, et al. The Sequence Ontology: a tool for the unification of genome annotations. Genome Biology. 2005;6:R44. doi:10.1186/gb-2005-6-5-r44. https://doi.org/10.1186/gb-2005-6-5-r44

\[76\] Rhea. Reaction curation \[official documentation\]. Accessed 4 December 2026. https://www.rhea-db.org/help/reaction-curation

\[77\] Reactome. Chromatin organization. Homo sapiens pathway R-HSA-4839726. Accessed 4 December 2026. https://reactome.org/content/detail/R-HSA-4839726

\[78\] Reactome. Cellular responses to stimuli. Homo sapiens pathway R-HSA-8953897. Accessed 4 December 2026. https://reactome.org/content/detail/R-HSA-8953897

\[79\] Reactome. Sensory Perception. Homo sapiens pathway R-HSA-9709957. Accessed 4 December 2026. https://reactome.org/content/detail/R-HSA-9709957

\[80\] Reactome. Neuronal System. Homo sapiens pathway R-HSA-112316. Accessed 4 December 2026. https://reactome.org/content/detail/R-HSA-112316

\[81\] Reactome. Hemostasis. Homo sapiens pathway R-HSA-109582. Accessed 4 December 2026. https://reactome.org/content/detail/R-HSA-109582

\[82\] Reactome. Drug ADME. Homo sapiens pathway R-HSA-9748784. Accessed 4 December 2026. https://reactome.org/content/detail/R-HSA-9748784

\[83\] Che L. Human Function World Model: Computational Architecture, Capacity and Engagement Standards. 30 September 2026. Author-supplied design draft; Appendix A, capacity-code register. (Chinese: 人体功能世界模型计算架构、能力标准与调用标准.)

\[84\] Purves D, Augustine GJ, Fitzpatrick D, et al., editors. Neuroscience. 5th ed. Sunderland, MA: Sinauer Associates; 2012. NLM catalogue 101574929. https://www.ncbi.nlm.nih.gov/nlmcatalog/101574929

\[85\] Proske U, Gandevia SC. The proprioceptive senses: their roles in signaling body shape, body position and movement, and muscle force. Physiol Rev. 2012;92(4):1651–1697. doi:10.1152/physrev.00048.2011. https://pubmed.ncbi.nlm.nih.gov/23073629/

\[86\] Jean A. Brain stem control of swallowing: neuronal network and cellular mechanisms. Physiol Rev. 2001;81(2):929–969. doi:10.1152/physrev.2001.81.2.929. https://pubmed.ncbi.nlm.nih.gov/11274347/

\[87\] de Groat WC, Griffiths D, Yoshimura N. Neural control of the lower urinary tract. Compr Physiol. 2015;5(1):327–396. doi:10.1002/cphy.c130056. https://pubmed.ncbi.nlm.nih.gov/25589273/

\[88\] Miller EK, Cohen JD. An integrative theory of prefrontal cortex function. Annu Rev Neurosci. 2001;24:167–202. doi:10.1146/annurev.neuro.24.1.167. https://pubmed.ncbi.nlm.nih.gov/11283309/

\[89\] Ochsner KN, Gross JJ. The cognitive control of emotion. Trends Cogn Sci. 2005;9(5):242–249. doi:10.1016/j.tics.2005.03.010. https://pubmed.ncbi.nlm.nih.gov/15866151/

\[90\] Hall JE, Hall ME. Guyton and Hall Textbook of Medical Physiology. 14th ed. Philadelphia: Elsevier; 2021. Bibliographic and contents record: https://catalog.library.tamu.edu/Record/in00004523177/TOC

\[91\] Saper CB, Fuller PM, Pedersen NP, Lu J, Scammell TE. Sleep state switching. Neuron. 2010;68(6):1023–1042. doi:10.1016/j.neuron.2010.11.032. https://pubmed.ncbi.nlm.nih.gov/21172606/

\[92\] Enoka RM, Duchateau J. Translating Fatigue to Human Performance. Med Sci Sports Exerc. 2016;48(11):2228–2238. doi:10.1249/MSS.0000000000000929. https://pubmed.ncbi.nlm.nih.gov/27015386/

\[93\] Gene Ontology Consortium. GO Archive and release directory 2025-06-01 \[archive references\]. Accessed 4 December 2026. https://geneontology.org/docs/archives/ ; https://release.geneontology.org/2025-06-01/

\[94\] Cell Ontology contributors. Cell Ontology \[OBO Foundry resource; version record 2026-11-13 via Ontobee\]. Accessed 4 December 2026. https://obofoundry.org/ontology/cl.html ; https://ontobee.org/ontology/CL

\[95\] ENCODE Consortium. SCREEN: Versions of the Registry of candidate cis-regulatory elements (cCREs) \[official version directory\]. Accessed 4 December 2026. https://screen.encodeproject.org/index/cversions

\[96\] Rhea. Downloads and browsing of reactions \[official documentation\]. Accessed 4 December 2026. https://www.rhea-db.org/help/download ; https://www.rhea-db.org/help/browsing-rhea

\[97\] Reactome. Release 98 \[release announcement and release site\]. Accessed 4 December 2026. https://reactome.org/about/news/299-version-98-released ; https://release.reactome.org/

\[98\] Cell Ontology via EMBL-EBI Ontology Lookup Service. CL:0000235, macrophage \[class record\]. Accessed 4 December 2026. https://www.ebi.ac.uk/ols4/ontologies/cl/terms?obo_id=CL%3A0000235

\[99\] Cell Ontology via Mouse Genome Informatics and AmiGO. CL:0000182, hepatocyte; CL:0000540, neuron \[class records\]. Accessed 4 December 2026. https://www.informatics.jax.org/vocab/cell_ontology/CL%3A0000182 ; https://amigo.geneontology.org/amigo/term/CL%3A0000540
