# 🚀 Kaggle 5-Day AI Agents Intensive Course

Welcome! This repository serves as a personal knowledge base documenting my projects and key takeaways from the Google x Kaggle 5-Day AI Agents Intensive.

Developed by Google’s ML researchers and engineers, this course dives into the transition from simple LLM prototypes to production-ready systems. Throughout this repository, you’ll find implementations focused on the core pillars of agent development: models, tools, orchestration, memory, and evaluation.

These projects leverage Google’s Agent Development Kit (ADK), powered by Gemini, to explore the practical applications of autonomous AI agents.

## 📚 Course Overview

This repository contains all training materials, notebooks, and notes from the Kaggle 5-Day AI Agents Intensive course. The course covers building AI agents that can take actions, use tools, manage context, and scale from prototype to production.

### Course Structure

- **Day 1**: Introduction to Agents
  - From Prompt to Action
  - Agent Architectures
  
- **Day 2**: Agent Tools & Interoperability
  - Agent Tools
  - Agent Tools Best Practices
  - Model Context Protocol (MCP)
  
- **Day 3**: Context Engineering
  - Agent Sessions
  - Agent Memory
  
- **Day 4**: Agent Quality
  - Agent Observability
  - Agent Evaluation
  
- **Day 5**: Prototype to Production
  - Agent-to-Agent Communication
  - Agent Deployment

## 📁 Repository Structure

```
.
├── notebooks/              # Jupyter notebooks for each day
│   ├── day-1a-from-prompt-to-action.ipynb
│   ├── day-1b-agent-architectures.ipynb
│   ├── day-2a-agent-tools.ipynb
│   ├── day-2b-agent-tools-best-practices.ipynb
│   ├── day-3a-agent-sessions.ipynb
│   ├── day-3b-agent-memory.ipynb
│   ├── day-4a-agent-observability.ipynb
│   ├── day-4b-agent-evaluation.ipynb
│   ├── day-5a-agent2agent-communication.ipynb
│   └── day-5b-agent-deployment.ipynb
├── whitepapers/                 # Course whitepapers (PDFs)
│   ├── Day_1_v4.pdf
│   ├── Day_2_agent_tools_and_interoperability_with_mcp_v6.pdf
│   ├── Day_3_Context Engineering_Sessions_And_Memory.pdf
│   ├── Day_4_Agent_Quality.pdf
│   └── Day_5_Prototype_to_Production.pdf
├── requirements.txt             # Python dependencies
├── LICENSE                      # Apache 2.0 License
├── .gitignore                  # Git ignore rules
└── README.md                    # This file
```

## 🛠️ Prerequisites

- Python 3.11+
- Kaggle account (phone verified)
- Google AI Studio API key ([Get one here](https://aistudio.google.com/app/api-keys))
- Jupyter Notebook or Kaggle Notebooks environment

## 🚀 Getting Started

### Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd 5-Day-AI-Agents-Intensive-Course-with-Google
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

### Setup

1. **Get your Gemini API Key**
   - Visit [Google AI Studio](https://aistudio.google.com/app/api-keys)
   - Create a new API key
   - Store it securely (use environment variables or secrets management)

2. **Configure API Key**
   - For Kaggle Notebooks: Add as a Kaggle User Secret named `GOOGLE_API_KEY`
   - For local development: Set environment variable:
     ```bash
     export GOOGLE_API_KEY="your-api-key-here"
     ```

3. **Run Notebooks**
   - Open notebooks in order (day-1a, day-1b, day-2a, etc.)
   - Follow the instructions in each notebook
   - Execute cells sequentially

## 📖 Course Resources

### Official Course Links

- **Course Guide**: https://www.kaggle.com/learn-guide/5-day-agents
- **YouTube Playlist**: https://www.youtube.com/playlist?list=PLqFaTIg4myu9r7uRoNfbJhHUbLp-1t1YE

### Day-by-Day Resources

#### Day 1: Introduction to Agents
- **Podcast**: https://www.youtube.com/watch?v=zTxvGzpfF-g
- **Whitepaper**: https://www.kaggle.com/whitepaper-introduction-to-agents
- **Kaggle Notebooks**: 
  - [Day 1a: From Prompt to Action](https://www.kaggle.com/code/kaggle5daysofai/day-1a-from-prompt-to-action)
  - [Day 1b: Agent Architectures](https://www.kaggle.com/code/kaggle5daysofai/day-1b-agent-architectures)

#### Day 2: Agent Tools & MCP
- **Podcast**: https://www.youtube.com/watch?v=Cr4NA6rxHAM
- **Whitepaper**: https://www.kaggle.com/whitepaper-agent-tools-and-interoperability-with-mcp
- **MCP Resources**:
  - [MCP Servers Examples](https://modelcontextprotocol.io/examples)
  - [Everything MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/everything)
- **Kaggle Notebooks**:
  - [Day 2a: Agent Tools](https://www.kaggle.com/code/kaggle5daysofai/day-2a-agent-tools)
  - [Day 2b: Agent Tools Best Practices](https://www.kaggle.com/code/kaggle5daysofai/day-2b-agent-tools-best-practices)

#### Day 3: Context Engineering
- **Podcast**: https://www.youtube.com/watch?v=FMcExVE15a4
- **Whitepaper**: https://www.kaggle.com/whitepaper-context-engineering-sessions-and-memory
- **Kaggle Notebooks**:
  - [Day 3a: Agent Sessions](https://www.kaggle.com/code/kaggle5daysofai/day-3a-agent-sessions)
  - [Day 3b: Agent Memory](https://www.kaggle.com/code/kaggle5daysofai/day-3b-agent-memory)

#### Day 4: Agent Quality
- **Podcast**: https://www.youtube.com/watch?v=LFQRy-Ci-lk
- **Whitepaper**: https://www.kaggle.com/whitepaper-agent-quality
- **Additional Resources**:
  - [Plugin Hooks Documentation](https://google.github.io/adk-docs/plugins)
  - [User Simulation Guide](https://google.github.io/adk-docs/evaluate/user-sim/)
- **Kaggle Notebooks**:
  - [Day 4a: Agent Observability](https://www.kaggle.com/code/kaggle5daysofai/day-4a-agent-observability)
  - [Day 4b: Agent Evaluation](https://www.kaggle.com/code/kaggle5daysofai/day-4b-agent-evaluation)

#### Day 5: Prototype to Production
- **Podcast**: https://www.youtube.com/watch?v=8Wyt9l7ge-g
- **Whitepaper**: https://www.kaggle.com/whitepaper-prototype-to-production
- **A2A Protocol**: https://a2a-protocol.org/latest/
- **Kaggle Notebooks**:
  - [Day 5a: Agent-to-Agent Communication](https://www.kaggle.com/code/kaggle5daysofai/day-5a-agent2agent-communication)
  - [Day 5b: Agent Deployment](https://www.kaggle.com/code/kaggle5daysofai/day-5b-agent-deployment)

## 🔧 Key Technologies

- **Agent Development Kit (ADK)**: Google's framework for building AI agents
- **Gemini API**: Google's generative AI models
- **Model Context Protocol (MCP)**: Standard for agent interoperability
- **A2A Protocol**: Agent-to-agent communication protocol

## 🤝 Contributing

This is a personal learning repository. Feel free to fork and adapt for your own learning journey!

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments and Disclaimer

- Kaggle for hosting the 5-Day AI Agents Intensive course
- Google for providing the Agent Development Kit and Gemini models
- All course instructors and contributors

Disclaimer: This repository is for personal learning and educational purposes only. All course materials—including whitepapers, codelabs, podcasts, and associated media—are the intellectual property of Google and Kaggle. All rights, licenses, and trademarks are held by their respective owners. This repository does not claim ownership of the original course content and is intended solely as a record of my personal progress and implementations.

## 📧 Contact

For questions about the course, visit:
- [Kaggle Discord](https://discord.com/invite/kaggle)
- [Kaggle Learn Forums](https://www.kaggle.com/discussions)

---

**Happy Learning! 🎓**
