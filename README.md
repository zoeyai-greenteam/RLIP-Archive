# RLIP-Archive

**Research Archive: AI Context Rot and Mathematical Findings**
*By Nicholas Reid Angell*

---

## Overview

This repository documents research into Large Language Model (LLM) behavior, specifically focusing on context degradation and the systematic ways AI systems may fail to properly maintain conversation context over extended interactions.

## Repository Contents

### 📄 Research Documents

- **[rot-analysis.md](./rot-analysis.md)** - *The Systematic Fragility of Long-Context Large Language Models*
  A comprehensive research paper analyzing Context Rot and Instruction Drift in LLMs, exploring how AI models degrade in performance during extended conversations.

- **[ai-chat-history.md](./ai-chat-history.md)** - *Conversation History Documentation*
  Records of AI interactions demonstrating the phenomena described in the research, including mathematical equations and test cases for the Unified Six-Law Equation.

### 📋 Project Information

- **[LICENSE.md](./LICENSE.md)** - MIT License (2025)

## Key Research Topics

This archive explores:

- **Context Rot**: Performance degradation in LLMs as input length increases
- **Instruction Drift**: Systematic failure to maintain compliance with earlier instructions
- **Maximum Effective Context Window (MECW)**: The gap between advertised and actual reliable context capacity
- **Context Engineering**: Strategies for managing LLM context to maintain reliability

## Research Findings

The research demonstrates that modern LLMs, despite claiming massive context windows (128,000+ tokens), experience substantial performance drops (13.9% to 85%) as conversations extend, even when all relevant information is perfectly retrieved. This degradation is architectural, not merely a retrieval problem.

## Author

**Nicholas Reid Angell**
Research conducted: November 2025

## License

This work is licensed under the MIT License. See [LICENSE.md](./LICENSE.md) for full details.

---

*Documentation of AI systems' limitations in maintaining coherent long-context reasoning.*
