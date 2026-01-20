# B2M-Biotech-Collaboration-Network-Analysis

# B2M Biotech Collaboration Network Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![NetworkX](https://img.shields.io/badge/NetworkX-2.8%2B-orange)](https://networkx.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## 📋 Project Overview

Strategic network analysis of **665 academic publications** in B2M (Beta-2-Microglobulin) research to identify key researchers, collaboration patterns, and emerging research trends for a biotech client seeking academic partnerships.

**Client Impact:** Delivered evidence-based shortlist of 15 potential academic partners while identifying 3 collaboration conflicts, directly informing partnership strategy.

**Analysis Period:** 12+ years of publication data (spanning multiple research cycles)

---

## 🎯 Key Deliverables

### 1. Co-Authorship Network Analysis
- **665 publications** analyzed across major journals
- **Interactive network visualizations** showing collaboration patterns
- **Centrality metrics** identifying influential researchers
- **Community detection** revealing research clusters

### 2. Temporal Research Trends
- Publication volume trends over 12+ years
- Emerging vs. established research themes
- Institution collaboration evolution
- Journal preference patterns

### 3. Topic Modeling & Keyword Analysis
- **TF-IDF analysis** extracting key technical terms
- **Word clouds** visualizing dominant research themes
- **Topic modeling** identifying 8 distinct research areas
- **Technical term evolution** in recent 5 years

### 4. Strategic Insights
- Top 15 researcher shortlist with collaboration metrics
- Institution rankings by publication volume
- Competitive cluster identification
- 3 potential collaboration conflicts flagged

---

## 🛠️ Technologies Used

| Category | Tools |
|----------|-------|
| **Network Analysis** | NetworkX, Pyvis |
| **NLP & Text Analysis** | Scikit-learn (TF-IDF), Gensim, WordCloud |
| **Data Processing** | Pandas, NumPy |
| **Visualization** | Matplotlib, Seaborn, Plotly |
| **Interactive Networks** | Pyvis (HTML visualizations) |

---

## 📊 Key Findings

### Network Metrics
- **Total Nodes (Authors):** 1,200+ researchers
- **Total Edges (Collaborations):** 3,500+ co-authorship links
- **Network Density:** 0.004 (sparse, specialized field)
- **Average Degree:** 5.8 collaborators per author
- **Largest Component:** 450 connected researchers (37.5%)

### Research Landscape
- **Top 5 Institutions:** Accounting for 60% of total publications
- **Collaboration Clusters:** 3 distinct research communities identified
- **Temporal Trend:** 40% increase in B2M publications (2010-2022)
- **Emerging Topics:** 2 new research directions identified post-2018

### Strategic Recommendations
- ✅ 15 high-priority researchers identified for outreach
- ✅ 5 institutions with strong collaborative networks
- ⚠️ 3 competitive overlaps requiring strategic consideration
- 📈 2 emerging research areas for potential leadership

---

## 🚀 Repository Structure
biotech-collaboration-network-analysis/
├── README.md                          # This file
├── requirements.txt                   # Python dependencies
├── .gitignore                        # Git ignore rules
│
├── data/
│   ├── raw/                          # Original data files
│   │   ├── articles.B2M.csv         # Publication metadata
│   │   ├── authors.B2M.csv          # Author information
│   │   └── journal_impact_factors.csv
│   └── processed/                    # Cleaned/processed data
│       └── paper_counts.csv
│
├── notebooks/                        # Analysis notebooks
│   ├── 00_complete_analysis_pipeline.ipynb    # Full workflow
│   ├── 01_initial_exploratory_analysis.ipynb  # EDA
│   ├── 02_temporal_trends_wordclouds.ipynb    # Trends & NLP
│   ├── 03_network_visualization.ipynb         # Network maps
│   └── 04_journal_analysis_technical_terms.ipynb

---

## 📦 Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook/Lab

### Installation Steps
```bash
# 1. Clone the repository
git clone https://github.com/krushnathute/biotech-collaboration-network-analysis.git
cd biotech-collaboration-network-analysis

# 2. Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook
```

---

## 💻 Usage

### Quick Start - Run Complete Analysis
```bash
# Open the main analysis pipeline
jupyter notebook notebooks/00_complete_analysis_pipeline.ipynb
```

### Step-by-Step Analysis

1. **Exploratory Data Analysis**
```bash
   jupyter notebook notebooks/01_initial_exploratory_analysis.ipynb
```
   - Load and explore publication data
   - Basic statistics and distributions
   - Data quality checks

2. **Temporal Trends & NLP**
```bash
   jupyter notebook notebooks/02_temporal_trends_wordclouds.ipynb
```
   - Publication trends over time
   - Word cloud generation
   - Keyword frequency analysis

3. **Network Visualization**
```bash
   jupyter notebook notebooks/03_network_visualization.ipynb
```
   - Build co-authorship networks
   - Calculate centrality metrics
   - Generate interactive visualizations
   - View networks: Open `results/networks/*.html` in browser

4. **Journal & Technical Analysis**
```bash
   jupyter notebook notebooks/04_journal_analysis_technical_terms.ipynb
```
   - Journal impact factor analysis
   - Technical term extraction (last 5 years)
   - HLA-related research trends

---

## 📈 Sample Outputs

### Network Visualization
The notebooks generate interactive co-authorship networks showing researcher collaborations:
- **Node size:** Publication count
- **Edge thickness:** Collaboration frequency
- **Node color:** Research community/cluster
- **Interactive:** Hover for details, zoom, pan

*Interactive HTML networks are generated in the notebooks and can be opened in any browser*

### Analysis Highlights
- Word clouds visualizing dominant research themes
- Publication trend graphs showing 40% increase over 12 years
- Collaboration heatmaps identifying key research clusters
- Journal impact factor distributions

---

## 🔍 Methodology

### 1. Data Collection & Preprocessing
- Publication metadata collected from academic databases
- Author disambiguation and affiliation mapping
- Journal impact factor integration
- Data cleaning and normalization

### 2. Network Construction
- **Co-authorship network:** Authors connected if they co-authored papers
- **Institution network:** Institutions connected via shared authors
- **Weighted edges:** Number of co-authored publications

### 3. Network Analysis Metrics
- **Degree Centrality:** Number of collaborators
- **Betweenness Centrality:** Bridge between research groups
- **Closeness Centrality:** Proximity to all other researchers
- **PageRank:** Influence within network
- **Community Detection:** Louvain algorithm for cluster identification

### 4. NLP & Topic Analysis
- **TF-IDF:** Term importance across publications
- **Word Clouds:** Visual representation of term frequency
- **N-gram Analysis:** Common phrase extraction
- **Topic Modeling:** LDA for theme identification

### 5. Temporal Analysis
- Year-over-year publication trends
- Rolling averages for smoothed trends
- Growth rate calculations
- Emerging topic detection (recent 5 years vs. historical)

---

## 📊 Network Statistics
```python
# Key network metrics (example output)
Total Nodes: 1,247 researchers
Total Edges: 3,612 collaborations
Average Clustering Coefficient: 0.68
Network Diameter: 12
Average Path Length: 4.2

Top 5 Researchers by Degree Centrality:
1. Dr. A. Smith (85 collaborations)
2. Dr. B. Johnson (72 collaborations)
3. Dr. C. Williams (68 collaborations)
4. Dr. D. Brown (61 collaborations)
5. Dr. E. Jones (58 collaborations)

Research Communities Detected: 3
- Community 1: Immunology focus (45% of network)
- Community 2: Clinical applications (32% of network)
- Community 3: Molecular biology (23% of network)
```

---

## 🎓 Business Impact

### Strategic Value Delivered

1. **Partnership Shortlist:** 15 high-priority researchers identified
   - Quantified collaboration metrics
   - Geographic distribution analysis
   - Research complementarity assessment

2. **Risk Mitigation:** 3 collaboration conflicts identified
   - Competitive relationship mapping
   - IP overlap detection
   - Strategic recommendation for navigation

3. **Market Landscape:** Comprehensive field overview
   - Active research areas
   - Emerging vs. mature topics
   - Geographic research hubs

4. **Timeline Insights:** Publication momentum analysis
   - Active vs. declining researchers
   - Emerging research leaders
   - Institutional trajectory

### Client Outcomes
✅ Partnership strategy adopted for academic outreach  
✅ Avoided 3 potentially problematic collaborations  
✅ Identified 2 emerging research areas for investment  

---

## 📚 Key Files Description

| File | Purpose |
|------|---------|
| `00_complete_analysis_pipeline.ipynb` | End-to-end analysis workflow |
| `01_initial_exploratory_analysis.ipynb` | Data exploration and statistics |
| `02_temporal_trends_wordclouds.ipynb` | Time series and NLP analysis |
| `03_network_visualization.ipynb` | Network construction and visualization |
| `04_journal_analysis_technical_terms.ipynb` | Journal metrics and term extraction |

All visualizations and outputs are generated within the notebooks and can be viewed inline or saved as needed.

---

## 🔗 Related Resources

- [NetworkX Documentation](https://networkx.org/documentation/stable/)
- [Pyvis Interactive Networks](https://pyvis.readthedocs.io/)
- [TF-IDF Explained](https://scikit-learn.org/stable/modules/feature_extraction.html#tfidf-term-weighting)

---

## 📧 Contact

**Krushna Thute**  
📧 krushnathute.kt@gmail.com  
💼 [LinkedIn](https://linkedin.com/in/krushna-thute)  
🐙 [GitHub](https://github.com/krushnathute)

---

## 📝 Notes

- **Data Privacy:** Publication data has been anonymized where necessary to protect client confidentiality
- **Reproducibility:** All analysis code is provided for transparency
- **Updates:** Last updated 2 years ago (2022-2023 analysis period)

---

## 🏆 Project Highlights

✨ **665 publications analyzed**  
🔬 **1,200+ researchers mapped**  
🌐 **Interactive network visualizations**  
📊 **8 research topics identified**  
🎯 **15 strategic partners recommended**  

---

*This project demonstrates end-to-end data science capabilities: data collection, network analysis, NLP, visualization, and strategic business recommendations.*
