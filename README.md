⚛️ AI-Powered Interactive Quantum Algorithm Learning Platform

Open-Source Multi-SDK Quantum Workbench | Smart India Hackathon (SIH 2026, PS ID 26140)

An open-source, multi-framework quantum computing workbench and educational platform that bridges visual circuit design, cross-SDK simulation (Qiskit 1.x Aer, PennyLane, Google Cirq), 3D WebGL state visualization, and context-aware RAG tutoring.

Developed by Team Gitwolves for Smart India Hackathon (SIH 2026, Problem Statement 26140), its vendor-agnostic circuit transpiler, AST anti-RCE execution sandbox, and Three.js quantum visualizers are built as modular, MIT-licensed primitives for quantum developers, students, and educators.

🏗️ System Architecture

┌─────────────────────────────────────────────────────────────────────────┐
│                    Frontend (React / Vite / Three.js)                   │
│  [Drag-and-Drop Circuit Canvas] <──> [Live Code Editor (Qiskit/QASM)]   │
│  [3D Bloch Sphere & Statevector Visualizers]   [Context-Aware AI Tutor] │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ REST / JSON
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                  FastAPI Gateway & AST Anti-RCE Sandbox                 │
└──────────────────┬───────────────────────────────────┬──────────────────┘
                   │                                   │
                   ▼                                   ▼
┌────────────────────────────────────┐ ┌──────────────────────────────────┐
│  Multi-SDK Simulation Abstraction  │ │   Hybrid RAG Tutoring Engine     │
│  • Qiskit 1.0+ Aer                 │ │   • Statevector & Error Context  │
│  • PennyLane                       │ │   • Qiskit / PennyLane Docs RAG  │
│  • Google Cirq                     │ │   • LaTeX & Quiz Generator       │
└────────────────────────────────────┘ └──────────────────────────────────┘


👥 Engineering Team & Core Maintainers (Gitwolves)

Member

GitHub Handle

Role & Ownership

Primary Focus Areas

Saket Suman (Project Lead)

@saketsumanai

Senior Architect & DevOps Lead

FastAPI Core, DB Models, JWT Auth, Docker, CI/CD

Jayesh Kapoor (Engine Co-Lead)

@jayeshxgit

Quantum Engine & Open-Source Transpiler Lead

Qiskit 1.x Aer, PennyLane, Cirq Abstraction, AST Anti-RCE Sandbox

Prateek Raj

@prs-24

Frontend & Product UI Lead

React/Vite UI, Drag-Drop Circuit Designer, Code Export

Manas Thakur

@heremanasthakur

Quantum Mathematics & AI Co-Lead

Mathematics Research, Dirac Formulations, Algorithm Proofs, AI RAG

Apurva Sinha

@apurvafx

Main AI & Intelligent Systems Lead

Hybrid RAG Architecture, LLM Orchestrator, AI Tutor, Offline Cache

🚀 Key Open-Source Capabilities & Deliverables

Quantum Circuit Designer & Live Code Sync: Multi-qubit visual drag-and-drop canvas supporting single-qubit ($H, X, Y, Z, S, T$) and multi-qubit ($CX, CZ, SWAP$) gates with synchronized live Qiskit Python and OpenQASM 2.0/3.0 code generation.

Unified Multi-Framework Simulation Engine: Vendor-agnostic quantum abstraction layer executing identical circuits across Qiskit 1.x Aer, PennyLane, and Google Cirq in sub-50ms runtime.

Interactive 3D Quantum State Visualization: Real-time Three.js 3D Bloch Sphere with vector rotations, complex statevector amplitudes, and measurement probability histograms.

State-Aware AI Quantum Tutor (Hybrid RAG): Eliminates generic LLM hallucinations by injecting active circuit statevectors, execution errors, and retrieved SDK documentation into Socratic explanations, verified $\LaTeX$ equations, runnable Qiskit code blocks, and adaptive quizzes.

Learning Content & Curriculum Module: Structured educational progression through 6 key domains: Qubits, Superposition, Entanglement, Deutsch-Jozsa, Grover's Algorithm, and Variational Quantum Eigensolver (VQE).

Failsafe Offline Demo Engine: Fully self-contained local caching architecture enabling complete 5-minute live hackathon presentations even if the presentation laptop is entirely offline.

📚 Project Documentation Hub

Complete technical documentation is available in the docs/ directory:

🏛️ System Architecture: High-level diagrams, layer-by-layer technical breakdown, security sandbox, and component topology.

🗺️ Development Roadmap: 8-phase execution roadmap detailing daily schedules, milestones, deliverables, and acceptance criteria.

👥 Team Execution Plan: 5-member role division, folder ownership, and P0/P1/P2/P3 task breakdown matrix.

🔌 API Contracts: Fully typed OpenAPI REST specifications for simulations, AI tutor, curriculum, and telemetry.

💾 Database Schema: Entity-Relationship Diagram (ERD), table definitions, and dual SQLite/PostgreSQL compatibility.

🌿 Git Workflow Protocol: Branching rules, conventional commits, PR guidelines, and conflict resolution strategy.

🧪 Testing Strategy: Quantum mathematical validation, AST anti-RCE tests, API integration tests, and QA benchmarks.

🐳 Deployment Guide: Multi-stage Docker containerization and Docker Compose orchestration.

⏱️ SIH 3–5 Minute Demo Flow: Minute-by-minute judging presentation script, visual click-through guide, and emergency failsafe checklist.

⚖️ Architecture Decisions (ADRs): Technical rationale behind technology selections.

🤝 Contributing Guidelines: Developer onboarding, virtual environment setup, and formatting guidelines.

🛠️ Quick Start (Local Run)

Using Docker Compose (Recommended)

# 1. Clone repository
git clone https://github.com/saketsumanai/Quantum-Project.git
cd Quantum-Project

# 2. Copy environment template
cp .env.example .env

# 3. Launch full stack via Docker
docker compose up --build -d

# 4. Open in browser:
# Frontend: http://localhost:3000
# Backend API Docs: http://localhost:8000/docs


Manual Local Development

# Backend setup
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn backend.app.main:app --reload --port 8000

# Frontend setup (in a separate terminal)
cd frontend
npm install
npm run dev


🔒 Security & Code Sandbox

Arbitrary user-submitted Python code is never executed directly on the host operating system. Code submitted to the Code Editor passes through an AST (Abstract Syntax Tree) validator that intercepts and rejects unauthorized imports (os, sys, subprocess, open, __import__) before running within a sandboxed worker with strict timeout and memory ceilings.

📄 License

This project is released as open-source software under the MIT License and developed for the Smart India Hackathon (SIH 2026).
