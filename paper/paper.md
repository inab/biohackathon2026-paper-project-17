---
title: 'Bridging Literature and Practice: Tool Co-citation Networks from Publications and Registered Workflows'
title_short: 'BioHackEU26 #16: Bridging Literature and Practise'
tags:
  - bibliometrics
  - bio.tools
authors:
  - name: Alma Nilsson
    orcid: 0009-0004-8501-642X
    affiliation: 1
    role: Methodology, Formal analysis, Visualization, Software, Writing – original draft
  - name: Xenie Bobryšava
    orcid: 0009-0001-1389-5937
    affiliation: 2
  - name: Yojana Gadiya
    orcid: 0000-0002-7683-0452
    affiliation: 3
    role: Methodology, Formal analysis, Visualization, Software, Writing – original draft
  - name: Julian Uszkoreit
    orcid: 0000-0001-7522-4007
    affiliation: 4
    role: Methodology, Formal analysis, Visualization, Software, Writing – original draft
  - name: Juan Crisantos Perez Carrasco
    orcid: 0009-0007-3377-6787
    affiliation: 5
    role: Methodology, Formal analysis, Visualization, Software, Writing – original draft
  - name: Vedran Kasalica
    orcid: 0000-0002-0097-1056
    affiliation: 6
  - name: Magnus Palmblad
    orcid: 0000-0002-5865-8994
    affiliation: 7
    role: Methodology, Formal analysis, Visualization, Software, Writing – original draft
affiliations:
  - name: Uppsala University, Sweden
    index: 1
    ror: 048a87296
  - name: Masaryk University, Czechia
    index: 2
    ror: 02j46qs45
  - name: Enveda Therapeutics, Germany
    index: 3
    ror:
  - name: Ruhr University Bochum, Medical Faculty, Medical Bioinformatics, BochumD-44801, Germany
    index: 4
    ror: 04tsk2644
  - name: Barcelona Supercomputing Center, Plaça Eusebi Güell, 1-3, 08034 Barcelona, Spain
    index: 5
    ror: 05sd8tv96
  - name: Health-RI, Jaarbeursplein 6, 3521 AL, Utrecht, The Netherlands
    index: 6
    ror: 02xcmp898           
  - name: Leiden University Medical Center, Albinusdreef 2, 2333 ZA, Leiden, The Netherlands
    index: 7
    ror: 05xvt9f17
  - name: SciLifeLab, Sweden
    index: 1
    ror: 04ev03g22
date: 12 November 2026
cito-bibliography: paper.bib
event: BH26EU
biohackathon_name: "BioHackathon Europe 2026"
biohackathon_url:   "https://biohackathon-europe.org/"
biohackathon_location: "Barcelona, Spain, 2026"
group: Project 17
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/almanilsson/biohackathon2026-paper-project-17
# This is the short authors description that is used at the
# bottom of the generated paper (typically the first two authors):
authors_short: First Author \emph{et al.}
---


# Introduction

Research software tools, combined in computational workflows, are essential to modern, data-driven, life science. While resources such as InSoLito [extends:AguiloCastillo2022] provides a network of co-citations of papers associated with software tools, Galaxy [@citesForInformation:GalaxyCommunity2026] provides a tool recommender based on existing workflows, and Workflowmics [REF] explores new workflows based on annotations in bio.tools [usesDataFrom:Mendes2026], no effort have been so far been made to capture the order of tool citations and compare this with actual, directed, interoperability of tools in workflows. In this project, we bridged ordered citations from the Open Access literature in Europe PMC [usesDataFrom:Ison2016] with Galaxy, Nextflow [@citesForInformation:DiTommaso2017] and Snakemake [@citesForInformation:Molder2021] workflows, using research software annotated and associated with publications in bio.tools to predict tool interoperability from co-citations and visualize relationships between bioinformatics tools used in workflows, focusing on three main goals:

Goal 1:  Building directed graph of co-citations of papers associated with software tools in bio.tools. By analyzing the order in which publications associated with bio.tools entries are cited in open-access scientific articles, we infer potential relationships between tools. Unlike conventional undirected co-citation networks, the resulting graph captures citation order and distances, providing information about the sequence in which tools are likely used in computational analyses.

Goal 2: Comparing literature-derived relationships with computational workflows with the latter as ground-truth for the validation of the former. We explore tool dependencies and execution order from workflows deposited in WorkflowHub, including Galaxy and Nextflow workflows, as well as Nextflow workflows in nf-core, and Snakemake workflows from XXX (Julian), and compare these with relationships inferred from the literature. Specifically, we want to know how many co-citations, and with what distance between the citations in the publications, are needed to predict actual execution order in workflows.

Goal 3: Integrating directed tool relationships and visualize them in InSoLiTo. This requires a number of decisions on how to present directionality as well as source of the information shown, e.g. undirected co-citations from all literature, directed co-citations from Open Access subset of the literature, or actual workflows. This will enable users to explore not only which tools are frequently cited together, but also potential directional interoperability between them, providing a foundation for future applications such as software recommendation and automated workflow exploration [REF Workflowmics][REF Pubmetric].


# Methods

## Goal 1:  Building directed graph of co-citations of papers associated with software tools in bio.tools

Describe methodology here. How the literature was retrieved. Full set only (if we don't show the metabolomics and proteomics specifically). Link to Yojanas/Julians script in GitHub repo.

Network construction in Cytoscape?

Responsible: Yojana, Julian, Magnus?


## Goal 2: Comparing literature-derived relationships with computational workflows 

Describe methodology here. How the workflows were downloaded from the different sources, and tool edges edges constructed.

Responsible: Alma, Xenia, Julian

The nf-core community provides a collection of curated Nextflow workflows covering a wide range of bioinformatics applications. Nextflow represents workflows as collections of processes connected through channels that transfer data between them. Each process encapsulates a computational step, while workflow definitions specify how processes are invoked and connected.

The nf-core catalogue contained 160 workflows at the time of download (9 November 2026). For each workflow, we accessed its corresponding GitHub repository and downloaded the source files required for analysis. Fourteen workflows were archived and no longer actively maintained; these were retained to capture historical patterns of software integration. Two workflows were excluded because their repositories did not contain files compatible with our extraction method, resulting in a final dataset of 158 workflows.

We analysed the Nextflow scripts (main.nf and .nf files located in the workflows/, subworkflows/, and modules/ directories) obtained from these repositories to reconstruct process instances and their connections. Nextflow supports two workflow definition syntaxes: Domain Specific Language 1 (DSL1), the earlier syntax, and Domain Specific Language 2 (DSL2), which introduced a more modular approach to workflow organisation. For DSL2 workflows, we additionally collected module metadata (meta.yml) and software environment specifications (environment.yml). Archived workflows using DSL1 were processed with a separate parser to accommodate their different syntax and structure. As these workflows generally lack module metadata, software identification relied on container and Conda directives, as well as commands defined in process script blocks. Only text files were downloaded and analysed; none of the workflows were executed.

In Nextflow, a process represents an individual computational step, and each invocation of a process is referred to as a process instance. Each process instance was assigned to a software tool. For DSL2 workflows, tool identification followed a hierarchy based on module metadata (meta.yml), software packages specified in environment.yml, and, as a last resort, the module name.

Relationships between process instances were reconstructed from their inputs, outputs, and associated workflow information. We identified three types of relationships describing how software tools interact within a workflow:

- **Data flow:** An output produced by one process instance is passed as an input to another process instance.

- **Control/metadata relation:** Two process instances are linked through shared sample identifiers, execution results, or metadata, rather than through the direct transfer of an output file.

- **Parallel execution:** Two process instances consume the same input independently, without depending on each other's outputs or being connected by a dependency path, and can therefore execute independently within the same workflow run.

Each relationship was represented as a directed pair of software tools (A → B). Parallel relationships were recorded in both directions (A → B and B → A). Mutually exclusive process pairs, such as alternative alignment tools selected conditionally by a workflow parameter, were excluded.

Extracted software tools were mapped to the bio.tools registry to standardise their identification across workflows. For each tool, we collected available identifiers and references, including bio.tools identifiers, package names, DOIs, and homepage URLs.

Tools without an explicitly provided bio.tools identifier were searched in the registry using their exact names or DOIs. Generic command names (e.g. cat, find, and filter) and names describing computational operations (e.g. align and sort) were excluded from name-based matching. For composite names combining a software tool and an operation (e.g. star_align), the match was assigned to the underlying software tool (star) when a corresponding registry entry was available. For each successful match, we recorded the source used to establish the identifier, including module metadata, DOI, another identifier, homepage URL, or software name.

The extracted relationships were used to construct a directed software interaction network. Each node represented a unique software tool identified by a bio.tools identifier, and each edge represented an observed relationship between two tools within a workflow. Only relationships for which both participating tools had been successfully mapped to bio.tools were retained. Parallel relationships were represented by reciprocal directed edges. **TODO**: "paralel relationships were excluded from graph"???

Galaxy workflow RO-Crates (latest version) were downloaded through the WorkflowHub API, and their `.ga` files extracted. In each workflow, a directed edge (A → B) was recorded whenever the output of tool A was an input to tool B. Inputs and helper steps were skipped, and the tools on either side of them were connected directly. Each unique pair was counted once per workflow. Pairs crossing subworkflow boundaries (a step that is itself a workflow) were not captured. The extracted edges were checked by hand against the WorkflowHub diagrams of five workflows. ToolShed tool names were then mapped to bio.tools IDs by three methods, in order of confidence: (1) the Galaxy Codex (Galaxy Communities Dock) [usesDataFrom:Zierep2026GalaxyCodex], a community registry that links ToolShed tools to bio.tools; (2) an exact match of the tool name to a bio.tools ID; and (3) a match of the name prefix before the first underscore (e.g. samtools_view → samtools), excluding generic words such as "fasta" or "filter". Pairs with an unmapped tool, and pairs whose two tools mapped to the same ID, were removed. Each remaining edge was assigned the lower confidence of its two tools, and the analyses were repeated for edges with both tools mapped by (1), by (1) or (2), and for all edges.

The workflow edges of each source (Galaxy, Nextflow, nf-core) were used both separately and combined; for the combined set, the three edge sets were merged on bio.tools IDs. For each tool pair, the edges A → B and B → A were merged into one pair, oriented in its main workflow direction (the direction found in most workflows). The share of workflows containing the pair in that direction was then calculated, ranging from 0.5 (equally often in both directions) to 1 (always in the same direction). Pairs with a share above 0.70 were classified as directional, and the rest as directionless, for comparison with the directed co-citation graph.

## Goal 3: Integrating directed tool relationships and visualize them in InSoLiTo.

Responsible: Juancris

InSoLiTo (https://insolito.openebench.bsc.es) [@extends:AguiloCastillo2022] is a web application that shows a network of research software tools built from co-citations: two tools are linked when their publications appear together in the reference list of the same article. The data are stored in a Neo4j graph database, which the web application queries directly. Tools are identified by their bio.tools identifier.

We added two new types of directed relationships on top of the existing co-citation relationships, without changing them. The first, *citation order*, comes from the directed edge list of Goal 1, restricted to consecutive citations. Each direction of a tool pair is stored as its own relationship, with the number of articles that cite the tools in that order. The second, *registered workflows*, comes from the combined workflow edge list of Goal 2 (Galaxy, Nextflow and nf-core). It stores, for each source, the number of workflows that contain the directed edge between the two tools. Both edge lists were matched to InSoLiTo nodes by bio.tools identifier. Pairs with a tool that is not in InSoLiTo were skipped.

When the user searches for a tool or a topic, InSoLiTo first builds the co-citation network as before. It then retrieves the directed relationships, but only between the nodes already on screen, so they never add new nodes. A citation-order pair is shown only if the number of articles, adding up both directions, reaches a minimum that the user sets with a slider (logarithmic scale from 2 to 10,000; default 30). Registered workflows are shown without a minimum.

Each source of relationships is drawn as a separate layer that can be turned on and off from the legend: co-citation (grey, straight lines), citation order (blue) and registered workflows (orange). The colours come from a colour-blind-safe palette. The two directional layers are drawn as curves on opposite sides of the co-citation line, so the three layers do not overlap. Each direction of a pair is drawn as its own arrow. Its width (1 to 8 pixels, logarithmic scale) reflects the number of articles or workflows, relative to the other arrows of the same layer on screen. The position of the nodes is computed from the co-citation edges only, so turning the directional layers on or off does not move the nodes. Clicking an edge opens a panel with, for each layer, the numbers behind it: co-citations per year, articles in each direction, and workflows in each direction broken down by source.

# Results

## Goal 1:  Building directed graph of co-citations of papers associated with software tools in bio.tools

Describe results here. Numbers of papers, citations and co-citations of papers in bio.tools, how long it took to download etc. How many nodes and edges in final network? Figure of network in Cytoscape (FIGURE)

Responsible: Yojana, Julian, Magnus?

## Goal 2: Comparing literature-derived relationships with computational workflows 

Describe results here. How many workflows were retrieved, how many components were matched to bio.tools entries, etc.

Comparison/agreement between co-citations and workflow order (FIGURES)

Responsible: Alma, Xenia, Julian, Vedran

The nf-core catalogue contained 160 workflows, of which 158 were included in the analysis. The final dataset comprised 146 DSL2 workflows and 12 DSL1 workflows. 634 tools were assigned a bio.tools identifier. A total of 541 tools were identified using information available directly from the workflow repositories, while an additional 93 were identified through matching against the local bio.tools registry. The resulting software interaction network comprised 434 unique nodes and 4,738 directed edges, representing 6,661 observed tool pairs.

Of the 1,620 workflows registered on WorkflowHub, 1,617 were downloaded. Of these, 788 were Galaxy workflows, and 779 of those contained a .ga file. Edge extraction gave at least one tool pair for 629 workflows; the remaining 150 contained none. In total, 5,091 pairs were extracted, forming 2,182 distinct edges between 1,186 ToolShed tools, with a median of 5 edges per workflow (maximum 98). Of the 1,186 ToolShed tools, 851 were mapped to a bio.tools ID (Galaxy Codex 515, prefix 275, name 61), covering 77% of all tool uses. After mapping, 758 distinct edges remained between 323 bio.tools entries; 443 of these had both tools mapped through the Galaxy Codex, and 535 had both tools mapped through the Galaxy Codex or an exact name match. Of the 413 workflows with mapped edges, 96 had exactly the same set of edges as another workflow.

After merging the two directions, the Galaxy edges formed 712 tool pairs. Both tools were present in the citation graph for 390 of these pairs, and 265 were also citation edges. Of the 447 pairs that were not co-cited, 322 involved a tool absent from the citation graph. Agreement between the two sources was measured per co-cited pair as the distance |workflow share − citation share|, where 0 means that both sources show the same direction in the same proportion and 1 means opposite directions. The median distance was 0.14 (0.11 for the 148 pairs with both tools mapped through the Galaxy Codex), and agreement improved with the amount of literature evidence: the median distance fell to 0.08 for pairs co-cited in at least 100 articles (n = 87). Pairs used in only one direction in workflows agreed better with the citations (median distance 0.12, n = 242) than pairs used in both directions (0.26, n = 23). Of the 302 directional workflow pairs, the citations showed the same direction for 171 (57%), no clear direction for 88 (29%) and the opposite direction for 43 (14%); when both sources had a clear direction (n = 214), they agreed for 80%.


## Goal 3: Integrating directed tool relationships and visualize them in InSoLiTo.

How the directed co-citation and workflow interoperability edges were incorporated and visualized in InSoLiTo. By default, we chose to display one edge, with source and target arrowheads, rather than two separate edges, for each source (co-citation, directed co-citation and workflows). Edge widths correspond to the number of co-citation or combination in workflows and relative arrowhead sizes the directedness of the edge.

Responsible: Juancris


# Discussion

Co-citations and existing workflows are complementary. Co-citations suggest sequentially used tools in data analysis methods that have never been combined in a scientific workflow. Conversely, some highly used tools, such as FastQC, have never been published in the peer-reviewed scientific literature, and therefore do not have any citations in any of the available literature databases.

The project revealed a number of tradeoffs between sensitivity and specificity, e.g. between capturing more co-citations between tools



# Conclusions and future work



Here are some general instructions for this Markdown:

## Tables

Tables can be added in the following way, though alternatives are possible:

```markdown
Table: Note that table caption is automatically numbered and should be
given before the table itself.

| Header 1 | Header 2 |
| -------- | -------- |
| item 1 | item 2 |
| item 3 | item 4 |
```

This gives:

Table: Note that table caption is automatically numbered and should be
given before the table itself.

| Header 1 | Header 2 |
| -------- | -------- |
| item 1 | item 2 |
| item 3 | item 4 |

## Figures

A figure is added with:

```markdown
![Caption for BioHackrXiv logo figure](./biohackrxiv.png)
```

This gives:

![Caption for BioHackrXiv logo figure \label{figureCode}](./biohackrxiv.png)

Figures can be scaled by adding the width or height to the Markdown like this:

```markdown
![Caption for BioHackrXiv logo figure](./biohackrxiv.png){ width=50px }
```

You can add cross references to figures by adding a LaTeX `\label{figureCode}` to
the label of the Markdown figure and then use `\ref{figureCode}` to cite it:

```markdown
![Caption for BioHackrXiv logo figure \label{figureCode}](./biohackrxiv.png){ width=50px }
```

This way, we can cite Figure \ref{figureCode}.

## Mermaid graphs

[Mermaid](https://mermaid.js.org/) provides a solution to put diagrams in Markdown. BioHackrXiv
added support for this in 2026. This is an example of embedding a graph:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

# Other main section on your manuscript level 1

Lists can be added with:

1. Item 1
2. Item 2

# Citation Typing Ontology annotation

You can use [CiTO](http://purl.org/spar/cito/2018-02-12) annotations, as explained in [this BioHackathon Europe 2021 write up](https://raw.githubusercontent.com/biohackrxiv/bhxiv-metadata/main/doc/elixir_biohackathon2021/paper.md) and [this CiTO Pilot](https://www.biomedcentral.com/collections/cito).
Using this template, you can cite an article and indicate _why_ you cite that article, for instance DisGeNET-RDF [@citesAsAuthority:Queralt2016].

The syntax in Markdown is as follows: a single intention annotation looks like
`[@usesMethodIn:Krewinkel2017]`; two or more intentions are separated
with colons, like `[@extends:discusses:Nielsen2017Scholia]`. When you cite two
different articles, you use this syntax: `[@citesAsDataSource:Ammar2022ETL; @citesAsDataSource:Arend2022BioHackEU22]`.

Possible CiTO typing annotation include:

* citesAsDataSource: when you point the reader to a source of data which may explain a claim
* usesDataFrom: when you reuse somehow (and elaborate on) the data in the cited entity
* usesMethodIn
* citesAsAuthority
* citesAsEvidence
* citesAsPotentialSolution
* citesAsRecommendedReading
* citesAsRelated
* citesAsSourceDocument
* citesForInformation
* confirms
* documents
* providesDataFor
* obtainsSupportFrom
* discusses
* extends
* agreesWith
* disagreesWith
* updates

There is a general `cites` intention, but this is already implied and should be left out.

# Results


# Discussion

...

## Acknowledgements

...

# References

```{=latex}
\AtEndDocument{%
```

# Appendices

If you want the Appendix (-ces) to show up after the references, wrap them in 
after the header, like done in this Markdown file. Look at the [source](paper.md)
to see the exact structure.

```{=latex}
}
```
