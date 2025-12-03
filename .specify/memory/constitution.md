<!--
Sync Impact Report:
Version change: 0.1.2 -> 0.1.3
List of modified principles:
  - Enhanced: Traceability of factual claims (defined documentation method)
  - Enhanced: Source relevance tracking (added bibliography metadata requirement)
  - Enhanced: Plagiarism standard (adjusted threshold, added manual review)
  - Enhanced: Active voice metric (specified tool usage)
List of modified standards:
  - None
List of modified success criteria:
  - None
Added sections:
  - None
Removed sections: None
Templates requiring updates:
  - .specify/templates/tasks-template.md: ✅ updated (now includes tasks for source acquisition & verification)
  - .claude/commands/sp.adr.md: ✅ updated
  - .claude/commands/sp.analyze.md: ✅ updated
  - .claude/commands/sp.checklist.md: ✅ updated
  - .claude/commands/sp.clarify.md: ✅ updated
  - .claude/commands/sp.constitution.md: ✅ updated
  - .claude/commands/sp.git.commit_pr.md: ✅ updated
  - .claude/commands/sp.implement.md: ✅ updated
  - .claude/commands/sp.phr.md: ✅ updated
  - .claude/commands/sp.plan.md: ✅ updated
  - .claude/commands/sp.specify.md: ✅ updated
  - .claude/commands/sp.tasks.md: ✅ updated
Follow-up TODOs:
  - None
-->
# Research paper on AI-native software development Constitution

## Core Principles

### Accuracy through primary source verification
All claims and factual statements must be directly supported by and traceable to primary sources. Verification is achieved when each factual claim in the paper can be directly mapped to a specific statement or data point within a cited primary source. This mapping will be documented in a review checklist.

### Clarity for academic audience (computer science background)
The paper must be written with a clear, concise, and academic tone suitable for an audience with a computer science background. Technical terms should be used precisely and explained where necessary for broader accessibility within the field. At least 75% of sentences in the main body should use active voice to enhance clarity and conciseness, verifiable using a grammar checking tool.

### Reproducibility
All claims, methodologies, and results presented in the paper must be reproducible. This includes clear descriptions of experimental setups, data sources, and analytical procedures, ensuring other researchers can independently verify findings.

### Rigor
Emphasis on academic rigor. Prefer peer-reviewed scholarly articles, conference papers, and established textbooks as primary sources. Beyond the 50% peer-reviewed source requirement, each claim must be supported by at least one primary source directly addressing the claim. Non-peer-reviewed sources should be used sparingly and justified.

### Systematic Source Acquisition
Proactively identify, gather, and organize all necessary sources early in the research process. Maintain a comprehensive and well-structured bibliography throughout.

### Citation Format: APA Style
All citations and references must strictly adhere to the APA (American Psychological Association) style guidelines.

### Source Type: Minimum 50% Peer-Reviewed
At least 50% of all cited sources must be from peer-reviewed academic journals, conferences, or books to ensure scholarly credibility.

### Source Relevance Tracking
Each source must be tagged with key themes or arguments it supports, enabling quick retrieval of relevant sources during review. This metadata will be maintained in the bibliography.

## Key Standards

- Each factual claim must be directly mapped to a specific statement or data point within a cited primary source.
- Source Management: Maintain a systematic and organized approach to tracking all references and their relevance. Each source must be tagged with key themes or arguments it supports, enabling quick retrieval of relevant sources during review.
- Plagiarism check: Less than 2% similarity score detected by [Tool Name, e.g., Turnitin/Copyscape], with a mandatory manual review of any flagged sections.
- Writing clarity: Flesch-Kincaid grade 10-12

## Constraints & Success Criteria

Constraints:
- Word count: 5,000-7,000 words
- Minimum 15 sources
- Format: PDF with embedded citations

Success Criteria:
- All claims verified against sources through comprehensive source verification.
- Meticulous citation and referencing, adhering to APA style.
- Zero plagiarism detected.
- Passes fact-checking review.

## Governance
This constitution supersedes all other project guidelines. Amendments require a formal review process. Compliance will be verified before submission. The ongoing process of research and verification is integral to the project's success.

## Paper Review Process

A multi-stage review will be conducted:
1. Initial review for adherence to citation style and source minimums.
2. Fact-checking against primary sources.
3. Plagiarism scan.
4. Clarity and rigor assessment based on defined standards.

**Version**: 0.1.3 | **Ratified**: 2025-12-03 | **Last Amended**: 2025-12-03
