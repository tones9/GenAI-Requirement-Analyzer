# GenAI Requirement Analysis Assistant

## Overview

A minimalistic, clean GenAI-powered web application for generating, validating, and analyzing project requirements. Built with React, TypeScript, and Tailwind CSS.

## Features

- **Requirement Generation**: Generate structured requirements from natural language descriptions
- **Completeness Validation**: Validate requirements against quality criteria
- **Gap Analysis**: Identify gaps and relationships between requirements
- **Priority Recommendations**: AI-powered priority suggestions based on dependencies
- **Traceability Matrix**: Generate requirement traceability matrices
- **PDF Export**: Export analysis results as PDF documents

## Tech Stack

- Frontend: React + TypeScript
- Styling: Tailwind CSS
- AI Integration: Perplexity API
- PDF Export: jsPDF + html2pdf

## Getting Started

### Prerequisites
- Node.js 14+
- Perplexity API Key

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env.local` file:

```
REACT_APP_PERPLEXITY_API_KEY=your_api_key_here
```

### Running the Application

```bash
npm start
```

## Project Structure

```
src/
├── components/
│   ├── RequirementInput.tsx
│   ├── RequirementAnalysis.tsx
│   ├── TraceabilityMatrix.tsx
│   └── ExportPDF.tsx
├── services/
│   ├── perplexityService.ts
│   ├── requirementValidator.ts
│   └── gapAnalyzer.ts
├── types/
│   └── index.ts
├── styles/
│   └── globals.css
└── App.tsx
```

## Usage

1. Enter your project requirements or description
2. Click "Analyze" to generate structured requirements
3. Review the analysis including gaps and priorities
4. Export as PDF for documentation

## License

MIT
