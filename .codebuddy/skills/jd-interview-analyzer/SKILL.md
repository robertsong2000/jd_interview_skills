---
name: jd-interview-analyzer
description: Analyze job descriptions (JD) and automatically generate structured interview questions. Use this skill when users provide a job description and need to create interview questions for recruiting candidates, including technical questions, behavioral questions, and difficulty-based categorization. This skill extracts key skills, analyzes job levels and experience requirements, identifies domain knowledge points, and generates industry-standard interview questions with clear formatting.
---

# JD Interview Analyzer

## Overview

Analyze job descriptions to generate comprehensive, structured interview questions tailored to the specific role. Extract key technical requirements, determine experience level, identify domain expertise, and produce both technical and behavioral interview questions organized by difficulty.

## When to Use This Skill

Use this skill when:
- A user provides a job description (JD) and asks for interview questions
- Interview preparation is needed for a specific position
- Interview questionnaires need to be created based on JD requirements
- Technical and behavioral assessment questions are required for a role

## Core Workflow

### Step 1: Analyze the Job Description

Read and analyze the provided job description to extract:
- **Job title and role type** (e.g., Frontend Developer, Data Scientist, Tech Manager)
- **Experience requirements** (years of experience, seniority level)
- **Technical skills and technologies** (specific languages, frameworks, tools)
- **Domain knowledge** (industry-specific requirements)
- **Soft skills and responsibilities** (teamwork, leadership, communication)
- **Management requirements** (if this is a leadership/management role)

**Reference**: Use `references/job_levels.md` to map experience requirements to appropriate job levels. Use `references/industries.md` to identify the industry and domain.

### Step 2: Determine Job Level and Category

Based on the analysis, categorize the role:

**Job Levels** (from `references/job_levels.md`):
- **Junior/Entry Level**: 0-2 years experience
- **Mid-Level**: 2-5 years experience
- **Senior**: 5-8 years experience
- **Lead/Expert**: 8-12 years experience
- **Manager/Director**: 10+ years experience

**Management Identification**:
- Explicit management titles (Technical Manager, Engineering Manager, CTO, etc.)
- Implicit management indicators (team management, leadership responsibilities, strategic planning)

### Step 3: Extract Key Skills and Technologies

Identify technical skills using `references/technical_skills.md`:

**Technical Categories**:
- Frontend: HTML/CSS, JavaScript, React, Vue, Angular
- Backend: Java, Python, Go, Node.js, Spring Boot, Django
- Mobile: iOS, Android, React Native, Flutter
- Data/AI: SQL, Spark, TensorFlow, PyTorch, Scikit-learn
- DevOps: Docker, Kubernetes, CI/CD, AWS/Azure/GCP
- Security: OWASP, OAuth, encryption, penetration testing

Map identified skills to difficulty levels:
- **Basic**: Core concepts and fundamental usage
- **Intermediate**: Practical application and common scenarios
- **Advanced**: Deep understanding, optimization, architecture
- **Expert**: Innovation, specialization, thought leadership

### Step 4: Generate Technical Interview Questions

Use `references/interview_templates.md` to generate appropriate technical questions:

**Question Categories**:
1. **Foundational Knowledge** - Basic concepts and principles
2. **Practical Experience** - Real-world application scenarios
3. **System Design** - Architecture and scalability
4. **Problem Solving** - Debugging, optimization, edge cases

**Difficulty Distribution** (adjust based on job level):
- **Junior**: 40% Basic, 40% Intermediate, 20% Advanced
- **Mid-Level**: 20% Basic, 50% Intermediate, 30% Advanced
- **Senior**: 10% Basic, 40% Intermediate, 50% Advanced
- **Lead/Expert**: 0% Basic, 30% Intermediate, 70% Advanced/Expert

**Question Format**:
Each question should include:
- Clear, specific question text
- Target difficulty level (Basic/Intermediate/Advanced/Expert)
- Expected answer points (what constitutes a good answer)

### Step 5: Generate Behavioral Interview Questions

For all roles, include behavioral questions. For management roles, expand significantly.

**Behavioral Question Categories** (from `references/interview_templates.md`):
1. **Problem Solving** - STAR-based approach for challenges
2. **Team Collaboration** - Working with others
3. **Leadership** (management roles) - Team management, strategy
4. **Decision Making** - Technical and business decisions
5. **Communication** - Explaining complex concepts

**STAR Framework**:
When generating behavioral questions, specify that candidates should answer using the STAR method:
- **S**ituation: Context of the situation
- **T**ask: What needed to be done
- **A**ction: What they specifically did
- **R**esult: Outcome and impact

### Step 6: Structure and Format the Output

Organize questions with clear formatting:

```
## [Job Title] Interview Questions

### Role Analysis
- Position: [Job Title]
- Experience Level: [Junior/Mid/Senior/Lead/Manager]
- Key Skills: [List of top 5-8 technical skills]
- Domain: [Industry/Domain]

### Technical Interview Questions

#### Basic Level (基础题)
1. [Question]
   - Expected answer: [Key points]

#### Intermediate Level (中级题)
1. [Question]
   - Expected answer: [Key points]

#### Advanced Level (高级题)
1. [Question]
   - Expected answer: [Key points]

[Include Expert level if applicable]

### Behavioral Interview Questions (行为面试题)

1. [Problem-solving question]
   - Focus: [What this assesses]

2. [Team collaboration question]
   - Focus: [What this assesses]

[Include leadership questions for management roles]

### Interview Tips
- Recommended interview duration: [Time]
- Key assessment areas: [Top 3-5 focus areas]
- Red flags: [Warning signs to look for]
```

## Question Generation Guidelines

### Technical Questions
- **Be Specific**: Avoid overly broad questions. Target specific technologies mentioned in the JD.
- **Test Understanding**: Go beyond memorization. Test comprehension and application.
- **Context Matters**: Frame questions in real-world scenarios relevant to the job.
- **Progressive Difficulty**: Ensure questions build on each other naturally.

### Behavioral Questions
- **STAR Method**: Explicitly mention STAR framework guidance.
- **Relevance**: Connect behavioral scenarios to job requirements.
- **Management Focus**: For management roles, prioritize leadership, team development, and strategic thinking.
- **Company Culture Consideration**: If the JD mentions specific values (e.g., innovation, customer obsession), include related questions.

### Quality Standards
- **Clear Language**: Use precise, unambiguous terminology.
- **Appropriate Difficulty**: Match questions to the job level analysis.
- **Actionable Answers**: Provide clear evaluation criteria for each question.
- **Comprehensive Coverage**: Ensure all critical skills from the JD are assessed.

## Industry-Specific Considerations

When analyzing JDs from different industries (from `references/industries.md`), tailor questions to include:

**Internet/Tech Companies**: Focus on scalability, performance, innovation
**Finance/Banking**: Emphasize security, compliance, reliability
**Healthcare**: Prioritize data privacy, regulatory compliance
**Manufacturing**: Consider real-time systems, IoT, legacy systems
**E-commerce**: Highlight high concurrency, distributed systems
**AI/Data**: Emphasize model accuracy, data pipelines, ML ops

## Common Patterns and Examples

### Frontend Developer JD Example
**JD mentions**: React, TypeScript, 3+ years experience
**Generate questions on**:
- React lifecycle and hooks (Intermediate)
- TypeScript advanced types (Intermediate/Advanced)
- Performance optimization techniques (Advanced)
- State management patterns (Intermediate)

### Data Scientist JD Example
**JD mentions**: Python, ML models, SQL, 5+ years experience
**Generate questions on**:
- Feature engineering techniques (Intermediate)
- Model evaluation metrics (Intermediate)
- Overfitting and regularization (Advanced)
- Production ML deployment (Advanced)

### Technical Manager JD Example
**JD mentions**: Team management, architecture, 8+ years experience
**Generate questions on**:
- System design principles (Advanced)
- Team hiring and development (Leadership)
- Technical strategy and roadmap (Leadership)
- Conflict resolution and stakeholder management (Leadership)

## References

### job_levels.md
Contains detailed job level classifications, experience requirements, and management role identification criteria. Use this to:
- Map experience years to appropriate job levels
- Identify implicit management indicators in JDs
- Determine appropriate question difficulty distribution

### industries.md
Lists common industries, job categories, and technical stacks. Use this to:
- Identify the industry/domain from the job title
- Map JD keywords to specific technical categories
- Understand industry-specific requirements and focus areas

### technical_skills.md
Comprehensive technical skills classification system. Use this to:
- Extract and categorize technical skills from JDs
- Determine skill difficulty levels
- Understand skill combinations (e.g., full-stack, DevOps)
- Map skills to appropriate interview question categories

### interview_templates.md
Templates and frameworks for generating interview questions. Use this to:
- Generate technical questions appropriate to difficulty level
- Create behavioral questions using STAR framework
- Tailor questions to specific role types (frontend, backend, AI, etc.)
- Structure and format the final output

## Output Example

When analyzing a JD, the output should follow this structure:

```
# 职位：高级前端开发工程师面试问题

## 职位分析
- **职位**: 高级前端开发工程师
- **经验要求**: 5-8年
- **核心技能**: React, TypeScript, 性能优化, 系统设计
- **所属行业**: 互联网/电商

## 技术面试题

### 基础级 (20%)
1. 请解释 React 中 Virtual DOM 的原理和作用
   - 考察点: React 核心概念理解

### 中级 (40%)
1. 如何优化 React 组件的渲染性能？
   - 考察点: React 性能优化实践
   - 关键点: memo, useMemo, useCallback, code splitting

### 高级 (40%)
1. 设计一个大型电商前端应用的整体架构
   - 考察点: 前端架构设计能力
   - 关键点: 微前端, 状态管理, 性能监控, 部署策略

## 行为面试题

1. 请描述一次你在项目中解决复杂技术难题的经历（使用STAR方法）
   - 考察点: 问题解决能力、技术深度

2. 如何在紧迫的截止日期前平衡代码质量和交付速度？
   - 考察点: 决策能力、工程实践

## 面试建议
- **推荐时长**: 60-90分钟
- **重点评估**: 技术深度、架构能力、问题解决
- **注意事项**: 关注候选人如何解释技术选择和权衡
```
