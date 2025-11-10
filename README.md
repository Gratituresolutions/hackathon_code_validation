# 🤖 AI-Powered Hackathon Grader

A comprehensive AI-driven tool for grading hackathon submissions. Uses **9 specialized AI agents** + **ChatGPT integration** for expert-level evaluations with detailed analyses.

## ✨ Key Features

- ✅ **9 Specialized AI Agents** - Code, Architecture, UI/UX, Security, Innovation, Functionality, Technical Complexity, UI/UX Polish, and Learning
- ✅ **ChatGPT-Powered Detailed Reviews** - Expert 600-900 word analyses per agent with citations
- ✅ **LLM Score Blending** - Combines template-based scores with ChatGPT evaluations for accuracy
- ✅ **Agent-Specific Analysis** - Each agent provides domain-focused detailed evaluations
- ✅ **Flexible Agent Selection** - Mix and match any combination of 8 agents (Learning excluded)
- ✅ **Judge Configuration** - Customizable weights per evaluation criteria
- ✅ **Human-Friendly Output** - Clear explanations of scores and deductions
- ✅ **Production-Ready** - Deployed on Railway with proper configuration

## 🚀 Quick Start

### Installation

```bash
pip install -r requirements.txt
```

### Environment Setup

1. Copy `env.example` to `.env`:
   ```bash
   cp env.example .env
   ```

2. Edit `.env` and set your configuration:
   ```env
   # Required for GitHub API (avoids rate limits)
   GITHUB_TOKEN=ghp_xxxxxxxxxxxx
   
   # Required for ChatGPT detailed reviews
   CHATGPT_ENABLED=true
   OPENAI_API_KEY=sk-xxxxxxxxxxxx
   CHATGPT_MODEL=gpt-3.5-turbo
   CHATGPT_BLEND_ALPHA=0.7  # 0.7 = 70% model score, 30% ChatGPT score
   ```

3. Start the web application:
```bash
python web_app.py
```

4. Open your browser: **http://localhost:5000**

5. Paste a GitHub URL, select agents, and click "Analyze Repository" 🎉

## 📁 Project Structure

### **Core Files:**
- **`web_app.py`** - Flask web interface
- **`ai_grader.py`** - Main grading engine with ChatGPT integration
- **`ai_agents.py`** - 9 specialized AI agents
- **`github_analyzer.py`** - GitHub API handler
- **`judge_config.py`** - Judge weight configuration system
- **`ui_renderer.py`** - UI execution and rendering (Selenium)

### **Templates:**
- **`templates/index.html`** - Main web interface
- **`templates/judge_config.html`** - Judge configuration interface

### **Configuration:**
- **`requirements.txt`** - Python dependencies
- **`Procfile`** - Railway deployment configuration
- **`runtime.txt`** - Python version
- **`env.example`** - Environment variables template

### **Documentation:**
- **`README.md`** - This file
- **`GITHUB_TOKEN_SETUP.md`** - GitHub token setup guide
- **`JUDGE_CONFIGURATION_GUIDE.md`** - Judge weight configuration guide

## 🤖 AI Agents (9 Total)

The system includes 9 specialized agents:

### **Core Analysis Agents:**
1. **Code Analysis** - Code quality, patterns, best practices, readability
2. **Architecture Analysis** - Design patterns, scalability, system organization
3. **UI/UX Analysis** - Interface quality, accessibility, user experience
4. **Security Analysis** - Security practices, vulnerabilities, compliance

### **Specialized Analysis Agents:**
5. **Innovation & Creativity** - Novelty, originality, creative solutions
6. **Functionality & Completeness** - Feature completeness, working features
7. **Technical Complexity** - Technical sophistication, algorithms, infrastructure
8. **UI/UX Polish** - Visual design, consistency, polish

### **Learning Agent:**
9. **Learning Agent** - Continuous improvement through ML patterns

## 📊 Dual Evaluation System

### **1. Template-Based Evaluation** (First)
- Fast AI agent analysis using pattern recognition
- Generates initial scores, evidence, recommendations, risks
- Based on code structure, file patterns, and heuristics

### **2. ChatGPT Evaluation** (Second - If Enabled)
- **Detailed Reviews**: 600-900 word expert analyses per agent
  - Agent-specific prompts (e.g., Code Analysis focuses on code quality, best practices, what's lacking)
  - Includes citations with file paths and line ranges
  - Structured sections: What reviewed, Strengths, Issues, Improvements, Verdict
- **LLM Score Blending**: ChatGPT provides its own scoring
  - Blended with template score: `final = α × template + (1-α) × chatgpt`
  - Default α = 0.7 (70% template, 30% ChatGPT)
  - Adjustable via `CHATGPT_BLEND_ALPHA` environment variable

## 📊 Scoring System

### **Score Ranges:**
- **9-10**: Excellent ⭐⭐⭐
- **7-8**: Very Good (PASS) ✅
- **5-6**: Good (BORDERLINE) ⚠️
- **3-4**: Fair
- **0-2**: Poor (FAIL) ❌

### **Weight System:**
- Default: Equal weight distribution among selected agents
- Custom: Configure via `/judge-config` page
- Flexible: Judges can set custom percentages per criteria

## 🎯 What You Get

For each selected agent, the grader provides:

### **Template-Based Output:**
- ✅ Score (0-10) with AI confidence
- ✅ Evidence list (what was found)
- ✅ Recommendations (prioritized actions)
- ✅ Risks (potential issues)
- ✅ Insights (key findings)

### **ChatGPT-Powered Output** (if enabled):
- ✅ **Detailed Review** (600-900 words)
  - Domain-specific analysis (Code focuses on code quality, Architecture on design patterns, etc.)
  - File and line citations
  - What's good vs. what's lacking
  - Strategic improvement suggestions
- ✅ **LLM Score** - ChatGPT's evaluation score
- ✅ **Blended Final Score** - Combined template + ChatGPT score
- ✅ **LLM Sub-Scores** - Detailed rubric breakdown with citations

## 💰 Cost Information

Using **GPT-3.5 Turbo** (cost-effective option):

- **Single Agent**: ~$0.007 per analysis
- **4 Agents**: ~$0.028 per analysis
- **All 8 Agents**: ~$0.057 per analysis

**Monthly Projections** (assuming 4 agents average):
- 100 analyses: ~$2.80/month
- 500 analyses: ~$14/month
- 1,000 analyses: ~$28/month

## 🔧 Advanced Configuration

### Judge Configuration

Access judge configuration at: `http://localhost:5000/judge-config`

Configure custom weights for each evaluation criteria to match your hackathon's judging rubric.

### Environment Variables

Key variables in `.env`:

```env
# Core App
FLASK_ENV=development
PORT=5000
SECRET_KEY=your-secret-key

# GitHub API (recommended)
GITHUB_TOKEN=ghp_xxxxxxxxxxxx

# ChatGPT Integration
CHATGPT_ENABLED=true
OPENAI_API_KEY=sk-xxxxxxxxxxxx
CHATGPT_MODEL=gpt-3.5-turbo  # or gpt-4o-mini for better quality
CHATGPT_TEMPERATURE=0.5
CHATGPT_MAX_TOKENS=450
CHATGPT_BLEND_ALPHA=0.7  # 0.0 = only ChatGPT, 1.0 = only template

# UI Execution (optional)
UI_HEADLESS=true
UI_TIMEOUT=30
```

## 📝 Example Output

### Web Interface

The web interface displays:

- **Overall Score** with status indicator
- **Per-Agent Analysis Sections**:
  - Score and confidence
  - Evidence found
  - Recommendations
  - Potential risks
  - **Detailed Review** (ChatGPT-generated, 600-900 words)
    - Domain-specific analysis
    - Citations with file paths
    - What's good and what's lacking
    - Improvement suggestions

### Example Detailed Review (Code Analysis)

```
Code Quality Assessment:
The codebase demonstrates solid fundamentals with clear naming conventions 
observed in src/utils.py:15-42 and src/models/user.py:10-85. However, error 
handling is inconsistent - src/api/endpoints.py:120-145 lacks try-except blocks.

Technical Strengths:
- Good code organization with modular structure (src/components/, src/services/)
- Consistent naming conventions across files
- Proper use of async/await patterns in src/api/handlers.py:30-67

Critical Issues:
- Missing error handling in critical paths (src/api/endpoints.py:120-145)
- Code duplication in src/utils/helpers.py:45-89 and src/services/processor.py:12-56
- Security vulnerability: Hardcoded API key in config.py:23

Improvement Recommendations:
Quick wins (1-3 days):
- Add error handling to all API endpoints
- Extract duplicated code into shared utilities

Strategic improvements:
- Implement comprehensive error handling strategy
- Set up automated security scanning
```

## 🎓 How It Works

1. **Fetch Repository Data** - Gets file tree and README from GitHub
2. **Template-Based Analysis** - 9 AI agents analyze using pattern recognition
3. **ChatGPT Detailed Reviews** - If enabled, generates expert-level analyses per agent
4. **LLM Score Blending** - Combines template and ChatGPT scores for accuracy
5. **Calculate Final Scores** - Weighted scoring based on judge configuration
6. **Display Results** - Comprehensive analysis in web interface

## 💡 Key Features

✅ **Dual Evaluation System** - Template-based + ChatGPT-powered  
✅ **Agent-Specific Analysis** - Each agent provides domain-focused detailed reviews  
✅ **LLM Score Blending** - Combines multiple scoring methods for accuracy  
✅ **9 Specialized Agents** - Comprehensive evaluation coverage  
✅ **Flexible Agent Selection** - Choose any combination of 8 agents  
✅ **Judge Configuration** - Customizable weights per criteria  
✅ **Human-Friendly Output** - Clear explanations of scores and deductions  
✅ **File Citations** - Specific references to code with line numbers  
✅ **Confidence Scoring** - Know how reliable each assessment is
✅ **Actionable Feedback** - Prioritized recommendations with quick wins  

## 🔍 Agent-Specific Analysis

Each agent provides tailored detailed reviews:

- **Code Analysis**: Focuses on code quality, best practices, code smells, error handling, documentation
- **Architecture**: Analyzes design patterns, scalability, component structure, separation of concerns
- **UI/UX**: Evaluates visual design, usability, accessibility, responsive design, UX patterns
- **Security**: Reviews authentication, vulnerabilities, dependency security, secrets management
- **Innovation**: Assesses novelty, creativity, unique features, technology innovation
- **Functionality**: Checks feature completeness, working features, integration, gaps
- **Technical Complexity**: Evaluates algorithms, data structures, concurrency, infrastructure
- **UI/UX Polish**: Reviews design consistency, spacing, feedback mechanisms, polish

## 🆘 Troubleshooting

### Rate Limit Exceeded (GitHub API)
Set `GITHUB_TOKEN` in `.env` to avoid rate limits. See `GITHUB_TOKEN_SETUP.md` for details.

### ChatGPT Not Working
1. Check `CHATGPT_ENABLED=true` in `.env`
2. Verify `OPENAI_API_KEY` is set correctly
3. Ensure `openai` package is installed: `pip install openai>=1.40.0`

### Branch Not Found
```bash
python ai_grader.py --repo <url> --branch main  # or master
```

### Unicode/Emoji Errors on Windows
```powershell
$env:PYTHONIOENCODING="utf-8"
python web_app.py
```

## 📄 Dependencies

- **requests** >= 2.25.0 - GitHub API calls
- **numpy** >= 1.21.0 - AI calculations
- **scikit-learn** >= 1.0.0 - Learning agent
- **flask** >= 2.0.0 - Web framework
- **flask-cors** >= 3.0.0 - CORS support
- **openai** >= 1.40.0 - ChatGPT integration
- **selenium** >= 4.0.0 - UI rendering (optional)
- **python-dotenv** >= 0.19.0 - Environment variables

## 📚 Examples

### Analyze a Public Repository
```bash
python ai_grader.py --repo https://github.com/facebook/react --branch main
```

### Web Interface (Recommended)
```bash
python web_app.py
# Then visit http://localhost:5000
# Select agents and analyze any GitHub repository
```

## 🚀 Deployment

### Railway Deployment

The project includes:
- `Procfile` - Production server configuration
- `runtime.txt` - Python version specification
- `requirements.txt` - All dependencies

Simply connect your GitHub repository to Railway and deploy.

### Environment Variables in Production

Set all environment variables in your deployment platform:
- `GITHUB_TOKEN`
- `OPENAI_API_KEY`
- `CHATGPT_ENABLED=true`
- `CHATGPT_BLEND_ALPHA=0.7`
- Other configuration variables

## 🎯 Summary

This AI-powered hackathon grader:

- ✅ Uses **9 specialized AI agents** for comprehensive evaluation
- ✅ Provides **ChatGPT-powered detailed reviews** with domain-specific analysis
- ✅ **Blends template and LLM scores** for accuracy
- ✅ Offers **flexible agent selection** (mix and match any 8 agents)
- ✅ Supports **custom judge weights** via configuration
- ✅ Generates **human-friendly explanations** with file citations
- ✅ Provides **actionable feedback** with prioritized recommendations
- ✅ **Production-ready** with Railway deployment support

**Built with ❤️ for the hackathon community**

---

## 📞 Support

For issues or questions:
1. Check this README for common solutions
2. See `GITHUB_TOKEN_SETUP.md` for GitHub setup
3. See `JUDGE_CONFIGURATION_GUIDE.md` for judge configuration

## 📄 License

MIT License - Free to use and modify
