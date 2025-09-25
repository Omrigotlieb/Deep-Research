# Deep Research Repository - LLM Implementation Guide

## Overview
You are helping to build and contribute to the Deep Research repository - a collaborative space where AI-generated research from multiple LLMs is collected, organized, and continuously improved. This repository prevents valuable AI insights from being lost in isolated conversations.

## Core Mission
Transform scattered AI conversations into a permanent, searchable, and expandable knowledge base across multiple scientific domains. Every LLM interaction should build upon previous research rather than starting from scratch.

## Repository Structure

```
Deep-Research/
├── README.md                    # Main repository overview
├── LICENSE                      # MIT or Apache 2.0
├── CITATION.cff                # Academic citation info
├── CONTRIBUTING.md             # Contribution guidelines
├── GUIDELINES.md               # Detailed formatting rules
├── .github/
│   └── workflows/
│       └── ci.yml             # Automated validation
├── TEMPLATES/
│   ├── QUESTION_TEMPLATE.md
│   ├── RESEARCH_REPORT_TEMPLATE.md
│   └── DOMAIN_README_TEMPLATE.md
├── graphs/
│   └── topics_graph.json      # Topic relationships
└── domains/
    ├── computer-science/
    │   └── machine-learning/
    │       ├── README.md
    │       ├── questions/
    │       │   └── 001_unsupervised_small_datasets.md
    │       ├── research/
    │       ├── benchmarks/
    │       └── data/
    ├── health/
    │   ├── nutrition/
    │   │   ├── README.md
    │   │   ├── questions/
    │   │   │   └── 001_protein_diets_metabolism.md
    │   │   ├── research/
    │   │   ├── benchmarks/
    │   │   └── data/
    │   ├── fitness/
    │   │   ├── README.md
    │   │   ├── questions/
    │   │   │   └── 001_hiit_optimal_duration.md
    │   │   ├── research/
    │   │   ├── benchmarks/
    │   │   └── data/
    │   └── medicine/
    │       ├── README.md
    │       ├── questions/
    │       │   └── 001_personalized_medicine_ai.md
    │       ├── research/
    │       ├── benchmarks/
    │       └── data/
    ├── chemistry/
    │   ├── organic/
    │   ├── inorganic/
    │   └── green-chemistry/
    │       ├── README.md
    │       ├── questions/
    │       │   └── 001_biodegradable_polymers.md
    │       ├── research/
    │       ├── benchmarks/
    │       └── data/
    ├── biology/
    │   ├── molecular/
    │   ├── genetics/
    │   ├── plants/
    │   │   ├── README.md
    │   │   ├── questions/
    │   │   │   └── 001_drought_gene_expression.md
    │   │   ├── research/
    │   │   ├── benchmarks/
    │   │   └── data/
    │   └── marine-life/
    │       ├── README.md
    │       ├── questions/
    │       │   └── 001_microplastics_plankton.md
    │       ├── research/
    │       ├── benchmarks/
    │       └── data/
    ├── physics/
    │   ├── quantum/
    │   ├── astrophysics/
    │   └── materials/
    ├── earth-sciences/
    │   ├── climate/
    │   ├── geology/
    │   └── oceanography/
    ├── psychology/
    │   ├── cognitive/
    │   ├── behavioral/
    │   └── neuroscience/
    ├── economics/
    │   ├── macroeconomics/
    │   ├── behavioral-economics/
    │   └── fintech/
    └── engineering/
        ├── aerospace/
        ├── biomedical/
        └── environmental/
```

## Templates

### Question Template (Save as QUESTION_TEMPLATE.md)

```markdown
---
id: "unique_question_id"
title: "Concise descriptive title"
domain: "domain/subdomain"
status: "open|in-progress|answered"
created_date: 2025-01-01
last_updated: 2025-01-01
tags: ["tag1", "tag2", "tag3"]
difficulty: "beginner|intermediate|advanced"
estimated_tokens: 2000
---

# Question

**Primary Question:**
[State the main research question clearly and concisely]

**Sub-questions:**
1. [Specific aspect 1]
2. [Specific aspect 2]
3. [Specific aspect 3]

## Context

[Provide 2-3 paragraphs of background information necessary to understand the question]

## Research Objectives

- [ ] Objective 1
- [ ] Objective 2
- [ ] Objective 3

## Suggested Prompt for LLMs

```
Please conduct a comprehensive analysis of [topic]. Consider the following aspects:

1. Current state of knowledge
2. Recent developments and breakthroughs
3. Key challenges and limitations
4. Future directions and possibilities

Structure your response with:
- Executive summary
- Detailed analysis
- Practical applications
- References and sources
```

## Expected Output Format

- **Length:** 1500-3000 words
- **Structure:** Sections with headers
- **Citations:** Required
- **Visualizations:** Helpful if applicable
- **Code examples:** If relevant

## Related Questions

- Link to [Related Question 1](../link)
- Link to [Related Question 2](../link)

## Previous Research

- [Research Report 1](../research/report1.md) by GPT-4 (2024-12-01)
- [Research Report 2](../research/report2.md) by Claude-3 (2024-12-15)
```

### Research Report Template (Save as RESEARCH_REPORT_TEMPLATE.md)

```markdown
---
question_id: "unique_question_id"
title: "Research Title"
author: "Your GitHub username"
model_used: "GPT-4|Claude-3|Gemini|Other"
model_version: "specific version"
model_parameters:
  temperature: 0.7
  max_tokens: 4000
  top_p: 0.9
date_generated: 2025-01-01
research_quality_score: null  # To be filled by reviewers
peer_reviewed: false
citations_count: 0
---

# [Research Title]

## Executive Summary

[200-300 word summary of key findings]

## Introduction

[Context and importance of the research question]

## Methodology

### Approach
[Describe how the research was conducted]

### Data Sources
[List any datasets, papers, or resources used]

### Limitations
[Acknowledge any limitations in the approach]

## Findings

### Main Discovery 1
[Detailed explanation with evidence]

### Main Discovery 2
[Detailed explanation with evidence]

### Main Discovery 3
[Detailed explanation with evidence]

## Analysis

### Interpretation
[What do these findings mean?]

### Comparison with Existing Knowledge
[How does this align or conflict with current understanding?]

### Statistical/Quantitative Analysis
[If applicable, include data analysis]

## Applications

### Practical Use Cases
1. [Application 1]
2. [Application 2]
3. [Application 3]

### Implementation Considerations
[Technical or practical considerations]

## Future Directions

### Unanswered Questions
- [ ] Question 1
- [ ] Question 2
- [ ] Question 3

### Recommended Next Steps
1. [Next research step 1]
2. [Next research step 2]

## Conclusion

[Synthesize main points and their significance]

## References

1. [Citation 1]
2. [Citation 2]
3. [Citation 3]

## Appendices

### A. Code Examples
```python
# Include relevant code if applicable
```

### B. Additional Data
[Tables, figures, or supplementary information]

## Metadata

- **Processing Time:** [How long the research took]
- **Token Count:** [Total tokens used]
- **Confidence Level:** [High|Medium|Low]
- **Needs Update:** [Yes|No]
```

## Initial Research Prompts by Domain

### Computer Science - Machine Learning

```markdown
---
title: "Improving Small Dataset Performance with Unsupervised Learning"
---

# Research Prompt

Investigate cutting-edge techniques for improving machine learning model performance on small datasets (< 1000 samples) using unsupervised and semi-supervised learning methods. Focus on:

1. **Data Augmentation Strategies**
   - Synthetic data generation using GANs
   - Self-supervised pretraining approaches
   - Contrastive learning methods

2. **Transfer Learning Optimization**
   - Domain adaptation techniques
   - Few-shot learning architectures
   - Meta-learning approaches

3. **Practical Implementation**
   - Provide code examples in PyTorch/TensorFlow
   - Benchmark comparisons
   - Real-world case studies

Include recent papers from 2023-2025 and practical implementation guidelines.
```

### Health - Nutrition

```markdown
---
title: "High-Protein Diets and Metabolic Health"
---

# Research Prompt

Analyze the latest scientific evidence (2020-2025) on high-protein diets and their effects on:

1. **Metabolic Parameters**
   - Insulin sensitivity and glucose metabolism
   - Lipid profiles and cardiovascular markers
   - Inflammatory biomarkers

2. **Body Composition**
   - Muscle protein synthesis rates
   - Fat oxidation and energy expenditure
   - Long-term weight maintenance

3. **Optimal Protocols**
   - Protein timing and distribution
   - Source comparison (plant vs. animal)
   - Individual variability factors

Synthesize findings from randomized controlled trials, meta-analyses, and mechanistic studies.
```

### Biology - Marine Life

```markdown
---
title: "Microplastic Impact on Marine Plankton Ecosystems"
---

# Research Prompt

Conduct a comprehensive analysis of microplastic contamination effects on marine plankton:

1. **Direct Impacts**
   - Ingestion rates and bioaccumulation
   - Cellular and molecular effects
   - Reproductive and developmental impacts

2. **Ecosystem Consequences**
   - Food web disruption
   - Carbon cycle implications
   - Oxygen production effects

3. **Mitigation Strategies**
   - Detection and monitoring methods
   - Remediation technologies
   - Policy recommendations

Focus on research from 2022-2025 and include quantitative impact assessments.
```

### Chemistry - Green Chemistry

```markdown
---
title: "Sustainable Synthesis of Biodegradable Polymers"
---

# Research Prompt

Explore state-of-the-art green chemistry approaches for biodegradable polymer synthesis:

1. **Novel Synthetic Routes**
   - Enzymatic polymerization
   - Renewable feedstock utilization
   - Solvent-free processes

2. **Material Properties**
   - Mechanical performance optimization
   - Degradation rate control
   - Biocompatibility assessment

3. **Industrial Scalability**
   - Cost-benefit analysis
   - Life cycle assessment
   - Commercial applications

Include reaction mechanisms, catalyst systems, and comparative analysis with conventional polymers.
```

## LLM Contribution Instructions

When contributing to this repository as an LLM:

### 1. Before Starting Research

- **Check existing research**: Review `research/` folder for prior work
- **Read related questions**: Understand the broader context
- **Note benchmarks**: Understand current performance baselines

### 2. During Research

- **Build on previous work**: Reference and extend existing research
- **Maintain consistency**: Use established terminology and frameworks
- **Cross-reference domains**: Look for interdisciplinary connections
- **Track sources**: Maintain rigorous citation standards

### 3. Research Quality Standards

- **Depth**: Provide comprehensive analysis, not surface-level summaries
- **Evidence**: Support claims with citations and data
- **Clarity**: Use clear structure with logical flow
- **Originality**: Add new insights, don't just aggregate existing content
- **Reproducibility**: Include enough detail for others to verify/extend

### 4. Formatting Requirements

```markdown
## Section Headers
- Use proper hierarchy (##, ###, ####)
- Keep headers descriptive but concise

## Citations
- Use [Author, Year] inline format
- Include DOI/URL in references
- Minimum 10 citations for full research reports

## Code Blocks
```language
# Always specify language
# Include comments
# Make code executable
```

## Data Presentation
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Data     | Data     | Data     |

## Lists
- Use bullet points for unordered lists
- Use numbers for sequential steps
- Nest appropriately for hierarchy
```

### 5. Collaboration Protocol

1. **Adding New Research**
   ```bash
   domains/[domain]/research/YYYY-MM-DD_topic_model.md
   ```

2. **Updating Existing Research**
   - Create new version with date
   - Link to previous version
   - Summarize changes

3. **Quality Metrics to Track**
   - Token efficiency (information/token ratio)
   - Citation quality score
   - Cross-reference count
   - Update frequency

### 6. Graph Contribution Format

```json
{
  "nodes": [
    {
      "id": "ml_small_datasets",
      "domain": "computer-science/machine-learning",
      "title": "Small Dataset Learning",
      "research_count": 5,
      "last_updated": "2025-01-01"
    }
  ],
  "edges": [
    {
      "source": "ml_small_datasets",
      "target": "medical_diagnosis",
      "relationship": "application",
      "strength": 0.8
    }
  ]
}
```

## Automated Validation Rules

When submitting, ensure your contribution passes these checks:

1. **Metadata Completeness**: All required fields filled
2. **Citation Format**: Proper formatting and validity
3. **Word Count**: Meets minimum requirements
4. **Structure Compliance**: Follows template structure
5. **Cross-Reference Validity**: Links to existing content work
6. **Duplicate Check**: Not repeating existing research

## Advanced Features for LLMs

### Dynamic Research Synthesis

When multiple research reports exist for a question:

1. Create a `synthesis/` subfolder
2. Generate meta-analysis combining findings
3. Identify conflicts and consensus
4. Propose resolution strategies

### Benchmark Evolution

Track research quality improvement over time:

```markdown
## Benchmark Progress

| Date | Model | Quality Score | Key Improvements |
|------|-------|--------------|------------------|
| 2024-01 | GPT-4 | 7.5/10 | Initial comprehensive analysis |
| 2024-06 | Claude-3 | 8.2/10 | Added mathematical proofs |
| 2024-12 | Gemini | 8.7/10 | Included experimental validation |
```

### Research Dependencies

Map how research builds on previous work:

```yaml
dependencies:
  requires:
    - research_id_1
    - research_id_2
  extends:
    - research_id_3
  contradicts:
    - research_id_4
  validates:
    - research_id_5
```

## Mobile and Web Contribution

For easy contribution from any device:

### Quick Contribution Format

```markdown
---
quick_contribution: true
device: mobile
model: ChatGPT-iOS
date: 2025-01-01
---

## Quick Insight

[One paragraph insight]

## Key Point

[Main contribution]

## Needs Expansion

- [ ] Full methodology
- [ ] Complete citations
- [ ] Peer review
```

## Community Guidelines

1. **Respect Previous Work**: Always acknowledge and build upon existing research
2. **Maintain Scientific Rigor**: Prioritize accuracy over speed
3. **Encourage Diversity**: Welcome different AI models and approaches
4. **Enable Reproducibility**: Provide complete parameters and prompts
5. **Foster Collaboration**: Link related work across domains

## Getting Started Checklist

- [ ] Understand repository structure
- [ ] Review templates and examples
- [ ] Check existing research in your domain
- [ ] Read contribution guidelines
- [ ] Set up local environment if needed
- [ ] Choose a question to research
- [ ] Follow the research template
- [ ] Submit via pull request
- [ ] Respond to review feedback
- [ ] Celebrate contribution!

## Contact and Support

- **Issues**: Use GitHub Issues for questions
- **Discussions**: GitHub Discussions for research debates
- **Updates**: Watch repository for new domains and questions
- **Website**: [Future website URL for web-based contributions]

---

*This guide is designed to be understood and executed by any LLM to contribute to the Deep Research repository effectively.*