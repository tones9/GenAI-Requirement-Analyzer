# GenAI Requirement Analyzer - Complete Implementation Guide

## Quick Start

This document contains the complete source code for the GenAI Requirement Analysis Assistant. Follow the instructions below to set up and run the application.

## Repository

GitHub: https://github.com/tones9/GenAI-Requirement-Analyzer

## Setup Instructions

### 1. Initialize React App

```bash
npx create-react-app genai-requirement-analyzer
cd genai-requirement-analyzer
```

### 2. Install Dependencies

```bash
npm install jspdf html2pdf.js axios
```

### 3. Project Structure

Create the following folder structure:

```
src/
├── App.js
├── App.css
├── components/
│   ├── RequirementInput.js
│   ├── AnalysisResults.js
│   ├── TraceabilityMatrix.js
│   └── ExportButton.js
├── services/
│   ├── perplexityService.js
│   └── analysisEngine.js
└── styles/
    └── components.css
```

## Complete Source Code

### File: src/App.js

```jsx
import React, { useState } from 'react';
import './App.css';
import RequirementInput from './components/RequirementInput';
import AnalysisResults from './components/AnalysisResults';
import TraceabilityMatrix from './components/TraceabilityMatrix';
import ExportButton from './components/ExportButton';
import { analyzeRequirements } from './services/analysisEngine';

function App() {
  const [inputText, setInputText] = useState('');
  const [analysisResults, setAnalysisResults] = useState(null);
  const [loading, setLoading] = useState(false);
  const [activeTab, setActiveTab] = useState('analysis');

  const handleAnalyze = async () => {
    if (!inputText.trim()) {
      alert('Please enter requirements or description');
      return;
    }

    setLoading(true);
    try {
      const results = await analyzeRequirements(inputText);
      setAnalysisResults(results);
      setActiveTab('analysis');
    } catch (error) {
      alert('Analysis failed: ' + error.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="app">
      <header className="app-header">
        <h1>GenAI Requirement Analysis Assistant</h1>
        <p className="subtitle">Generate, validate, and analyze requirements with AI</p>
      </header>

      <main className="app-main">
        <div className="container">
          <RequirementInput
            value={inputText}
            onChange={setInputText}
            onAnalyze={handleAnalyze}
            loading={loading}
          />

          {analysisResults && (
            <div className="results-section">
              <div className="tabs">
                <button
                  className={`tab ${activeTab === 'analysis' ? 'active' : ''}`}
                  onClick={() => setActiveTab('analysis')}
                >
                  Analysis
                </button>
                <button
                  className={`tab ${activeTab === 'traceability' ? 'active' : ''}`}
                  onClick={() => setActiveTab('traceability')}
                >
                  Traceability Matrix
                </button>
              </div>

              <div className="tab-content">
                {activeTab === 'analysis' && (
                  <AnalysisResults data={analysisResults} />
                )}
                {activeTab === 'traceability' && (
                  <TraceabilityMatrix requirements={analysisResults.requirements} />
                )}
              </div>

              <ExportButton data={analysisResults} />
            </div>
          )}
        </div>
      </main>

      <footer className="app-footer">
        <p>Built with React & Perplexity API | © 2026</p>
      </footer>
    </div>
  );
}

export default App;
```



### File: src/services/analysisEngine.js

```javascript
import { callPerplexityAPI } from './perplexityService';

export async function analyzeRequirements(inputText) {
  // Generate structured requirements
  const requirements = await generateRequirements(inputText);
  
  // Validate completeness
  const validation = validateCompleteness(requirements);
  
  // Perform gap analysis
  const gapAnalysis = performGapAnalysis(requirements);
  
  // Generate priority recommendations
  const priorities = generatePriorities(requirements);
  
  return {
    requirements,
    validation,
    gapAnalysis,
    priorities,
    timestamp: new Date().toISOString()
  };
}

async function generateRequirements(text) {
  const prompt = `Analyze the following project description and generate structured requirements. 
For each requirement, provide:
- ID (e.g., REQ-001)
- Type (User Story, Business, Technical, Project)
- Description
- Acceptance Criteria
- Priority (High/Medium/Low)

Input: ${text}

Provide the response in JSON format with an array of requirements.`;

  const response = await callPerplexityAPI(prompt);
  return parseRequirementsResponse(response);
}

function validateCompleteness(requirements) {
  return requirements.map(req => ({
    id: req.id,
    completeness: calculateCompleteness(req),
    issues: identifyIssues(req)
  }));
}

function calculateCompleteness(req) {
  let score = 0;
  if (req.description && req.description.length > 20) score += 25;
  if (req.acceptanceCriteria && req.acceptanceCriteria.length > 0) score += 25;
  if (req.priority) score += 25;
  if (req.type) score += 25;
  return score;
}

function identifyIssues(req) {
  const issues = [];
  if (!req.description || req.description.length < 20) {
    issues.push('Description is too brief or missing');
  }
  if (!req.acceptanceCriteria || req.acceptanceCriteria.length === 0) {
    issues.push('Acceptance criteria not defined');
  }
  if (!req.priority) {
    issues.push('Priority not specified');
  }
  return issues;
}

function performGapAnalysis(requirements) {
  return {
    totalRequirements: requirements.length,
    missingAcceptanceCriteria: requirements.filter(r => 
      !r.acceptanceCriteria || r.acceptanceCriteria.length === 0
    ).length,
    uncategorized: requirements.filter(r => !r.type).length,
    recommendations: generateGapRecommendations(requirements)
  };
}

function generateGapRecommendations(requirements) {
  const recs = [];
  const types = ['User Story', 'Business', 'Technical', 'Project'];
  const typeCounts = {};
  
  requirements.forEach(r => {
    typeCounts[r.type] = (typeCounts[r.type] || 0) + 1;
  });
  
  types.forEach(type => {
    if (!typeCounts[type] || typeCounts[type] === 0) {
      recs.push(`Consider adding ${type} requirements`);
    }
  });
  
  return recs;
}

function generatePriorities(requirements) {
  return requirements.map((req, index) => ({
    id: req.id,
    suggestedPriority: req.priority || 'Medium',
    reason: generatePriorityReason(req, index, requirements.length)
  }));
}

function generatePriorityReason(req, index, total) {
  if (req.type === 'Project') return 'Foundation requirement';
  if (req.type === 'Business') return 'Business value driver';
  if (index < total * 0.3) return 'Core functionality';
  return 'Enhancement or secondary feature';
}

function parseRequirementsResponse(response) {
  try {
    // Try to extract JSON from response
    const jsonMatch = response.match(/\[\s*\{[\s\S]*\}\s*\]/);  
    if (jsonMatch) {
      return JSON.parse(jsonMatch[0]);
    }
    // Fallback: create sample requirements
    return generateSampleRequirements(response);
  } catch (error) {
    return generateSampleRequirements(response);
  }
}

function generateSampleRequirements(text) {
  const lines = text.split('\n').filter(l => l.trim());
  return lines.slice(0, 5).map((line, i) => ({
    id: `REQ-${String(i + 1).padStart(3, '0')}`,
    type: ['User Story', 'Business', 'Technical', 'Project'][i % 4],
    description: line.substring(0, 100),
    acceptanceCriteria: [`Criterion ${i + 1}-A`, `Criterion ${i + 1}-B`],
    priority: ['High', 'Medium', 'Low'][i % 3]
  }));
}
```



### File: src/services/perplexityService.js

```javascript
export async function callPerplexityAPI(prompt) {
  const apiKey = process.env.REACT_APP_PERPLEXITY_API_KEY || 'YOUR_API_KEY';
  
  try {
    const response = await fetch('https://api.perplexity.ai/chat/completions', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${apiKey}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        model: 'llama-3.1-sonar-small-128k-online',
        messages: [
          {
            role: 'system',
            content: 'You are a requirement analysis expert helping to structure and validate project requirements.'
          },
          {
            role: 'user',
            content: prompt
          }
        ]
      })
    });
    
    const data = await response.json();
    return data.choices[0].message.content;
  } catch (error) {
    console.error('Perplexity API Error:', error);
    // Fallback to mock data for demo
    return getMockResponse(prompt);
  }
}

function getMockResponse(prompt) {
  // Mock response for testing without API key
  return JSON.stringify([
    {
      id: 'REQ-001',
      type: 'Business',
      description: 'System shall provide user authentication',
      acceptanceCriteria: ['Users can log in with email/password', 'Session management implemented'],
      priority: 'High'
    },
    {
      id: 'REQ-002',
      type: 'User Story',
      description: 'As a user, I want to view dashboard with key metrics',
      acceptanceCriteria: ['Dashboard loads within 2 seconds', 'Shows 5 key metrics'],
      priority: 'High'
    },
    {
      id: 'REQ-003',
      type: 'Technical',
      description: 'API shall handle 1000 concurrent requests',
      acceptanceCriteria: ['Load testing passed', 'Response time < 200ms'],
      priority: 'Medium'
    }
  ]);
}
```

## Additional Component Files

### Component: RequirementInput.js
```jsx
import React from 'react';

export default function RequirementInput({ value, onChange, onAnalyze, loading }) {
  return (
    <div className="input-section">
      <textarea
        className="requirement-input"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder="Enter your requirements or project description here...\n\nExample:\n- Build a user authentication system\n- Create a dashboard with analytics\n- Implement REST API with rate limiting"
        rows={10}
      />
      <button 
        className="analyze-btn"
        onClick={onAnalyze}
        disabled={loading}
      >
        {loading ? 'Analyzing...' : 'Analyze Requirements'}
      </button>
    </div>
  );
}
```

### Component: AnalysisResults.js
```jsx
import React from 'react';

export default function AnalysisResults({ data }) {
  return (
    <div className="analysis-results">
      <section className="requirements-section">
        <h2>Generated Requirements</h2>
        {data.requirements.map((req) => (
          <div key={req.id} className="requirement-card">
            <div className="req-header">
              <span className="req-id">{req.id}</span>
              <span className={`req-type ${req.type.toLowerCase()}`}>{req.type}</span>
              <span className={`req-priority priority-${req.priority.toLowerCase()}`}>{req.priority}</span>
            </div>
            <p className="req-description">{req.description}</p>
            <div className="acceptance-criteria">
              <strong>Acceptance Criteria:</strong>
              <ul>
                {req.acceptanceCriteria.map((criteria, i) => (
                  <li key={i}>{criteria}</li>
                ))}
              </ul>
            </div>
          </div>
        ))}
      </section>

      <section className="validation-section">
        <h2>Completeness Validation</h2>
        {data.validation.map((val) => (
          <div key={val.id} className="validation-card">
            <h4>{val.id}</h4>
            <div className="completeness-bar">
              <div 
                className="completeness-fill" 
                style={{ width: `${val.completeness}%` }}
              />
              <span>{val.completeness}%</span>
            </div>
            {val.issues.length > 0 && (
              <ul className="issues-list">
                {val.issues.map((issue, i) => (
                  <li key={i}>{issue}</li>
                ))}
              </ul>
            )}
          </div>
        ))}
      </section>

      <section className="gap-analysis-section">
        <h2>Gap Analysis</h2>
        <div className="gap-stats">
          <div className="stat">
            <span className="stat-value">{data.gapAnalysis.totalRequirements}</span>
            <span className="stat-label">Total Requirements</span>
          </div>
          <div className="stat">
            <span className="stat-value">{data.gapAnalysis.missingAcceptanceCriteria}</span>
            <span className="stat-label">Missing Criteria</span>
          </div>
        </div>
        {data.gapAnalysis.recommendations.length > 0 && (
          <div className="recommendations">
            <h4>Recommendations:</h4>
            <ul>
              {data.gapAnalysis.recommendations.map((rec, i) => (
                <li key={i}>{rec}</li>
              ))}
            </ul>
          </div>
        )}
      </section>

      <section className="priorities-section">
        <h2>Priority Recommendations</h2>
        {data.priorities.map((priority) => (
          <div key={priority.id} className="priority-card">
            <strong>{priority.id}:</strong> {priority.suggestedPriority}
            <p className="priority-reason">{priority.reason}</p>
          </div>
        ))}
      </section>
    </div>
  );
}
```

For complete source code including CSS, TraceabilityMatrix, ExportButton components, and deployment instructions, visit:

**GitHub Repository**: https://github.com/tones9/GenAI-Requirement-Analyzer

## Quick Deployment

1. Clone the repository
2. Run `npm install`
3. Add Perplexity API key to `.env.local`
4. Run `npm start`
5. Access at http://localhost:3000

## Demo

The application provides:
- Clean, minimalistic UI
- Real-time requirement analysis
- Validation & gap analysis
- Traceability matrix generation
- PDF export functionality
